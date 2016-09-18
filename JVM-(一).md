# JVM学习（一）

1. Java内存模型
2. 类加载机制（还有待深入）

## 一 Java内存模型
### 1、运行时数据区域
#### 1.1 程序计数器
**程序计数器（Program Counter Register）**是一块较小的内存空间，可以看成是当前线程所执行的字节码的行号指示器。字节码解释器工作时就是通过改变这个计数器的值来选取吓一跳需要执行的字节码指令。

**线程私有**，每条线程都需要有一个独立的程序计数器，各条线程之间互不影响，独立存储。

如果线程正在执行一个Java Method， 这个计数器记录的是正在执行的虚拟机字节码指令的地址；

如果正在执行的 Native Method，这个计数器的值为空（Undefined）。

此内存区域是唯一一个在Java虚拟机规范中没有规定任何OutOfMemoryError的区域。

#### 1.2 Java虚拟机栈
**Java虚拟机栈（Java Virtual Machine Stacks）**

**线程私有**，生命周期与线程相同。

虚拟机栈描述的Java方法执行的内存模型: 每个方法在执行的同时，都会创建一个**栈帧（Stack Frame）**，用于存储**局部变量表、操作数栈、动态链接、方法出口**等信息。每个方法从调用直至执行完成的过程，就对应着一个栈帧在虚拟机栈中入栈到出栈的过程。

**局部变量表**存放了编译期可知的各种基本数据类型（boolean, byte, char, short, int, float, long ,double）, 对象引用（reference类型， 它不等同于对象本身，可能是一个指向对象起始地址的引用指针，也可能是一个代表对象的句柄或其他与此对象相关的位置）和returnAddress类型（指向了一条字节码指令的地址）  
其中64位长度的 long， double类型的数据会占用2个局部变量空间（slot），其余的数据类型只占用 1 个。

局部变量表  所需的内存空间在编译期间完成分配，当进入一个方法时，这个方法需要在 帧中分配多大的局部变量空间是完全确定的，这个方法在运行期间不会改变局部变量表的大小。

在Java虚拟机规范中，对这个区域规定了两种异常情况：

1. 如果线程请求的栈深度大于虚拟机所允许的深度，将抛出**StackOverflowError**异常；
2. 如果虚拟机栈可以动态扩展（当前大部分JVM都可以动态扩展，只不过Java虚拟机规范中也允许固定长度的虚拟机栈），如果扩展时无法申请到足够的内存，就会抛出**OutOfMemoryError**异常

#### 1.3 本地方法栈
**本地方法栈（Native Method Stack）** , 与虚拟机栈所发挥的作用是非常相似的，它们之间的区别不过是虚拟机栈为虚拟机执行的Java方法（也就是字节码）服务，而本地方法栈则为虚拟机使用到的Native方法服务。

有的虚拟机（如：Sun HotSpot）直接将本地方法栈和Java虚拟机展合二为一。

与Java虚拟机栈一样，本地方法栈区域也会抛出**StackOverflowError**和**OutOfMemoryError**异常。

#### 1.4 Java 堆
**Java堆（Java Heap）**

对大多数应用来说，Java Heap是Java虚拟机所管理的内存中最大的一块。

Java Heap 是被所有**线程共享**的一块区域，在**虚拟机启动时创建**。

此内存区域的**唯一目的就是存放对象实例**，几乎所有的对象实例都在这里分配。**Java虚拟机规范描述的是：所有的对象实例以及数组都要在堆上分配。**（ The heap is the runtime data area from which memory for all class instances and arrays is allocated ）。  
但，随着JTI编译器的发展与逃逸分析技术逐渐成熟，栈上分配、标量替换优化技术导致一些微妙的变化，使其变得不那么绝对了。

Java Heap是垃圾收集器管理的主要区域，因此很多时候也被称作为“GC”堆（Garbage Collected Heap）。

从**内存回收**的角度来看，由于现在收集器基本都采用分代收集算法，所以Java堆中还可以细分为：**新生代** 和 **老年代**；再细分： Eden空间， From Survivor空间， To Survivor空间等。（详见后面 GC 部分）

从**内存分配**的角度来看，线程共享的Java heap中可能划分出多个线程私有的分配缓存区（Thread Local Allocation Buffer， TLAB）。

无论如何划分，都与存放内容无关，无论哪个区域，存储的都仍然是对象实例，进一步划分的目的是为了更好的回收内存，或者更快的分配内存。

根据Java虚拟机规范的规定，Java Heap可以处于物理上不连续的内存空间中，只要逻辑上是连续的即可。

在实现时，Java heap可以实现成固定大小，也可以扩展的。当前主流了的JVM都是可扩展的（通过-Xmx和-Xms控制）

如果在堆中没有内存完成实例分配，并且堆也无法再扩展时，将会抛出**OutOfMemoryError**异常。

#### 1.5 方法区
**方法区（Method Area）**, 与Java heap一样是各个**线程共享**的内存区域。

**用于存储已被JVM加载的类信息、常量、静态变量、即时编译器编译后的代码等数据。**

虽然Java虚拟机规范把方法区描述为堆的一个逻辑部分，但是却有一个别名：No-Heap(非堆)，目的是与Java堆区分。

HotSpot虚拟机上的开发人员，习惯上把方法区成为“永久代”（Permanent Generation），其实两者不等价。

这个区域的内存回收目标主要是针对常量池的回收和对类型的卸载。

根据Java虚拟机规范的规定：当方法区无法满足内存分配的需求时，将会抛出OutOfMemoryError异常。

#### 1.6 运行时常量池
**运行时常量池（Runtime Constant Pool）**是**方法区**的一部分。Class文件中除了有类的版本、字段、方法、接口等描述信息外，还有一项信息是：常量池（Constant Pool Table），用于存放编译期生成的各种字面量和符号引用，这部分内容将在类加载后进入方法区的运行时常量池中存放。

运行时常量池相对于Class文件常量池的另外一个重要特征是：具备动态性。 Java并不需要常量一定只有在编译期才能产生，也就是并非预置入Class文件中常量池的内容才能进入方法区运行时常量池，运行期间也能将新的常量放入池中，这种特征被开发人员利用的比较多的就是String类的intern()方法。

当常量池无法再申请到内存时，会抛出 OutOfMemoryError异常。

#### 1.7 直接内存
**直接内存（Direct Memory）**， 并不是JVM运行时数据区的一部分，也不是虚拟机规范中定义的内存区域。但是这部分内存也被频繁使用，而且也可能导致OutOfMemoryError异常出现。

在jdk1.4中心加入了NIO类，引入了一种基于通道（Channel）与缓冲区（Buffer）的I/O方式， 它可以使用Native函数库直接分配堆外内存，然后通过一个存储在Java 堆中的DirectByteBuffer对象作为这块内存的引用进行操作。这样能在一些场景中显著提高性能，因为避免了在Java堆和Native堆中来回复制数据。



