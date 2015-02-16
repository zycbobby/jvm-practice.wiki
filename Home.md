# 主要目的
工作中时常会遇到为什么tomcat很慢之类的问题，我们试图解决他。
另外一方面，我觉得JVM有一种Docker的味道

# 方法
1. 监控，配置一个JVM的启动，学会看懂基本的日志
2. 日志分析
3. 调优
4. 经验

# 实验

## 实验1：基本参数的配置
代码
```java
jp.co.worksap;

Program {

    main(String[] args) InterruptedException {
        i = ;
        (;;i++) {
            Thread.();
            System..println(i);
        }
    }
}
```

jvm 启动的脚本
```bash
java -Xmx32m -Xms32m -Xss256k\
 -XX:NewRatio=4 \
 -XX:SurvivorRatio=4 \
 -XX:PermSize=16m \
 -XX:+PrintGCDetails\
 -XX:+UseParallelGC \
 -Xloggc:gc.log \
 -cp ./target/jvm-* jp.co.worksap.Program

```
简单说说这几个参数的意思
Xmx和Xms分别标识堆（新生代，老生代，永久带(Perm)）的大小，
UseParallelGC标识使用并行GC（不是并发，那个是CMS（ConcMarkSweep））
Xloggc指定了Log的地址
PrintGCDetails基本上没有太大的开销
NewRatio指定了新生代和老生代的比例(新生代：老生代 = 1:4)
SurvivorRatio指定了两片存活区跟Eden区的比例，也就是（存活区1：存活区2：Eden = 1:1:4)

我们来看看结果
```log
15.187: [GC [PSYoungGen: 4608K->976K(5632K)] 4608K->984K(32256K), 0.0025170 secs] [Times: user=0.01 sys=0.00, real=0.00 secs]
43.995: [GC [PSYoungGen: 5584K->1024K(5632K)] 5592K->1376K(32256K), 0.0038840 secs] [Times: user=0.01 sys=0.00, real=0.00 secs]
140.019: [GC [PSYoungGen: 5632K->1008K(5632K)] 5984K->1392K(32256K), 0.0030220 secs] [Times: user=0.00 sys=0.00, real=0.01 secs]
256.008: [GC [PSYoungGen: 5616K->896K(5632K)] 6000K->1280K(32256K), 0.0034090 secs] [Times: user=0.02 sys=0.00, real=0.00 secs]
368.019: [GC [PSYoungGen: 5504K->928K(5632K)] 5888K->1312K(32256K), 0.0030290 secs] [Times: user=0.01 sys=0.00, real=0.01 secs]
480.021: [GC [PSYoungGen: 5536K->928K(5632K)] 5920K->1312K(32256K), 0.0048220 secs] [Times: user=0.01 sys=0.01, real=0.01 secs]
596.016: [GC [PSYoungGen: 5536K->160K(5632K)] 5920K->1328K(32256K), 0.0023210 secs] [Times: user=0.01 sys=0.00, real=0.00 secs]
708.024: [GC [PSYoungGen: 4768K->96K(5632K)] 5936K->1344K(32256K), 0.0009720 secs] [Times: user=0.00 sys=0.00, real=0.00 secs]
820.036: [GC [PSYoungGen: 4704K->128K(5632K)] 5952K->1400K(32256K), 0.0009690 secs] [Times: user=0.00 sys=0.00, real=0.00 secs]
```
我们一个区一个区看
Eden:

可以看到它最多可以有4638B，并且用了哥PSScavenge算法

Survivior:

最多可以有1M...

所以他们加起来就有6686KB

然后看看老区

最多竟然可以又26624KB。

26624+6686=33310，这个就是我们堆区的大小，所以本质上我觉得Perm应该不能算堆区吧？

最后看看Perm区,Perm区的内容是：用户定义的类的meta-data.
> The permanent generation is special because it holds meta-data describing user classes (classes that are not part of the Java language). Examples of such meta-data are objects describing classes and methods and they are stored in the Permanent Generation. Applications with large code-base can quickly fill up this segment of the heap which will causejava.lang.OutOfMemoryError: PermGen no matter how high your -Xmx and how much memory you have on the machine.

注意区别：
> JVM内存布局主要包含下面几个部分：
Java Virtual Machine Stack: 也就是我们常见的局部变量栈，线程私有，保存线程执行的局部变量表、操作栈、动态连接等。
Java Heap：我们最常打交道的内存区域，几乎所有对象的实例都在这个区域分配。所谓的GC基本上也就是跟这个区域打交道。
Method Area：包含被虚拟机加载的类、常量、静态变量等数据。


很明显她有16M，因为是我们指定的。



由于程序实在是太简单了，没有发生过FullGC


 - 这次垃圾回收使用了什么算法？就是并行回收，你可以参考内存模型那篇文章

## 实验2：内存dump出来，它到底回收了什么？
在JConsole里头，Bean>com.sun.management>HotSpotDiagnostic>操作>dumpHeap中，点击 dumpHeap按钮。生成的dump文件在java应用的根目录下面。

主要要给它一个p0变量标识文件的名字
当然这个文件是不可读的，我们要找个东西帮忙读一下
jhat $INPUT_FILE可以看，但是我还看不懂它写的是什么

IBM HeapAnalyzer 也差不多，但是看不出什么门道
java -jar ha456.jar heap.out

总体来说反映了堆里头有什么对象

## 实验3：给Tomcat设置JVM的启动参数

























