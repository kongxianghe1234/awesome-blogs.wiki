# 1. 背景：
Integer和int比较，到底是Integer自动拆箱去比较，还是int自动装箱去比较?如何证明？
# 2. 技术背景
* 字节码与汇编
* 编译技术

# 3. 技术实现

## 3.1 先贴一段代码
``` java
package test.test;

public class IntegerAndInt {
  public static void main(String[] args) {
    Integer integer100 = new Integer(100);
    Integer integer128 = new Integer(128);
    // 一个integer和一个int比较会自动拆箱
    System.out.println(integer100 == 100); // true
    System.out.println(integer128 == 128); // true
    // new关键词都是新开辟一个新的内存空间
    System.out.println(integer100 == new Integer(100)); // false
    System.out.println(integer128 == new Integer(128)); // false

    // Integer a100=Integer.valueOf(100); -- 等于是自动装箱
    Integer a100 = 100;
    Integer b100 = 100;
    System.out.println(a100 == b100); // true

    Integer a128 = 128;
    Integer b128 = 128;
    System.out.println(a128 == b128); // false

    // 普通代码是不会做JIT优化的，增加大量遍历会，启动编译优化。默认jvm是-Xmixed的
    // 用jitwatch还是花费了不少时间的..并不是那么快的
    for (long i = 0; i < 2000000L; i++) {
      System.out.println(i);
    }
  }
}
```
* 实际是解决Integer和Integer在初始化的时候自动装箱，然后比较  
a100 == b100  是true? a128 == b128是false 原因是?

``` java
Integer a100=Integer.valueOf(100); -- 等于是自动装箱

-- 再看看java的源码，Integer.java

    /**
     * Returns an {@code Integer} instance representing the specified
     * {@code int} value.  If a new {@code Integer} instance is not
     * required, this method should generally be used in preference to
     * the constructor {@link #Integer(int)}, as this method is likely
     * to yield significantly better space and time performance by
     * caching frequently requested values.
     *
     * This method will always cache values in the range -128 to 127,
     * inclusive, and may cache other values outside of this range.
     *
     * @param  i an {@code int} value.
     * @return an {@code Integer} instance representing {@code i}.
     * @since  1.5
     */
    public static Integer valueOf(int i) {
        if (i >= IntegerCache.low && i <= IntegerCache.high)
            return IntegerCache.cache[i + (-IntegerCache.low)];
        return new Integer(i);
    }
```
原因在于-128 to 127 走的是cache，内存地址是一样的。

## 3.2 `问题来了`，integer100 == 100 这是一个Integer对象和一个基本数据类型int的比较，是如何比的呢？

* 猜想1：Integer自动拆箱unboxing成int，然后int和int去比较？
* 猜想2： 100被JVM自动装箱成了Integer，然后两个Integer去比较内存地址？

用脑子想一想，应该是猜想1，效率很低，成本代价少，jvm应该也采用了此做法，但是如何证明？

问题就转变成了 == 这样的语法结构在java编译成class或者jvm的优化下，他变成了什么样子？？？