### 附：JVM 内存参数
* -Xmx 指定JVM的最大heap大小， e.g.: -Xmx256M
* -Xms 指定JVM的最小heap大小， 高并发应用，建议和 -Xmx一样，防止因为内存收缩/突然增大带来的性能影响
* -Xmn 指定JVM中New Generation的大小。这个参数很影响性能，如果你的程序需要比较多的临时内存，建议设置到512M，如果用的少，尽量降低这个数值，一般来说128/256足矣
* -XX:PermSize=<n> 指定JVM中Perm Generation的最小值，如：-XX:PermSize=32M。其实就是**方法区**。
* -XX:MaxPermSize=<n> 指定Perm Generation的最大值
* -Xss 指定线程栈大小，如：-Xss128k, 一般来说，webx框架下的应用需要256k。如果程序中有大规模的递归行为，考虑设置到512k/1M. **这个参数对性能的影响比较大的。**
* -XX:NewRatio=<n> 指定JVM中Old Generation heap size 与 New Generation的比例。在使用CMS GC的情况下此参数失效。
* -XX:SurvivorRatio=<n> 指定New Generation中 Eden Space与**一个**Survivor Space的Heap size 比例。例：-XX:SurvivorRatio=8, 那么New Generation为10M时，Eden Space为8M。
* -XX:MinHeapFreeRatio=<n> 指定JVM heap在使用率小于n的情况下，heap进行收缩。Xmx==Xms的情况下无效。
* -XX:MaxHeapFreeRatio=<n> 指定JVM heap在使用率大于n的情况下，heap进行扩张。Xmx==Xms的情况下无效。
* -XX:LargePageSizeInBytes=<n> 指定Java heap的分页页面大小。


## 二、GC与内存分配
### 1 综述
#### 1.1 可达性分析算法
在主流的商用编程语言实现中，都是通过**可达性分析（Reachability Analysis）**来判定对象是否存货的。

基本思想：通过一系列的称为“GC Roots”的对象作为起始点，从这些节点开始向下搜索，搜索所走过的路径称为“引用链（Reference Chain）”，当一个对象到GC Roots没有任何引用链相连的话（图论：从GC Roots到这个对象不可达）时，则证明这个对象是不可用的，所以判定为可回收对象。

在Java中，可作为GC Roots的对象包括下面几种：

1. 虚拟机栈（栈帧中的本地变量表）中引用的对象；
2. 方法区中类静态属性引用的对象；
3. 方法区中常量引用的对象；
4. 本地方法栈中JNI（即一般说的Native方法）引用的对象；

#### 1.2 引用
jdk1.2 之后，Java对引用的概念进行了扩充，将引用分为：**强引用（Strong Reference）、软引用（Soft Reference）、弱引用（Weak Reference）、虚引用（Phantom Reference）**4种。引用强度逐渐减弱。

* 强引用：指在程序代码之中普遍存在的，类似“Object obj = new Object()” 这类引用，只要强引用存在，GC就永远不会回收这些对象；
* 软引用：是用来描述一些还有用但并非必需的对象，对于软引用关联着的对象，在系统将要发生内存溢出异常之前，将会把这些对象列入回收范围之中进行二次回收。如果这次回收还没有足够的内存，才会抛出内存溢出异常。jdk1.2之后，提供：SoftReference类来实现软引用
* 弱引用：用来描述非必需对象的。但是它的强度比软引用更弱一些，被弱引用关联的对象只能生存到下一次gc之前。当gc工作室，无论当前内存是否足骨，都会回收掉只被弱引用关联的对象。在jdk1.2之后，提供 WeakReference类来实现弱引用。
* 虚引用：也称为幽灵引用或者幻影引用，它是最弱的一种引用关系。一个对象是否有虚引用的存在，完全不会对其生存时间构成影响，也无法通过虚引用来取得一个对象实例。为一个对象设置虚引用关联的唯一目的就是：**能在这个对象被gc回收时受到一个系统通知。**在jdk1.2之后，提供了 PhantomReference类来实现虚引用

##### 引用和队列的使用
强引用一班不会和队列一起使用

软引用可以和一个引用队列联合使用，一般软引用可以用来实现内存敏感的高速缓存，如果软引用的对象被gc回收，JVM就会把引用加入到与之关联的引用队列中去。

弱引用和引用队列一起使用，如果弱引用所引用的对象被回收了，JVM就会把这个弱引用加入到关联的队列中去

虚引用，在JVM回收虚引用时，会把这个虚引用放到与之挂念的引用队列中去。程序可以通过判断引用队列中是否已经引用了虚引用，来了解引用对象是否要被垃圾回收。程序如果发现某个虚引用已经被加入到引用队列，那么可以在所引用的对象内存前，采取一些逻辑处理

#### 1.3 对象生存还是死亡： finalize()方法
宣告一个对象的真正死亡，至少要经历两次标记过程：

如果对象在进行可达性分析后发现没有与GC Roots相连的引用链，那它将会被**第一次标记**并且执行一次筛选，筛选的条件是：此对象是否有必要执行finalize()方法。  
当对象没有覆盖finalize()方法，或者finalize()方法已经被虚拟机掉用过，虚拟机将这两种情况视为：“没有必要执行”；  

如果这个对象被判定为**有必要执行finalize()方法**，那么这个对象将会被放置在一个叫做F-Queue的队列之中，并且稍后由一个虚拟机自动建立的、低优先级的Finalizer线程去执行它。这里的“执行”值**虚拟机会触发这个方法，但并不承诺会等待它运行结束。**这样做的原因是：如果一个finalize()方法中执行缓慢，或者发生了死循环（更极端），将很可能会导致F-Queue队列中的其它对象永久处于等待状态，甚至导致整个内存回收系统崩溃。

finalize()方法是对象逃脱死亡命运的**最后一次**机会，稍后GC将对F-Queue队列中的对象进行第二次小规模标记，如果对象要在finalize()中成功拯救自己——只要重新与引用链中的任何一个对象建立关联即可，那么在第二次标记时，它将会被移除出“即将回收”的集合；如果对象这时候还没有逃脱，那基本还是那个它就真的被回收了。

#### 1.4 回收方法区
方法区（HotSpot中的永久代）

主要回收的内容：**废弃常量**和**无用的类**

判断一个常量是否是“废弃常量”比较简单

判断一个类是否是“无用的类”，比较严苛，需要同时满足下面3个条件：

1. 该类的所有实例都已经被回收，也就是Java Heap中不存在该类的实例；
2. 加载该类的ClassLoader已经被回收；
3. 该类对应的java.lang.Class对象没有在任何地方被引用，无法在任何地方通过反射访问该类的方法。

在大量使用发射、动态代理、CGLib等ByteCode框架、动态生成JSP以及OSGI这类频繁自定义ClassLoader的场景都需要虚拟机具备卸载的功能，以保证永久带不会溢出。

### 2 垃圾收集算法
算法思想
#### 2.1 标记-清除算法（Mark-Sweep）
分为：标记、清除 两个阶段。

首先标记处所有需要回收的对象，在标记完成后同意回收所有被标记的对象。

不足：

1. 效率问题。标记和清除两个过程效率都不高；
2. 空间问题。标记清除之后会喊声大量不连续的内存碎片，空间碎片太多可能会导致以后再程序运行过程需要分配较大对象时，无法找到足够的连续内存而不得不提前触发另外一次GC操作。

#### 2.2 复制算法（Copying）
为了解决效率问题，Copying算法就出现了。

它将可用内存容量划分为大小相等的两块，每次只使用其中的一块。当这一块内存用完了，就将还存活着的对象复制到另外一块上面，然后再把已使用过的内存空间一次清理掉。这样就使得每次都是对整个半区进行内存回收，内存分配时也就不用考虑内存碎片等复杂情况了，只要移动堆顶指针，按顺序分配内存即可，实现简单，运行高效。

不足：Copying算法的代价是将内存缩小为原来的一半。在对象仍然存活时，需要进行较多的复制操作，效率将会变低。

现在的商业JVM都采用这种收集算法来回收新生代，不过不是按照1：1，研究表明：新生代中的对象98%都是“朝生夕死”的。

将内存分为一块较大的Eden空间和两块较小的Survivor空间，每次使用Eden和其中一块Survivor。当回收时，将Eden和Survivor中还存活着的对象一次性复制到另外一块Survivor空间上，最后清理掉Eden和刚才使用过的Survivor空间。

Hotspot默认Eden：Survivor = 8：1 (-XX:SurvivorRatio=8)，也就是说每次新生代中可用的内存空间为整个新生代容量的90%。

当Survivor空间不够用时，需要依赖其他内存（这里只老年代）进行内存担保（Handle Promotion）。内存担保：当另外一块Survivor空间上没有足够空间存放上一次新生代收集下来的存活对象时，这些对象将直接通过分配担保机制进入老年代。

#### 2.3 标记-整理算法（Mark-Compact）
过程和 标记-清除算法一样，但后续步骤不是直接对可回收对象进行清理，而是：让所有存活的对象都向一端移动，然后直接清理掉端边界以外的内存。

#### 2.4 分代收集算法（Generational Collection）
根据对象的存活周期的不同，将内存划分为几块。

一般把Java堆分为：新生代和老年代，这样就可以根据各个年代的特点采用最适当的收集算法。

在新生代中，每次垃圾收集时都发现有大批的对象死去，只有少量存活，那就选复制算法。  
老年代中因为对象存活率高、没有额外空间对他进行分配担保，就必须使用“标记-清除”或“标记-整理”算法进行回收。


### 3 垃圾收集器

#### 先附上：JVM Client模式 & Server模式介绍
JVM Server模式与Client模式启动，最主要的差别自傲与：-Server模式启动时，速度较慢，但是一旦运行起来后，性能将会有很大的提升。可通过： java -version查看JVM处于什么工作模式

```
➜  ~ java -version
java version "1.8.0_91"
Java(TM) SE Runtime Environment (build 1.8.0_91-b14)
Java HotSpot(TM) 64-Bit Server VM (build 25.91-b14, mixed mode)
```
Server VM!

Server模式会尝试收集更多的系统性能信息，使用更复杂的优化算法对程序进行优化。

因此，当系统完全启动并进入运行稳定期后，Server模式的执行速度会远快于Client模式。

#### 3.1 Serial收集器
这个收集器是一个单线程收集器，但它的“单线程”的意义并不仅仅说明它只会只用一个CPU或一条收集线程去完成垃圾收集工作，更重要的是它进行垃圾收集时，必须停掉所有其它工作线程，直到它收集结束。

“Stop the world”，由虚拟机在后台自动发起和自动完成，在用户不可见的情况下吧用户正常工作的线程全部停掉，简直不能接受。

Serial收集器是虚拟机运行在**Client**模式下的默认新生代收集器。

有点：简单而高效（与其它收集器的单线程比）

#### 3.2 ParNew收集器
ParNew收集器是Serial收集器的多线程版本。除了使用多条线程进行垃圾收集之外，其余行为包括Serial收集器可用的所有控制参数（e.g.： -XX:SurvivorRatio、-XX:PretenureSizeThreshold、-XX:HandlePromotionFailure等）、收集算法、Stop The Wold、对象分配规则、回收策略等都与Serial收集器完全一样。

是许多运行在**Server**模式下的虚拟机中首选的新生代收集器，

有一个很重要的与性能无关的原因：除了Serial收集器外，目前只有它能与CMS收集器配合工作

注：

* 并行（Parallel）：指多条垃圾收集线程并行工作，但此时用户线程仍然处于等待状态；
* 并发（Concurrent）：指用户线程与垃圾收集线程同时执行（但不一定并行，可能会交替执行），用户程序在继续运行，而垃圾收集程序运行在另一个CPU上。


附：可以使用 -XX:ParallelGCThreads参数来限制垃圾收集的线程数。

#### 3.3 Parallel Scavenge 收集器
新生代收集器，使用Copying算法，并行的多线程收集器

Parallel Scavenge收集器的关注点与其它收集器不同。  
CMS等收集器关注点是：尽可能地缩短垃圾收集时用户线程的停顿时间  
Parallel Scavenge收集器的目标是：达到一个可控制的吞吐量（Throughput）。

ps：吞吐量：就是CPU用于运行用户代码的时间与CPU总消耗时间的比值，即：吞吐量 = 运行用户代码时间 / （运行用户代码时间 + 垃圾收集时间）

适合在后台运算而不需要太多交互的任务。

提供了两个参数用于控制精确控制吞吐量

1. -XX:MaxGCPauseMillis 控制最大垃圾收集的停顿时间。允许的值是一个大于0的毫秒数，GC的停顿时间是以牺牲吞吐量和新生代空间来换取的
2. -XX:GCTimeRatio 吞吐量大小。是一个大于0且小于100的整数，也就是垃圾收集时间的占比，相当于吞吐量的倒数

还有一个参数：

* -XX:+UseAdaptiveSizePolicy 这是一个开关参数，当这个参数打开之后，就不需要手工指定新生代的大小(-Xmn)、Eden与Survivor区的比例（-XX:SurvivorRatio）、晋升老年代对象年龄（-XX:PretenureSizeThreshold）等细节参数了，虚拟机会根据当前系统的运行情况收集性能监控信息，动态的调整这些参数以提供最合适的停顿时间或者最大吞吐量。这种调节方式称为：GC自适应的调节策略（GC Ergonomics）

#### 3.4 Serial Old收集器
Serial Old是Serial收集器的老年代版本，单线程收集器，使用“标记-整理”算法、

主要意义：给Client模式下的虚拟机使用

如果用在Server模式下，那么它主要有两大用途：

1. 在JDK1.5以及之前的版本中与Parallel Scavenge收集器搭配使用
2. 作为CMS收集器的后备预案，在并发收集发生Cocurrent Mode Failure时使用。

#### 3.5 Parallel Old收集器
Parallel Old是Parallel收集器的老年代版本，多线程收集器，使用“标记-整理”算法。

jdk1.6才提供的

#### 3.6 CMS收集器
CMS( Concurrent Mark Sweep) 收集器是一种以获取最短回收停顿时间为目标的收集器。

标记-清除 算法。不过较为复杂一些。 整个过程分为4个步骤：

1. 初始标记（CMS initial mark）
2. 并发标记（CMS concurrent mark）
3. 重新标记（CMS remark）
4. 并发清除（CMS concurrent sweep）