## 3.3 技术调研
* java的编译优化技术[JIT简单介绍](https://www.cnblogs.com/death00/p/11722130.html)
* 简单的说java编译是分层编译，分为C1 C2编译等，一般的代码是不会走JIT编译优化的，触发标准是HotSpot Sensor 热点探测
* 如何看class文件的字节码?或者汇编，目前常用的技术手段是hsdis和jitwatch或者如果只需要看字节码，javap就足够了，不过不能一行行的定位。


## 3.4 如何做的
* 如何查看jit的汇编调用结果
```java
java程序开启需要加如下的参数
-XX:+UnlockDiagnosticVMOptions -XX:+PrintAssembly
会得到如下提示
Java HotSpot(TM) 64-Bit Server VM warning: PrintAssembly is enabled; turning on DebugNonSafepoints to gain additional output Could not load hsdis-amd64.dll; library not loadable; PrintAssembly is disabled
```

这时候需要编译hsdis这个包，由于windows上没有现成的dll可用。  

方法一：
hsdis原项目其实在sourceforce上有对应的bin可以使用
[直接下载](https://sourceforge.net/projects/fcml/files/fcml-1.1.3/hsdis-1.1.3-win32-amd64.zip)

方法二： 编译是网上的比较多的使用hsdis的用法
[如何编译](https://dropzone.nfshost.com/hsdis/)
[国内成功编译blog](https://blog.csdn.net/yizishou/article/details/53423409)  

我两种方法都实验过，都可以用，第一个包比较小，不过是官方的，编译的有点大，不过也能用。
暂时不多解释，认为你搞定了这个包，hsdis-amd64.dll  -- 放在%JAVA_HOME%\jre\bin\server   不能放在java/jre下，要放在jdk/jre下，cmd需要重新开一个来重新执行，可以等一会。

如何确认：
在你执行的java程序增加以下的VM参数，就可以打印出来，汇编调用
`-XX:+UnlockDiagnosticVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+TraceClassLoading -XX:+LogCompilation -XX:+PrintAssembly -XX:LogFile=f:\jit.log`

详细的做法是，在eclipse里面，创建一个程序运行，得到日志和jit.log文件，这个文件后面供，jitwatch使用
![执行](https://gitee.com/MathMiner/CDN/raw/master/resources/images/article_2/run_with_jit.jpg)


问题是，这么多的系统调用栈和汇编，一下次真的很难对应上源代码，对于菜鸟是无法一眼定位出来代码行的，这时候就需要专业的工具去完成可视化分析。
-XX:LogFile的目的就是生成日志文件，供JITWatch去分析

另外一种方法，利用javap，弊端是字节码不一定能够对应到每行的源代码
```java
javac -encoding UTF-8 -g test/test/IntegerAndInt.java
javap -v -l -c IntegerAndInt
```
* 安装调试JITWatch  
   源码下载：https://github.com/AdoptOpenJDK/jitwatch  
   启动执行
   ```
   mvn clean compile exec:java
   ```

* 如何使用JITWatch  
主界面
  ![JITWatch主界面](https://gitee.com/MathMiner/CDN/raw/master/resources/images/article_2/jitwatch_main.jpg)
有几个按钮，Open Log Start Config

 - Open Log
   - 打开刚才生成的jit.log文件
 - Config
   - 配置源代码路径 和 class的路径
   - 需要把jdk的src.zip也加进去，方便后面地jdk的调试  
   ![配置](https://gitee.com/MathMiner/CDN/raw/master/resources/images/article_2/jitwatch_confg.jpg)
 - Start
   - 点击start会分析日志到对应的C1 C2优化

**注意点：不是所有的代码都会触发JIT的，所以我在代码最后加了遍历for打印，这一定能够触发相关java编译优化，不然是一直找不到对应的汇编代码的。**

```java
// 普通代码是不会做JIT优化的，增加大量遍历会，启动编译优化。默认jvm是-Xmixed的
// 用jitwatch还是花费了不少时间的..并不是那么快的
for (long i = 0; i < 2000000L; i++) {
  System.out.println(i);
}
```
* 详细分析:
  ![配置](https://gitee.com/MathMiner/CDN/raw/master/resources/images/article_2/integer_and_int_01.jpg)

查看详情：由于JVM是分层编译，所以需要全部查看过所有的编译级别看过后才能看清楚。  
\#1 C1/Level3/OSR  
\#2 C1/Level3  
\#3 C2/Level4/OSR  

如图所示：
1. line8:是比较integer100和100，利用jitwatch看bytecode line25: 直接调用了Integer.intValue() 这就证明了，如此比较是通过integer自动拆箱成int，去完成的。
然后查看line30:if_icmpne 比较数值类型，得到和猜想一样的证明方法。

# 思考：
1. 还有一种sandbox的没实验过，后面有机会可以多尝试一下这一种查看方式。
2. 基本上代码如果比较少的话，javap也是不错的定位方式，一般class的字节码，已经足够了。 
3. 复杂的程序如果需要调试，还是需要采用jitwatch和hsdis混合使用才能达到最快的调试速度。

# 参考资料
https://blog.csdn.net/baidu_33116785/article/details/52238747  
https://blog.csdn.net/yizishou/article/details/53423409   
https://dropzone.nfshost.com/hsdis/   
https://github.com/AdoptOpenJDK/jitwatch   
https://blog.csdn.net/baidu_33116785/article/details/52238747
https://blog.csdn.net/J080624/article/details/85318895