其中初始标记、重新标记 仍然需要“Stop the world”.

* **初始标记** 仅仅只是标记一下GC Roots能直接关联到的对象，速度很快；
* **并发标记** 就是进行GC Roots Tracing的过程；
* **重新标记** 则是为了修正并发标记期间因为用户程序继续运行而导致的标记产生变动的那一部分对象的标记记录，这个阶段的停顿时间一般会比初始标记阶段稍长一些，但远比并发标记的时间短。

由于整个过程中耗时最长的并发标记和并发清除过程，收集器线程都可以与用户线程一起工作，所以，从总体上来说，CMS收集器的内存回收过程是与用户线程一起并发执行额。

优点：并发收集，低停顿

三个明显的缺点：

1. CMS收集器对CPU资源非常敏感。CMS默认启动的回收线程数是：（CPU数量 + 3）/ 4 。也就是当CPU在4个以上是，并发回收时垃圾收集线占用不少于25%的CPU资源，并且随着CPU数量的增加而下降。当CPU不足4个时，比如2个，CMS对用户程序的影响就可能变得很大。为应付这种情况，虚拟机提供了一种称为：增量式并发收集器(Incremental Concurrent Mark Sweep / i-CMS)的CMS收集器的变种（不提倡使用。）
2. CMS收集器无法处理浮动垃圾（Floating Garbage），可能出现“Concurrent Mode Failure”失败而导致另一次Full GC的产生。由于CMS并发清理阶段用户线程还在运行着，伴随着程序运行自然就还会有新的垃圾不断产生，这一部分垃圾出现在标记过程之后，CMS无法在当次收集中处理掉它们，只好留待下一次GC时再清理掉。这一部分垃圾称为“浮动垃圾”。由于在垃圾回收阶段，用户线程还需要运行，那么就还需要预留有足够的内存空间给用户线程使用，因此CMS收集器不能像其他收集器那样等到老年代几乎完全被填满再进行收集，需要预留一部分空间提供并发收集时的程序运作使用。**启动阈值**。在jdk1.5，CMS收集器当老年代使用了68%的空间后，就会激活CMS，可通过参数： -XX:CMSInitiatingOccupancyFraction的值来提高触发百分比，以便降低内存回收次数从而获取更好的性能。在jdk1.6中，这个启动阈值提升到92%。（重要）要是CMS运行期间预留的内存无法满足程序需要，就会出现一次“Concurrent Mode Failure”失败，这是虚拟机会启动后备预案：临时启动Serial Old收集器来重新进行老年代垃圾收集，这样停顿的时间就长了。so.....参数-XX:CMSInitiatingOccupancyFraction设置的太高很容易导致大量的“Concurrent Mode Failure”失败，性能反而降低。
3. CMS的GC算法是“标记-清除”，意味着收集结束时，会产生大量的空间碎片。空间碎片过多，将会给大对象分配带来很大的麻烦，往往老年代还有很大空间剩余，但是无法找到足够大的空间来分配当前对象，不得不提前出发一次 Full GC。为了解决这个问题，虚拟机提供了两个参数：
	-XX:+UseCMSCompactAtFullCollection开关参数（默认是开启的）， 在CMS收集器要出发Full GC之前，开启内存碎片整理。内存整理是无法并发的。所以停顿时间会变长。
	—XX:CMSFullGCsBeforeCompaction 设置执行多少次不压缩的**Full GC**后，紧着来一次带压缩。默认值为0，表示每次进入Full GC都进行碎片整理。
	
### 3.7 G1收集器
**G1(Garbage-First)**

G1将整个Java heap划分为多个大小相等的独立区域（Region），虽然还保留有新生代和老年代的概念，但新生代和老年代不再是物理隔离的了

G1收集器之所以能建立可预测的停顿时间模型，是因为它可以有计划地避免在整个Java heap中进行全区域的垃圾收集。G1跟踪各个Region里面的垃圾堆积的价格大小（回收所获得的空间大小以及回收所需要的时间的经验值），在后台维护了一个**优先队表**，**每次根据允许的收集时间，优先回收价值最大的Region**（Garbage-First名称由来）。

这种使用Region划分内存空间以及优先级的区域回收方式，保证了G1收集器在有限的时间内可以获取尽可能高的收集效率。

与其它收集器吓你具有的特点：

* 并行与并发
* 分代收集
* 空间整合 与CMS的“Mark-Sweep”不同，G1整体上来看是基于“Mark Compact”算法实现的收集器，从局部（两个Region之间）上来看是基于Copying算法实现的。但无论如何，这两种算法都不会产生内存空间碎片，收集后能提供规整的可用内存。
* 可预测的停顿 

在G1收集器中，Region之间的对象引用以及其他收集器中的新生代与老年代之间的对象引用，虚拟机都是使用Remembered Set来避免全堆扫描的。G1中每个Region都有一个与之对应的Remembered Set，虚拟机发现程序在对Reference类型的数据进行写操作时，会产生一个Write Barrier暂时中断写操作，检查Reference引用的对象是否处于不同的Region之中，如果是：便通过CardTable把相关信息记录到被引用对象所属的Region的Remembered Set之中。这样在GC时，在GC Roots的枚举范围中加入Remembered Set即可保证不需要进行全堆扫描也不会有遗漏

不计算维护Remembered Set的操作，G1可分为以下几个步骤：

1. 初始标记（Initial Marking）
2. 并发标记（Concurrent Marking）
3. 最终标记（Fianl Marking）
4. 筛选回收（Live Data Counting and Evacuation）

* **初始标记** 仅仅只是标记一下GC Roots能直接关联到的对象，并且修改TAMS（Next Top at Mark Start）的值，让下一阶段用户程序并发运行时，能在正确可用的Region中创建新对象。这阶段需要**停顿线程，但耗时很短**。
* **并发标记** 从GC Roots开始对堆中对象进行可达性分析，找出存活的对象。这阶段**耗时长**，但是与用户线程**并发**执行。
* **最终标记** 为了修正在并发标记期间因用户程序继续运作而导致标记产生变动的那一部分标记记录，虚拟机将这段时间对象变化记录在线程Remembered Set Logs里面，最终标记阶段需要把Remembered Set Logs的数据合并到Remembered Set中。这阶段需要**停顿线程**，但是可**并行执行**。
* **筛选回收** 首先对各个Region的回收截止和成本进行排序，根据用户所期望的GC停顿时间来制定回收计划

### 4 内存分配及回收策略
对象的内存分配，往大方向将，就是在heap上分配，对象主要分配在新生代的Eden区上，如果启动了本地线程分配缓冲，将按线程优先在TLAB上分配。少数情况下，也可能直接分配在老年代中，分配的规则并不是100%固定的，取决于使用的是哪一种收集器组合，还有JVM的参数设置。

JVM提供 -XX:+PrintGCDDetails 参数启动收集日志打印日志

注：

* **新生代GC（Minor GC）**:指发生在新生代的垃圾收集动作，因为Java对象大多都具备朝生夕死的特性，所以Minor GC非常频繁，一班回收速度也比较快。
* **老年代GC（Major GC / Full GC）**:指发生在老年代的GC，出现Major GC，经常会伴随至少一次Minor GC（但非绝对）。Major GC的速度一般会比Minor GC慢10倍以上。

Serial / Serial Old 收集器下：
#### 4.1 对象优先分配在 Eden区
大多数情况下，对象在新生代的Eden区分配。当Eden去没有足够的空间进行分配时，JVM将发起一次 **Minor GC**。

#### 4.2 大对象直接进入老年代
所谓的大对象是指，需要大量连续内存空间的Java对象，最典型的就是那种很长的字符串以及数组。经常出现大对象容易导致内存还有不少空间时，就提前触发GC以获取足够的连续空间来存放大对象。

JVM提供了一个参数： -XX:PretenureSizeThreshold， 大于这个设置的值得对象直接在老年代分配。目的是：避免在Eden区以及两个Survivor区之间发生大量的内存复制。

注：XX:PretenureSizeThreshold参数只对Serial和ParNew收集器有效。

#### 4.3 长期存活的对象将进入老年代
JVM给每个对象定义了一个：对象年龄(Age)计数器.

如果对象在Eden区出生并经过一次Minor GC后仍然存活，并且能被Survivor容纳的话，将被移动到Survivor空间中，并且对象年龄设为1。对象在Survivor区中每经历一次Minor GC，Age 就加一，当它的年龄增加到一定程度（默认15岁），就会被晋升到老年代中。ps：对象晋升到老年代的阈值可以通过参数： -XX:MaxTenuringThreshold设置

#### 4.4 动态对象年龄判定
为了能更好的适应不同程序的内存状况，虚拟机并不是永远地要求对象的年龄必须达到MaxTenuringThreshold值才能晋升老年代。

如果在Survivor空间中相同年龄的所有对象大小的总和大于Survivor空间的一半，年龄大于或等于该年龄的对象将可以直接进入老年代，无须等到MaxTenuringThreshold中要求的Age。

#### 4.5 空间分配担保
在发生Minor GC前，JVM会先检查老年代最大可用的连续内存空间是否大于新生代所有对象的总空间，  
如果大于：那么Minor GC可以确保是安全的；  
如果小于：那么JVM会查看HandlePromotionFailure设置值是否允许担保失败。  
	如果允许：那么会继续检查老年代最大可用连续空间是否大于历次晋升到老年代对象的平均大小，   
		如果大于，将尝试进行一次Minor GC，尽管这次GC是有风险的；如果小于，或者HandlePromotionFailure设置不允许冒险，那这时将进行一次Full GC。

经验值。


## 类加载机制（还需深入）
类从倍加早到虚拟机内存中开始，到卸载出内存位置，它的整个生命周期包括：

加载（Loading）、验证（Vertification）、准备（Preparation）、解析（Resolution）、初始化（Initialization）、使用（Using）、卸载（Unloading）7个阶段。

其中 验证、准备、解析 3个阶段统称为：连接（Linking）

### 1 类加载过程

#### 1.1 加载 Loading
加载 是 类加载过程中的一个阶段。JVM做三件事：

1. 通过一个类的全限定名来获取定义此类的二进制字节流；
2. 将这个字节流所代表的静态存储结构转化为方法区的运行时数据结构；
3. 在内存中生成一个代表这个类的java.lang.Class对象，作为方法区这个类的各种数据的访问入口。


#### 1.2 验证 Vertification
验证是连接阶段的第一步，这一阶段的目的：是为了确保Class文件的字节流中包含的信息符合当前JVM的要求，并且不会危害JVM自身的安全。

如果验证到输入的字节流不符合Class文件格式的约束，JVM就会抛出一个java.lang.VertifyError异常或其子类异常。

##### 1.文件格式验证。
第一段要验证字节流是否符合

1. 魔数
2. 主、次版本号
3. 常量池是否有不支持的类型
4. 指向常量的各种索引值中是否有指向不存在的常量或不符合类型的常量
5. Class文件中各个部分及文件本身是否有被删除的或附加的其他信息
6. ......

这阶段的验证是基于**二进制字节**流进行的，只有通过了这个阶段的验证，字节流才会进入内存的方法区中进行存储。so.....后面的3个阶段的验证都是基于方法区的存储结构进行的，不会再直接操作字节流。

##### 2.元数据验证
第二阶段是对**字节码**描述的信息进行**语义分析**，以保证其描述的信息符合Java语言规范的要求。

1. 这个类是否具有父类（除java.lang.Object类外，所有的类都应有父类）；
2. 这个类的父类是否继承了不允许继承的类（被final修饰的类）；
3. 如果这个类不是抽象类，是否实现了其父类或接口之中要求实现的所有方法；
4. 类中的字段、方法是否与父类产生了矛盾（e.g. 覆盖了父类的final字段，或者出现不符合规则的方法重载等）
5. ........

第二阶段主要是对类的元数据信息进行语义校验，保证不存在不符合Java语言规范的元数据信息。

##### 3.字节码验证
第三阶段是整个验证过程中最复杂的一个阶段，主要目的是通过数据流和控制流分析，确定程序语义是合法的、符合逻辑的。

在第二阶段对元数据信息中的数据类型做完校验后，这个阶段将对类的方法体进行校验分析，保证被校验类的方法在运行时不会做出危害JVM安全的事件。e.g.

1. 保证任意时刻操作数栈的数据类型与指定代码序列都能配合工作;
2. 保证跳转至零不会跳转到方法体以外的字节码指令上；
3. 保证方法体中的类型转换时有效的。
4. ........

如果一个方法体没有通过了字节码验证，那么肯定是有问题；如果通过了，也不能说明其一定就是安全的。

##### 5.符号引用验证
最后一个阶段的校验发生在虚拟机将符号引用转化为直接引用的时候，这个转化动作将在连接的第三个阶段——解析阶段中发生。

符号引用验证可以看做是是对类自身以外（常量池中的各种符号引用）的信息进行匹配性校验

1. 符号引用通过字符串描述的全限定名是否能找到对应的类
2. 在指定类中是否存在符合方法的字段描述符以及简单名称所描述的方法和字段
3. 符号引用中的类、字段、方法的访问性（private, protected, public, default）是否可以被当前类访问
4. .......

符号引用验证的目的：确保解析动作能正常执行，如果无法通过符号引用验证，那么将会抛出一个 java.lang.IncompatibleClassChangeError异常的子类，如：java.lang.IllegalAccessError、java.lang.NoSuchFieldError、java.lang.NoSuchMethodError等。

验证阶段很重要，但不是一定必要的（因为对程序运行期没有影响）。如果所运行的代码（包括自己编写的及第三方包中的代码）都已经被反复使用和验证过，那么在实施阶段就可以考虑使用 -Xverify:none参数来关闭大部分的类验证措施，以缩短JVM类加载的时间。

#### 1.3 准备 Preparation
准备阶段是正式为类变量分配内存并设置类变量初始值的阶段，这些变量所使用的内存都将在方法区中进行分配。

注意：

1. 这时候进行内存分配的仅包括：类变量（被static修饰的变量），不包括实例变量，实例变量将会在对象实例化时随着对象一起分配在Java heap中。
2. 这里说的 初始值 “通常情况”下是 数据类型的 **零值**。e.g.

```
public static int value = 123;
```
那变量value在准备阶段过后的初始值是0，而不是123，因为这时候尚未开始执行任何Java方法，而把value赋值为123的putstatic执行时程序被编译后，存放于类构造器\<cinit>()方法之中，所以把value赋值为123的动作将在初始化阶段才会执行。

“特殊情况”：如果类字段的字段属性中存在 ConstantValue属性，那么准备阶段变量value就会被初始化为ConstantValue属性所指定的值，

```
public static final int value = 123;
```
编译时Javac将会把value生成ConstantValue属性，在准备阶段JVM就会根据ConstantValue的设置将value赋值为123.


#### 1.4 解析 Resolution
解析阶段是JVM将常量池内的**符号引用替换为直接引用**的过程。

* 符号引用（Symbolic References）：符号引用以一组符号来描述所引用的目标，符号可以是任何形式的字面量，只要使用时能无歧义地定位到目标即可。符号引用于JVM的内存布局无关，引用的目标并不一定已经加载到内存中。各种虚拟机实现的内部布局可以各不相同，但是它们能接受的符号引用必须都是一致的，因为符号引用的字面量形式明确定义在JVM规范的Class文件格式中。
* 直接引用（Direct References）：直接饮用可以是直接指向目标的指针、相对偏移量或是一个能间接定位到目标的句柄。直接引用是和JVM实现的内存布局相关的，同一个符号引用在不同虚拟机实例上翻译出来的直接饮用一般不会相同。如果有了直接引用，那引用的目标必定已存在于内存中。

解析的时间并没有做规定，只要发生在 xxxx（太多了，自己百度或者看书吧） 指定执行之前就可以。

解析动作主要针对：类或接口、字段、类方法、接口方法、方法类型、方法句柄 和调用点限定符 7类符号引用进行。
（太复杂，待深入.....日后再来补充）

#### 1.5 初始化 Initialization
类初始化阶段是类加载的最后一步。前面的加载阶段用户应用程序可以通过自定义类加载器参与之外，其余动作完全由JVM主导控制。到了初始化阶段，才真正开始执行类中定义的Java程序代码（或者说字节码）

初始化阶段是执行类构造器\<cinit>()方法的过程。

特点：

* \<cinit>()方法是由编译器自动收集类中所有的**类变量的赋值动作** 和 **静态语句块(static{})**中的语句合并产生的，收集顺序由语句在源文件中出现的顺序决定的。**静态语句块中只能访问到定义在静态语句块之前的变量**，定义在它之后的变量，在前面的静态语句块中可以赋值，但是不能访问。

```
public class Test{
	static{
		i = 0;						// 给变量赋值正常通过
		System.out.println(i);		// 这句编译器会提示“非法向前引用”
	}
	static int i = 1;
}
```

* \<cinit>()方法与类的构造函数（或者说实例构造器\<init>()方法）不同，它不需要显式地调用父类构造器，JVM会保证在子类的\<cinit>()方法执行之前，父类的\<cinit>()已经执行完毕。因此在JVM中第一个被执行的\<cinit>()一定是java.lang.Object。
* 由于父类的\<cinit>()方法先执行，也就意味着**父类中定义的静态语句块**要优先于子类的变量**赋值操作**。

```
static class Parent{
	public static int A = 1;
	static{
		A = 2;
	}
}

static class Sub extends Parent{
	public static int B = A;
}

public static void main(String[] args){
	System.out.println(Sub.B);		// 字段B的值为2而不是1，因为优先父类的static语句块，而不是子类赋值操作。
}
```
* \<cinit>()方法对类和接口来说并不是必须的。若勒种没有static语句块，也没有对变量的赋值操作，编译器可以不为此类生成\<cinit>()方法。
* **接口中不能使用static语句块**，但仍然有变量初始化的赋值操作，因此接口与类一样，也会生\<cinit>()方法。但接口与类不同的是：**执行接口的\<cinit>()方法不需要先执行父接口\<cinit>()方法**。只有当父接口中定义的变量使用时，父接口才会初始化。另外，接口的实现类在初始化时也一样不会执行接口的\<cinit>()方法。
* JVM会保证一个类的\<cinit>()方法在多线程环境中被正确的加锁、同步，如果多线程同时去初始化一个类，那么只会有一个线程去执行这个类的\<cinit>()方法，其他线程都需要阻塞等待，直到活动线程执行\<cinit>()方法完毕。


### 2 类加载器
JVM设计团队把类加载阶段中的“通过一个类的全限定名来获取描述此类的二进制字节流”这个动作放到JVM外部去实现，以便让应用程序自己决定如何去获取所需的类。实现这个动作的代码模块称为“类加载器”。

#### 2.1 类与类加载器
类加载器虽然只用于实现类的加载动作。但作用却不限于此。

**对于任意一个类，都需要由加载它的类加载器和这个类本身一同确立其在Java虚拟机中的唯一性，每一个类加载器都拥有一个独立的类名称空间。** 即：比较两个类是否“相等”，只有在这两个类是由同一个类加载器加载的前提下才有意义，否则，即使这两个类来源于同一个Class文件，被同一个虚拟机加载，只要加载它们的类加载器不同，这两个类就必定不相等。ps：此处的“相等”，包括代表类的Class对象的equals()方法、isAssignableFrom()方法、isInstance()方法的返回结果，也包括使用 instanceof 关键字做对象的所属关系判定等情况。

```
package com.happy.common.util;

import java.io.IOException;
import java.io.InputStream;

/**
 * @author Derek.Wu
 * @Date 2016年09月18日
 */
public class ClassLoaderTest {

    public static void fun(){
        System.out.println("com.happy.common.util.ClassLoaderTest.fun()");
    }

    public static void main(String[] args) throws Exception{
        ClassLoader myLoader = new ClassLoader() {
            @Override
            public Class<?> loadClass(String name) throws ClassNotFoundException {
                try{
                    String fileName = name.substring(name.lastIndexOf(".") + 1) + ".class";
                    InputStream is = getClass().getResourceAsStream(fileName);
                    if(is ==null){
                        return super.loadClass(name);
                    }
                    byte[] b = new byte[is.available()];
                    is.read(b);
                    return defineClass(name, b, 0, b.length);
                } catch (IOException e) {
                    throw new ClassNotFoundException(name);
                }
            }
        };

        Object obj1 = myLoader.loadClass("com.happy.common.util.ClassLoaderTest").newInstance();
        System.out.println(obj1.getClass());  // class com.happy.common.util.ClassLoaderTest
        System.out.println(obj1 instanceof com.happy.common.util.ClassLoaderTest); // false
        System.out.println(obj1 instanceof java.lang.Object); // true
        //obj1.fun();

        Object obj2 = new Object();
        System.out.println(obj2.getClass());   // class java.lang.Object
        System.out.println(obj2 instanceof Object); //

        //ClassLoaderTest obj3 = myLoader.loadClass("com.happy.common.util.ClassLoaderTest").newInstance();
        ClassLoaderTest obj3 = new ClassLoaderTest();
        System.out.println(obj3.getClass()); //class com.happy.common.util.ClassLoaderTest
        System.out.println(obj3 instanceof com.happy.common.util.ClassLoaderTest); // true
        System.out.println(obj3 instanceof java.lang.Object); //
        obj3.fun();//ok

    }

}
```
Output：

```
class com.happy.common.util.ClassLoaderTest
false
true
class java.lang.Object
true
class com.happy.common.util.ClassLoaderTest
true
true
```
Some thing interesting......还需要再深入（TODO）

#### 2.2 双亲委派模型
从Java虚拟机的角度来讲，只存在两种不同的类加载器：

1. 启动类加载器（Bootstrap ClassLoader）,这个类加载器是用C++实现的，是JVM自身的一部分；
2. 所有其它的类加载器，都是由Java语言实现的，独立于JVM外部，并且全部都继承自 java.lang.ClassLoader
ps：还可以划分的更细些。

* 启动类加载器（Bootstrap ClassLoader）：这个类加载器负责将存放在\<JAVA_HOME>/lib目录中的，或者被 -Xbootclasspath参数指定的路径中的，并且是虚拟机是别的（仅按照文件名识别，如rt.jar，名词不符合即使放在lib目录也不会被加载）类库加载到虚拟机内存中。启动类加载器无法被Java程序直接引用，用户在编写自定义加载器时，如果需要把加载请求委派给**引导类加载器(Bootsstrap ClassLoader)**，那直接使用**null代替**(*见java.lang.Class.getClassLoader(), ps:深入理解JVM中说，此方法在java.lang.ClassLoader中，可是我只在java.lang.Class中找到，不知道是否是因为JDK版本的原因，我的JDK版本是1.8.0_91*) 即可。

```
/**
     * Returns the class loader for the class.  Some implementations may use
     * null to represent the bootstrap class loader. This method will return
     * null in such implementations if this class was loaded by the bootstrap
     * class loader.
     *
     * <p> If a security manager is present, and the caller's class loader is
     * not null and the caller's class loader is not the same as or an ancestor of
     * the class loader for the class whose class loader is requested, then
     * this method calls the security manager's {@code checkPermission}
     * method with a {@code RuntimePermission("getClassLoader")}
     * permission to ensure it's ok to access the class loader for the class.
     *
     * <p>If this object
     * represents a primitive type or void, null is returned.
     *
     * @return  the class loader that loaded the class or interface
     *          represented by this object.
     * @throws SecurityException
     *    if a security manager exists and its
     *    {@code checkPermission} method denies
     *    access to the class loader for the class.
     * @see java.lang.ClassLoader
     * @see SecurityManager#checkPermission
     * @see java.lang.RuntimePermission
     */
    @CallerSensitive
    public ClassLoader getClassLoader() {
        ClassLoader cl = getClassLoader0();
        if (cl == null)
            return null;
        SecurityManager sm = System.getSecurityManager();
        if (sm != null) {
            ClassLoader.checkClassLoaderPermission(cl, Reflection.getCallerClass());
        }
        return cl;
    }
```

* 扩展类加载器（Extension ClassLoader）:这个加载器由sun.misc.Launcher$ExtClassLoader实现，它负责加载\<JAVA_HOME>/lib/ext目录中的，或者被java.ext.dirs系统变量所指定的路径中的所有类库。开发者可直接使用。
* 应用程序类加载器（Application ClassLoader）：这个类加载器由sun.misc.Launcher$AppClassLoader实现。由于这个类加载器是ClassLoader中的getSystemClassLoader()方法的返回值，所以一般也称为：系统类加载器。负责加载用户类路径（ClassPath）上所指定的类库，开发者可以直接使用这个类加载器。如果应用程序没有自定义过自己的类加载器，一般情况下这个就是程序中默认的类加载器。

java.lang.ClassLoader.getSystemClassLoader()如下：


```
    /**
     * Returns the system class loader for delegation.  This is the default
     * delegation parent for new <tt>ClassLoader</tt> instances, and is
     * typically the class loader used to start the application.
     *
     * <p> This method is first invoked early in the runtime's startup
     * sequence, at which point it creates the system class loader and sets it
     * as the context class loader of the invoking <tt>Thread</tt>.
     *
     * <p> The default system class loader is an implementation-dependent
     * instance of this class.
     *
     * <p> If the system property "<tt>java.system.class.loader</tt>" is defined
     * when this method is first invoked then the value of that property is
     * taken to be the name of a class that will be returned as the system
     * class loader.  The class is loaded using the default system class loader
     * and must define a public constructor that takes a single parameter of
     * type <tt>ClassLoader</tt> which is used as the delegation parent.  An
     * instance is then created using this constructor with the default system
     * class loader as the parameter.  The resulting class loader is defined
     * to be the system class loader.
     *
     * <p> If a security manager is present, and the invoker's class loader is
     * not <tt>null</tt> and the invoker's class loader is not the same as or
     * an ancestor of the system class loader, then this method invokes the
     * security manager's {@link
     * SecurityManager#checkPermission(java.security.Permission)
     * <tt>checkPermission</tt>} method with a {@link
     * RuntimePermission#RuntimePermission(String)
     * <tt>RuntimePermission("getClassLoader")</tt>} permission to verify
     * access to the system class loader.  If not, a
     * <tt>SecurityException</tt> will be thrown.  </p>
     *
     * @return  The system <tt>ClassLoader</tt> for delegation, or
     *          <tt>null</tt> if none
     *
     * @throws  SecurityException
     *          If a security manager exists and its <tt>checkPermission</tt>
     *          method doesn't allow access to the system class loader.
     *
     * @throws  IllegalStateException
     *          If invoked recursively during the construction of the class
     *          loader specified by the "<tt>java.system.class.loader</tt>"
     *          property.
     *
     * @throws  Error
     *          If the system property "<tt>java.system.class.loader</tt>"
     *          is defined but the named class could not be loaded, the
     *          provider class does not define the required constructor, or an
     *          exception is thrown by that constructor when it is invoked. The
     *          underlying cause of the error can be retrieved via the
     *          {@link Throwable#getCause()} method.
     *
     * @revised  1.4
     */
    @CallerSensitive
    public static ClassLoader getSystemClassLoader() {
        initSystemClassLoader();
        if (scl == null) {
            return null;
        }
        SecurityManager sm = System.getSecurityManager();
        if (sm != null) {
            checkClassLoaderPermission(scl, Reflection.getCallerClass());
        }
        return scl;
    }

    private static synchronized void initSystemClassLoader() {
        if (!sclSet) {
            if (scl != null)
                throw new IllegalStateException("recursive invocation");
            sun.misc.Launcher l = sun.misc.Launcher.getLauncher();
            if (l != null) {
                Throwable oops = null;
                scl = l.getClassLoader();
                try {
                    scl = AccessController.doPrivileged(
                        new SystemClassLoaderAction(scl));
                } catch (PrivilegedActionException pae) {
                    oops = pae.getCause();
                    if (oops instanceof InvocationTargetException) {
                        oops = oops.getCause();
                    }
                }
                if (oops != null) {
                    if (oops instanceof Error) {
                        throw (Error) oops;
                    } else {
                        // wrap the exception
                        throw new Error(oops);
                    }
                }
            }
            sclSet = true;
        }
    }
```
有必要的话，可以写自定义的类加载器。

类加载器之间的这种层次关系，称之为：类加载器的双亲委派模型（图自己百度一个吧）

双亲委派模型要求：除了顶层的启动类加载器外，其余的类加载器都应当有自己的父类加载器。这里的类加载器之间的父子关系一般不会以继承的关系来实现，而是都是使用组合（Composition）关系来复用父加载器的代码。

##### 双亲委派模型工作过程
如果一个类加载器收到了类加载的请求，它首先不会自己尝试去加载这个类，而是把这个请求委派给父类加载器去完成，每一个层次的类加载器都是如此，因此所有的家在请求最终都应该传送到顶层的启动类加载器中，只有当父类加载器反馈自己无法完成这个加载请求（它的搜索范围中没有找到所需的类）时，子加载器才会尝试自己去加载。


使用双亲委派模型来组织类加载器之间的关系，有一个显而易见的好处就是：Java类随着它的类加载器一起具备了一种带有优先级关系的层次关系。例如：java.lang.Object，存放在rt.jar中，由Bootstrap ClassLoader加载。如果自己写一个Object的同名类。
我自己试了一下，写了一个Object同名类，然后Run，然后报错如下：第一个Information
![自己建了一个Object类之后](http://img.blog.csdn.net/20160918234243453)
《深入理解Java虚拟机》说，可以正常编译，但是无法被加载运行。这里好像编译都出错了。

然后，我又只单独写了一个TestObject.java

```
public class TestObject{

	public static void main(String[] args){
		Object obj = new Object();
		obj.fun();
	}

}

class Object{
	public void fun(){
		System.out.println("自定义Object");
	}
}

```
![运行结果](http://img.blog.csdn.net/20160918235514458)
编译OK，运行OK，很困惑啊！！！（**TODO Derek 先放着，回过头来再研究一遍这里。**）

双亲委派模型的代码如下：

```
/**
     * Loads the class with the specified <a href="#name">binary name</a>.
     * This method searches for classes in the same manner as the {@link
     * #loadClass(String, boolean)} method.  It is invoked by the Java virtual
     * machine to resolve class references.  Invoking this method is equivalent
     * to invoking {@link #loadClass(String, boolean) <tt>loadClass(name,
     * false)</tt>}.
     *
     * @param  name
     *         The <a href="#name">binary name</a> of the class
     *
     * @return  The resulting <tt>Class</tt> object
     *
     * @throws  ClassNotFoundException
     *          If the class was not found
     */
    public Class<?> loadClass(String name) throws ClassNotFoundException {
        return loadClass(name, false);
    }

    /**
     * Loads the class with the specified <a href="#name">binary name</a>.  The
     * default implementation of this method searches for classes in the
     * following order:
     *
     * <ol>
     *
     *   <li><p> Invoke {@link #findLoadedClass(String)} to check if the class
     *   has already been loaded.  </p></li>
     *
     *   <li><p> Invoke the {@link #loadClass(String) <tt>loadClass</tt>} method
     *   on the parent class loader.  If the parent is <tt>null</tt> the class
     *   loader built-in to the virtual machine is used, instead.  </p></li>
     *
     *   <li><p> Invoke the {@link #findClass(String)} method to find the
     *   class.  </p></li>
     *
     * </ol>
     *
     * <p> If the class was found using the above steps, and the
     * <tt>resolve</tt> flag is true, this method will then invoke the {@link
     * #resolveClass(Class)} method on the resulting <tt>Class</tt> object.
     *
     * <p> Subclasses of <tt>ClassLoader</tt> are encouraged to override {@link
     * #findClass(String)}, rather than this method.  </p>
     *
     * <p> Unless overridden, this method synchronizes on the result of
     * {@link #getClassLoadingLock <tt>getClassLoadingLock</tt>} method
     * during the entire class loading process.
     *
     * @param  name
     *         The <a href="#name">binary name</a> of the class
     *
     * @param  resolve
     *         If <tt>true</tt> then resolve the class
     *
     * @return  The resulting <tt>Class</tt> object
     *
     * @throws  ClassNotFoundException
     *          If the class could not be found
     */
    protected Class<?> loadClass(String name, boolean resolve)
        throws ClassNotFoundException
    {
        synchronized (getClassLoadingLock(name)) {
            // First, check if the class has already been loaded
            Class<?> c = findLoadedClass(name);
            if (c == null) {
                long t0 = System.nanoTime();
                try {
                    if (parent != null) {
                        c = parent.loadClass(name, false);
                    } else {
                        c = findBootstrapClassOrNull(name);
                    }
                } catch (ClassNotFoundException e) {
                    // ClassNotFoundException thrown if class not found
                    // from the non-null parent class loader
                }

                if (c == null) {
                    // If still not found, then invoke findClass in order
                    // to find the class.
                    long t1 = System.nanoTime();
                    c = findClass(name);

                    // this is the defining class loader; record the stats
                    sun.misc.PerfCounter.getParentDelegationTime().addTime(t1 - t0);
                    sun.misc.PerfCounter.getFindClassTime().addElapsedTimeFrom(t1);
                    sun.misc.PerfCounter.getFindClasses().increment();
                }
            }
            if (resolve) {
                resolveClass(c);
            }
            return c;
        }
    }
    
    /**
     * Returns the class with the given <a href="#name">binary name</a> if this
     * loader has been recorded by the Java virtual machine as an initiating
     * loader of a class with that <a href="#name">binary name</a>.  Otherwise
     * <tt>null</tt> is returned.
     *
     * @param  name
     *         The <a href="#name">binary name</a> of the class
     *
     * @return  The <tt>Class</tt> object, or <tt>null</tt> if the class has
     *          not been loaded
     *
     * @since  1.1
     */
    protected final Class<?> findLoadedClass(String name) {
        if (!checkName(name))
            return null;
        return findLoadedClass0(name);
    }

    private native final Class<?> findLoadedClass0(String name);
    
     // true if the name is null or has the potential to be a valid binary name
    private boolean checkName(String name) {
        if ((name == null) || (name.length() == 0))
            return true;
        if ((name.indexOf('/') != -1)
            || (!VM.allowArraySyntax() && (name.charAt(0) == '[')))
            return false;
        return true;
    }
```
逻辑：先检查是否已经被加载过（Native Method），若没有加载，则调用父加载器的loadClass()方法，若父加载器为空，则默认使用启动类加载器作为父加载器作为父类加载器。如果父类加载失败，抛出ClassNotFoundException异常后，再调用自己的findClass()方法进行加载。



附：

[JVM学习笔记（一）------基本结构
](http://blog.csdn.net/cutesource/article/details/5904501)

[JVM学习笔记（二）------Java代码编译和执行的整个过程](http://blog.csdn.net/cutesource/article/details/5904542)

[JVM学习笔记（三）------内存管理和垃圾回收](http://blog.csdn.net/cutesource/article/details/5906705)





























