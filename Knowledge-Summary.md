#知识总结
##Stringbuffer和Stringbuilder线程安全与不安全的原理
* Stringbuffer线程安全是因为方法用synchronized修饰
* 而Stringbuilder没有，所以线程不安全
* 显而易见Stringbuilder要快的多

##fail-fast机制
* 线程不安全的集合类拥有一个成员变量modCount
* 当集合的结构被多线程同时修改时，例如add,remove，modCount不等于期望值时，会抛出`ConcurrentModificationException`异常

##Copy-On-Write

* Copy-On-Write容器CopyOnWriteArryList、CopyOnWriteArraySet，核心思想是copy-on-write,，这种思想实现了读写分离，向其中加入元素时先将原有的ArrayList复制一个，将值放入，再将旧的ArrayList指向新的，由于不在原有的ArryList上操作，可以进行并发的读，而对于写见如下源码

```
/**
 * Appends the specified element to the end of this list.
 *
 * @param e element to be appended to this list
 * @return <tt>true</tt> (as specified by {@link Collection#add})
 */
public boolean add(E e) {
	final ReentrantLock lock = this.lock;
	lock.lock();
	try {
	    Object[] elements = getArray();
	    int len = elements.length;
	    Object[] newElements = Arrays.copyOf(elements, len + 1);
	    newElements[len] = e;
	    setArray(newElements);
	    return true;
	} finally {
	    lock.unlock();
	}
}
```

* 从如上源码中可见在进行add操作时会加锁，从而保证了线程安全
* CopyOnWrite容器有很多优点，但是同时也存在两个问题，即内存占用问题和数据一致性问题。所以在开发的时候需要注意一下。

1. 内存占用问题。因为CopyOnWrite的写时复制机制，所以在进行写操作的时候，内存里会同时驻扎两个对象的内存，旧的对象和新写入的对象（注意:在复制的时候只是复制容器里的引用，只是在写的时候会创建新对象添加到新容器里，而旧容器的对象还在使用，所以有两份对象内存）。如果这些对象占用的内存比较大，比如说200M左右，那么再写入100M数据进去，内存就会占用300M，那么这个时候很有可能造成频繁的Yong GC和Full GC。之前我们系统中使用了一个服务由于每晚使用CopyOnWrite机制更新大对象，造成了每晚15秒的Full GC，应用响应时间也随之变长。

 针对内存占用问题，可以通过压缩容器中的元素的方法来减少大对象的内存消耗，比如，如果元素全是10进制的数字，可以考虑把它压缩成36进制或64进制。或者不使用CopyOnWrite容器，而使用其他的并发容器，如ConcurrentHashMap。

2. 数据一致性问题。CopyOnWrite容器只能保证数据的最终一致性，不能保证数据的实时一致性。所以如果你希望写入的的数据，马上能读到，请不要使用CopyOnWrite容器。


##CAS机制

compare And Swap，memcached中的原子性操作的实现原理

* 首先检查指向的内存地址中的值是否为期望的oldVal的值，若是，则将该内存地址以新的newVal赋值，否则放弃更新操作
* CAS有3个操作数，内存值V，旧的预期值A，要修改的新值B。当且仅当预期值A和内存值V相同时，将内存值V修改为B，否则什么都不做。
* ABA问题，加版本号解决
* 详情见[Java CAS原理](http://blog.csdn.net/hsuxu/article/details/9467651)

##ConcurrentHashMap

###线程安全原理

* 核心思想是引入了一个分段锁的概念，将整个Map拆分为N个分段，以Key.hashCode()来决定将key放入那个分段中，当put时，根据key决定对哪个分段进行操作，对每个分段加锁保证线程安全

###源码分析

[ConcurrentHashMap源码分析](http://www.cnblogs.com/ITtangtang/p/3948786.html)

##泛型

* ? extends Object可以用于方法返回，因为执行get操作时编译器可以将所有子类向上转型为Object，即返回时编译器可以将返回的类型转换为Object，但该种上届表示不能用于方法入参，因为对于add(? extends Object)有可能会出现的情况是add(String)，由于超类Object不能直接向下转型为String即编译的时候编译器并不知道参数是什么类型，所以会报错
* ? super Object可以用于方法入参，但不能用于方法返回，原理同上
* 泛型方法public \<T\> T get(T param)

##final以及编译时常量

* 以如下代码为例来说明

```
String a = "hello2";
final String b = "hello";
String d = "hello";
String c = b + 2;
String e = d + 2;
String f="hello"+2;
System.out.println((a == c));
System.out.println((a == e));
System.out.println((a == f));
```

* 代码结果为

```
true
false
true
```
* 这是因为当final变量是基本数据类型以及String类型时，如果在编译期间能知道它的确切值，则编译器会把它当做编译期常量使用。也就是说在用到该final变量的地方，相当于直接访问的这个常量，不需要在运行时确定。由于变量b被final修饰，因此会被当做编译器常量，所以在使用到b的地方会直接将变量b替换为它的值。
* 也就是说对于以上代码来说，在编译时就已经知道了变量a,b,c,f的值，常量池中有"hello","2","hello2"三个常量，变量a,c,f的值都是编译时就确定的常量所以a==c为true，a==f为true，而对于e来说，由于d是普通变量，对于d的访问需要在运行时通过链接来进行，那么e在编译时并不能确定值不属于编译期常量，e的生成类似于return new Stringbuilder("hello").append(String.valueOf(2)).toString();


##final和static

以如下代码为例说明

```
public class Test {
    public static void main(String[] args)  {
        MyClass myClass1 = new MyClass();
        MyClass myClass2 = new MyClass();
        System.out.println(myClass1.i);
        System.out.println(myClass1.j);
        System.out.println(myClass2.i);
        System.out.println(myClass2.j);
 
    }
}
 
class MyClass {
    public final double i = Math.random();
    public static double j = Math.random();
}
```

* 这段代码打印出的值i总是不同的，而j总是相同的，这是因为对于static来说只在MyClass这个类被类加载器加载的时候初始化一次，之后不会再改变

##TreeMap

<a href="http://liujiacai.net/blog/2015/09/04/java-treemap/?hmsr=toutiao.io&utm_medium=toutiao.io&utm_source=toutiao.io">Java TreeMap 源码解析</a>

<a href="https://my.oschina.net/mrku/blog/737279"> TreeMap实现原理</a>

[Java TreeMap 源码解析](http://liujiacai.net/blog/2015/09/04/java-treemap/?hmsr=toutiao.io&utm_medium=toutiao.io&utm_source=toutiao.io "TreeMap源码")


##乐观锁&悲观锁

###悲观锁

* 悲观锁顾名思义，即认为并发环境下每一个操作(即便是读操作)都有可能对数据进行修改并且影响到其他并发线程，在操作前先尝试对其加锁，若加锁失败则证明该数据正在被其他线程操作，若成功加锁则可以对数据进行操作，最终解锁。悲观锁主要用于数据争用激烈的环境，以及发生并发冲突时使用锁保护数据的成本低于回滚事务成本的环境中。

* Mysql innodb默认行级锁，但行级锁都是基于索引的，如果一条SQL语句用不到索引是不会使用行级锁的，会使用表级锁把整张表锁住

* 优点与不足：悲观并发控制实际上是“先取锁再访问”的保守策略，为数据处理的安全提供了保证。但是在效率方面，处理加锁的机制会让数据库产生额外的开销，还有增加产生死锁的机会；另外，在只读型事务处理中由于不会产生冲突，也没必要使用锁，这样做只能增加系统负载；还有会降低了并行性，一个事务如果锁定了某行数据，其他事务就必须等待该事务处理完才可以处理那行数。

###乐观锁

* 乐观锁顾名思义，认为并发环境下每一操作都不会对数据进行修改或者即便修改数据也不会影响到其他并发线程，各个线程在不产生锁的情况下能正确地处理各自影响的那部分数据。在数据更新之前，会先检查读取了数据之后是否有其他线程对数据进行了修改，如果有修改，则更新回滚，若没有修改则更新成功
* 对于如何检测是否有其他线程修改了数据，其中一种方法是为数据增加一个版本标识，当读取数据时，将版本标识一同读取，数据更新时同时对版本进行标识进行更新，提交更新时，判断版本信息是否与读取时一致，若一致修改成功，否则修改失败，进行重试或抛异常等程序员自定义的操作。版本标识有两种：一种是时间戳，一种是版本号
* 优点与不足：乐观锁相信线程之间对数据的竞争概率是比较小的，因此不对其操作进行加锁，只在修改数据提交的时候才去判定数据是否被其他线程竞争使用了，这样因为减少了锁的消耗，提高了系统性能与吞吐量，但这样对于并发环境下多个线程同时读取数据，同时进入版本判断时可能会出现问题，这时候的解决方法个人认为还是将提交修改时校验版本和提交修改作为一套原子性操作加锁。

##java锁机制
[Java锁的机制](http://blog.csdn.net/yangzhijun_cau/article/details/6432216)

[Java锁的一些术语概念](http://www.cnblogs.com/qq78292959/p/4252800.html)
###对象锁
* 对象级别的锁主要作用于类的非静态成员变量以及非静态方法，对象锁是属于一个对象的
* 对于`synchronized(this)`这种静态代码块来说，加的即是对象锁
* 同步方法和同步代码块存在的意义各有不同，同步方法只要没获取到对象锁，整个方法的进入都会被阻塞，而代码块存在的意义即是在某种需要的情景下并发线程可以自由进入方法，方法中仅有一段代码块需要对并发进行资源控制，无疑提高了性能，但并不是说同步方法就没有存在的必要了，需要根据不同情况判断使用同步方法还是同步代码块

###类锁
* 类锁其实并不存在，只是一个便于理解而抽象出来的一个概念
* 类锁实际上就是对象锁实现的，当虚拟机加载一个class文件的时候，就会创建一个java.lang.Class类的实例，类锁即是锁住了这个java.lang.Class对象
* 类锁主要作用于类的静态成员变量和静态方法，由第二条性质可知每个类的类锁肯定是唯一的
* **类锁和对象锁是两种锁，并不是说获取了类锁之后该类的对象锁就获取不到了，即是即便某类的类锁被某个对象持有了，但是并不影响其他该类对象的对象锁获取**

###自旋锁
* 共享数据锁的状态只会持续很短的时间，为了这么一小段时间而去挂起和恢复线程的消耗有些浪费资源，所以这里做了一个处理，让后面请求锁的线程稍微等待一会，等待中并不放弃处理器的执行权利，看看持有锁的线程是否有快速释放的，这个等待过程，就需要让线程进行一个忙循环，也就是自旋操作

###偏向锁
* 在JDK1.之后引入的一项锁优化，目的是消除数据在无竞争情况下的同步原语。进一步提升程序的运行性能。 偏向锁就是偏心的偏，意思是这个锁会偏向第一个获得他的线程，如果接下来的执行过程中，该锁没有被其他线程获取，则持有偏向锁的线程将永远不需要再进行同步。偏向锁可以提高带有同步但无竞争的程序性能，也就是说他并不一定总是对程序运行有利，如果程序中大多数的锁都是被多个不同的线程访问，那偏向模式就是多余的，在具体问题具体分析的前提下，可以考虑是否使用偏向锁。

###锁的四种状态
1. 无锁状态
2. 偏向锁状态
3. 轻量级锁状态
4. 重量级锁状态

* 锁会随着竞争情况逐渐升级。锁可以升级但不能降级，意味着偏向锁升级成轻量级锁后不能降级成偏向锁。这种锁升级却不能降级的策略，目的是为了提高获得锁和释放锁的效率




##ReentrantLock

* [ReentrantLock和Synchronized的区别](http://blog.csdn.net/fw0124/article/details/6672522)
* ReentrantLock类实现了 Lock ，它拥有与 synchronized 相同的并发性和内存语义，但是添加了类似锁投票、定时锁等候和可中断锁等候的一些特性。此外，它还提供了在激烈争用情况下更佳的性能。（换句话说，当许多线程都想访问共享资源时，JVM 可以花更少的时候来调度线程，把更多时间用在执行线程上)。
* ReentrantLock有一个与锁相关的获取计数器,如果拥有锁的某个线程再次得到锁，那么获取计数器就加1，然后锁需要被释放两次才能获得真正释放。这模仿了 synchronized 的语义；如果线程进入由线程已经拥有的监控器保护的 synchronized 块，就允许线程继续进行，当线程退出第二个（或者后续） synchronized 块的时候，不释放锁，只有线程退出它进入的监控器保护的第一个 synchronized 块时，才释放锁。
* 除此之外，与目前的 synchronized 实现相比，争用下的 ReentrantLock 实现更具可伸缩性。（在未来的 JVM 版本中，synchronized 的争用性能很有可能会获得提高。）这意味着当许多线程都在争用同一个锁时，使用 ReentrantLock 的总体开支通常要比 synchronized 少得多。

###ReentrantLock的高级特性
1. 等待可中断，当持有锁的线程长期不释放的时候，正在等待的线程可以选择放弃等待，改为处理其他事情；
2. 可以实现公平锁，公平锁指多个线程在等待同一个锁时，必须按照申请锁的顺序依次获得锁，synchronized是非公平锁，ReentrantLock默认也是非公平的，只不过可以通过构造函数来制定实现公平锁；
3. 锁绑定多个条件，ReentrantLock对象可以同时绑定多个Condition对象，在synchronized中，锁对象的wait/notify/notifyall方法可以实现一个隐含的条件，如果要多一个条件关联的时候，就需要额外的增加一个锁；

###ReentrantLock的具体用法
[ReentratLock的各种用法示例](http://blog.csdn.net/woaieillen/article/details/8046876)

[lock,tryLock,lockInterruptibly的区别](http://www.zhihu.com/question/36771163)


##注解
[自定义注解](http://www.cnblogs.com/peida/archive/2013/04/24/3036689.html)

###元注解
####@Target
* @Target说明了Annotation所修饰的对象范围：Annotation可被用于 packages、types（类、接口、枚举、Annotation类型）、类型成员（方法、构造方法、成员变量、枚举值）、方法参数和本地变量（如循环变量、catch参数）。在Annotation类型的声明中使用了target可更加明晰其修饰的目标。
* **作用：用于描述注解的使用范围（即：被描述的注解可以用在什么地方）**
* **取值(ElementType)有：**
	1. CONSTRUCTOR:用于描述构造器
	2. FIELD:用于描述域
	3. LOCAL_VARIABLE:用于描述局部变量
	4. METHOD:用于描述方法
	5. PACKAGE:用于描述包
	6. PARAMETER:用于描述参数
	7. TYPE:用于描述类、接口(包括注解类型) 或enum声明

####@Retention
* @Retention定义了该Annotation被保留的时间长短：某些Annotation仅出现在源代码中，而被编译器丢弃；而另一些却被编译在class文件中；编译在class文件中的Annotation可能会被虚拟机忽略，而另一些在class被装载时将被读取（请注意并不影响class的执行，因为Annotation与class在使用上是被分离的）。使用这个meta-Annotation可以对 Annotation的“生命周期”限制。
* **作用：表示需要在什么级别保存该注释信息，用于描述注解的生命周期（即：被描述的注解在什么范围内有效）**
* **取值（RetentionPoicy）有**：
	1. SOURCE:在源文件中有效（即源文件保留）
	2. CLASS:在class文件中有效（即class保留）
	3. RUNTIME:在运行时有效（即运行时保留）

* Retention meta-annotation类型有唯一的value作为成员，它的取值来自java.lang.annotation.RetentionPolicy的枚举类型值。
* 当值为RUNTIME时，注解处理器可以通过反射获取到该注解的属性值，从而进行业务处理

####@Documented
* @Documented用于描述其它类型的annotation应该被作为被标注的程序成员的公共API，因此可以被例如javadoc此类的工具文档化。Documented是一个标记注解，没有成员。

####@Inherited

* @Inherited 元注解是一个标记注解，@Inherited阐述了某个被标注的类型是被继承的。如果一个使用了@Inherited修饰的annotation类型被用于一个class，则这个annotation将被用于该class的子类。

* 注意：@Inherited annotation类型是被标注过的class的子类所继承。类并不从它所实现的接口继承annotation，方法并不从它所重载的方法继承annotation。

* 当@Inherited annotation类型标注的annotation的Retention是RetentionPolicy.RUNTIME，则反射API增强了这种继承性。如果我们使用java.lang.reflect去查询一个@Inherited annotation类型的annotation时，反射代码检查将展开工作：检查class和其父类，直到发现指定的annotation类型被发现，或者到达类继承结构的顶层。
    


##ThreadLocal

[ThreadLocal详解](http://blog.csdn.net/lufeng20/article/details/24314381/)

[ThreadLocal深度剖析](http://www.cnblogs.com/dolphin0520/p/3920407.html)

* ThreadLocal的核心思想是为每一个线程提供一个独立的变量副本，从而隔离了多个线程对数据的访问冲突。
* 其set和get方法主要是对ThreadLocalMap的操作,ThreadLocalMap是ThreadLocal中的一个静态内部类
* 线程隔离的秘密，就在于ThreadLocalMap这个类。ThreadLocalMap是ThreadLocal类的一个静态内部类，它实现了键值对的设置和获取（对比Map对象来理解），每个线程中都有一个独立的ThreadLocalMap副本，它所存储的值，只能被当前线程读取和修改。ThreadLocal类通过操作每一个线程特有的ThreadLocalMap副本，从而实现了变量访问在不同线程中的隔离。因为每个线程的变量都是自己特有的，完全不会有并发错误。还有一点就是，ThreadLocalMap存储的键值对中的键是this对象指向的ThreadLocal对象，而值就是你所设置的对象了。


##happens-before
[happens-before详解](http://ifeve.com/easy-happens-before/)

[happens-before完整的8条规则](https://my.oschina.net/mustang/blog/359093)

happens-before并不是像字面上的意思描述实际操作的先后顺序，而是用来描述可见性的一种规则,如果happens-before(a,b)，那么a及之前的写操作在另一个线程t1进行了b操作时都对t1可见
### An unlock on a monitor happens-before every subsequent lock on that monitor.（对一个monitor的解锁操作happens-before后续对同一个monitor的加锁操作）

* ep:如果线程1解锁了monitor a，接着线程2锁定了a，那么，线程1解锁a之前的写操作都对线程2可见（线程1和线程2可以是同一个线程）

### A write to a volatile field happens-before every subsequent read of that volatile.(对某个volatile字段的写操作happens-before后续对同一个volatile字段的读操作)

* ep:如果线程1写入了volatile变量v（这里和后续的“变量”都指的是对象的字段、类字段和数组元素），接着线程2读取了v，那么，线程1写入v及之前的写操作都对线程2可见（线程1和线程2可以是同一个线程）

### All actions in a thread happen-before any other thread successfully returns from a join() on that thread.（Thread中所有动作都happens-before其他线程从Thread.join中的成功返回）
* ep:线程t1写入的所有变量（所有action都与那个join有happens-before关系，当然也包括线程t1终止前的最后一个action了，最后一个action及之前的所有写入操作，所以是所有变量），在任意其它线程t2调用t1.join()成功返回后，都对t2可见。

###Each action in a thread happens-before every subsequent action in that thread.(一个线程中的每个操作，happens- before 于该线程中的任意后续操作)

* ep:线程中上一个动作及之前的所有写操作在该线程执行下一个动作时对该线程可见（也就是说，同一个线程中前面的所有写操作对后面的操作可见）

###A call to start() on a thread happens before any actions in the started thread. (Thread.start()的调用会happens-before于启动线程里面的动作)

###happens-before具有传递性
* 如果happens-before(a,b),happens-before(b,c)，则有happens-before(a,c)

###Actions in a thread prior to placing an object into any concurrent collection happens-before actions subsequent to the access or removal of that element from the collection in another thread.(将一个元素放入并发集合之前的动作happens-before之后另一个线程对并发集合存取或删除动作)

* 许多隐藏的happens-before关系都利用了这个性质，而这些隐藏的happens-before关系又保证了可见性

###捎带同步（piggybacking on synchronization）
* 没有特意为普通变量的读写设置同步，而是利用了其他同步动作时“捎带”的效果


##Callable、Future和FutureTask

[Callable、Future、FutureTask详解](http://www.cnblogs.com/dolphin0520/p/3949310.html)

对于继承Thread类和继承Runnable接口的线程来说，有一个巨大的缺陷是无法获得执行结果，从JAVA 1.5开始，Callable和Future的出现解决了这个缺陷，他们可以在任务执行完毕后获得任务的执行结果

###Callable

* Callable位于java.util.concurrent包下，是一个泛型接口，接口声明了一个方法，call()，返回为泛型接口声明时传入的泛型

```
public interface Callable<V> {
    /**
     * Computes a result, or throws an exception if unable to do so.
     *
     * @return computed result
     * @throws Exception if unable to compute a result
     */
    V call() throws Exception;
}
```
* 如何使用Callable接口，一般情况下是配合ExecutorService来使用的，在ExecutorService接口中声明了若干个submit方法的重载版本，一般情况下使用第一种和第三种submit方法

```
<T> Future<T> submit(Callable<T> task);
<T> Future<T> submit(Runnable task, T result);
Future<?> submit(Runnable task);
```

###Future
* Future位于java.util.concurrent包下，就是对具体的Runnable或者Callable任务的执行结果进行取消、查询是否完成、获取结果。必要时可以通过get方法获取执行结果，该方法会阻塞直到任务返回结果

```
public interface Future<V> {
    boolean cancel(boolean mayInterruptIfRunning);
    boolean isCancelled();
    boolean isDone();
    V get() throws InterruptedException, ExecutionException;
    V get(long timeout, TimeUnit unit)
        throws InterruptedException, ExecutionException, TimeoutException;
}
```

* cancel方法用来取消任务，如果取消任务成功则返回true，如果取消任务失败则返回false。参数mayInterruptIfRunning表示是否允许取消正在执行却没有执行完毕的任务，如果设置true，则表示可以取消正在执行过程中的任务。如果任务已经完成，则无论mayInterruptIfRunning为true还是false，此方法肯定返回false，即如果取消已经完成的任务会返回false；如果任务正在执行，若mayInterruptIfRunning设置为true，则返回true，若mayInterruptIfRunning设置为false，则返回false；如果任务还没有执行，则无论mayInterruptIfRunning为true还是false，肯定返回true;
* isCancelled方法表示任务是否被取消成功，如果在任务正常完成前被取消成功，则返回true;
* isDone方法表示任务是否已经完成，若任务完成，则返回true;
* get()方法用来获取执行结果，这个方法会产生阻塞，会一直等到任务执行完毕才返回；
* get(long timeout, TimeUnit unit)用来获取执行结果，如果在设定的超时时间内，还没获取到结果，就直接返回null。

###FutureTask
[FutureTask深度解析](http://blog.csdn.net/liulipuo/article/details/39029643)

* 因为Future只是一个接口，所以是无法直接用来创建对象使用的，因此就有了FutureTask
* RunnableFuture接口继承了Runnable接口和Future接口

```
public interface RunnableFuture<V> extends Runnable, Future<V> {
    void run();
}
```

* FutureTask类实现了RunnableFuture接口

```
public class FutureTask<V> implements RunnableFuture<V>
```

* FutureTask是Future接口的一个唯一实现类，提供了两个构造器

```
public FutureTask(Callable<V> callable) {
}
public FutureTask(Runnable runnable, V result) {
}
```

* FutureTask有两个很重要的属性,分别是state和runner，FutureTask之所以可以支持cancel操作就是因为这两个属性

```
 * Possible state transitions:
     * NEW -> COMPLETING -> NORMAL
     * NEW -> COMPLETING -> EXCEPTIONAL
     * NEW -> CANCELLED
     * NEW -> INTERRUPTING -> INTERRUPTED
     */
    private volatile int state;
    private static final int NEW          = 0;（新建）
    private static final int COMPLETING   = 1;（执行中）
    private static final int NORMAL       = 2;（正常）
    private static final int EXCEPTIONAL  = 3;（异常）
    private static final int CANCELLED    = 4;（取消）
    private static final int INTERRUPTING = 5;（中断中）
    private static final int INTERRUPTED  = 6;（被中断）
```

* state的状态变化有四种路径

  1. NEW -> COMPLETING -> NORMAL(正常完成的流程)
  2. NEW->COMPLETING->EXCEPTIONAL(出现异常的流程)
  3. NEW->CANCELED(被取消)
  4. NEW->INTERRUNPING->INTERRRUNPTED(被中断)

  
##Session和Cookie
[Session](http://www.cnblogs.com/xdp-gacl/p/3855702.html)

[Seesion和Cookie机制详解](http://blog.csdn.net/fangaoxin/article/details/6952954/)

* Session是服务器端使用的一种记录客户端状态的机制
* Cookie是客户端(浏览器)记录用户信息的机制
* 虽然Session保存在服务器，对客户端是透明的，它的正常运行仍然需要客户端浏览器的支持。这是因为Session需要使用Cookie作为识别标志。HTTP协议是无状态的，Session不能依据HTTP连接来判断是否为同一客户，因此服务器向客户端浏览器发送一个名为JSESSIONID的Cookie，它的值为该Session的id（也就是HttpSession.getId()的返回值）。Session依据该Cookie来识别是否为同一用户。该Cookie为服务器自动生成的，它的maxAge属性一般为–1，表示仅当前浏览器内有效，并且各浏览器窗口间不共享，关闭浏览器就会失效。
因此同一机器的两个浏览器窗口访问服务器时，会生成两个不同的Session。但是由浏览器窗口内的链接、脚本等打开的新窗口（也就是说不是双击桌面浏览器图标等打开的窗口）除外。这类子窗口会共享父窗口的Cookie，因此会共享一个Session。

* 新开的浏览器窗口会生成新的Session，但子窗口除外。子窗口会共用父窗口的Session
* URL地址重写是对客户端不支持Cookie的解决方案
* URL地址重写的原理是将该用户Session的id信息重写到URL地址中

##会话保持
[负载均衡，会话保持，session同步](http://www.cnblogs.com/qq78292959/archive/2012/12/27/2835950.html)

[根据一次故障排查了解负载均衡、会话保持](http://virtualadc.blog.51cto.com/3027116/1152845)

* 作用：保证同一用户相关连的访问请求会被分配到同一台服务器上 

##AOP

[Spring AOP深入剖析](http://www.tuicool.com/articles/QNny6r)

Spring的AOP为动态AOP，基于**JDK动态代理技术**和**CGLIB动态字节码增强技术**

###JDK动态代理

[JVM注解@CallSensitive](http://blog.csdn.net/hel_wor/article/details/50199797)

* 主要使用到 InvocationHandler 接口和 Proxy.newProxyInstance() 方法
* JDK动态代理要求被代理类实现一个接口，只有接口中的方法才能够被代理
* 其方法是将被代理对象注入到一个中间对象，而中间对象实现InvocationHandler接口，在实现该接口时，可以在被代理对象调用它的方法时，在调用的前后插入一些代码
* Proxy.newProxyInstance()能够利用中间对象来生产代理对象
* 插入的代码就是切面代码。所以使用JDK动态代理可以实现AOP

####代码示例：
* 被代理对象实现的接口，只有接口中的方法才能够被代理：

```
public interface UserService {
    public void addUser(User user);
    public User getUser(int id);
}
```

* 被代理对象

```
public class UserServiceImpl implements UserService {
  public void addUser(User user) {
    System.out.println("add user into database.");
  }
  public User getUser(int id) {
    User user = new User();
    user.setId(id);
    System.out.println("getUser from database.");
    return user;
  }
}
```

* 代理中间类

```
import java.lang.reflect.InvocationHandler;
import java.lang.reflect.Method;
public class ProxyUtil implements InvocationHandler {
  private Object target;	// 被代理的对象
  public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
    System.out.println("do sth before....");
    Object result =  method.invoke(target, args);
    System.out.println("do sth after....");
    return result;
  }
  ProxyUtil(Object target){
    this.target = target;
  }
  public Object getTarget() {
    return target;
  }
  public void setTarget(Object target) {
    this.target = target;
  }
}
```

* 测试

```
import java.lang.reflect.Proxy;
import net.aazj.pojo.User;
public class ProxyTest {
  public static void main(String[] args){
    Object proxyedObject = new UserServiceImpl();	// 被代理的对象
    ProxyUtil proxyUtils = new ProxyUtil(proxyedObject);
    // 生成代理对象，对被代理对象的这些接口进行代理：UserServiceImpl.class.getInterfaces()
    UserService proxyObject = (UserService) Proxy.newProxyInstance(Thread.currentThread().getContextClassLoader(), 
          UserServiceImpl.class.getInterfaces(), proxyUtils);
    proxyObject.getUser(1);
    proxyObject.addUser(new User());
  }
}
```

###CGLIB
* 字节码生成技术实现AOP，其实就是继承被代理对象，然后Override需要被代理的方法
* 因为需要Override被代理对象的方法，所以自然CGLIB技术实现AOP时，就必须要求需要被代理的方法不能是final方法

```
import java.lang.reflect.Method;
import net.sf.cglib.proxy.Enhancer;
import net.sf.cglib.proxy.MethodInterceptor;
import net.sf.cglib.proxy.MethodProxy;
public class CGProxy implements MethodInterceptor{
  private Object target;	// 被代理对象
  public CGProxy(Object target){
    this.target = target;
  }
  public Object intercept(Object arg0, Method arg1, Object[] arg2, MethodProxy proxy) throws Throwable {
    System.out.println("do sth before....");
    Object result = proxy.invokeSuper(arg0, arg2);
    System.out.println("do sth after....");
    return result;
  }
  public Object getProxyObject() {
    Enhancer enhancer = new Enhancer();
    enhancer.setSuperclass(this.target.getClass());	// 设置父类
    // 设置回调
    enhancer.setCallback(this);	// 在调用父类方法时，回调 this.intercept()
    // 创建代理对象
    return enhancer.create();
  }
}
```

* 测试

```
public class CGProxyTest {
  public static void main(String[] args){
    Object proxyedObject = new UserServiceImpl();	// 被代理的对象
    CGProxy cgProxy = new CGProxy(proxyedObject);
    UserService proxyObject = (UserService) cgProxy.getProxyObject();
    proxyObject.getUser(1);
    proxyObject.addUser(new User());
  }
}
```

* 它的原理是生成一个父类 enhancer.setSuperclass(this.target.getClass()) 的子类 enhancer.create()
* 然后对父类的方法进行拦截enhancer.setCallback(this)
* 最后对父类的方法进行覆盖，所以父类方法不能是final的

###从Spring AOP源码理解AOP

####默认AOP代理工厂源码

```
@SuppressWarnings("serial")
public class DefaultAopProxyFactory implements AopProxyFactory, Serializable {
  @Override
  public AopProxy createAopProxy(AdvisedSupport config) throws AopConfigException {
    if (config.isOptimize() || config.isProxyTargetClass() || hasNoUserSuppliedProxyInterfaces(config)) {
      Class<?> targetClass = config.getTargetClass();
      if (targetClass == null) {
        throw new AopConfigException("TargetSource cannot determine target class: " +
            "Either an interface or a target is required for proxy creation.");
      }
      if (targetClass.isInterface()) {
        return new JdkDynamicAopProxy(config);
      }
      return new ObjenesisCglibAopProxy(config);
    }
    else {
      return new JdkDynamicAopProxy(config);
    }
  }
```

####如何决定使用JDK动态代理还是CGLIB来实现AOP

```
if (targetClass.isInterface()) {
    return new JdkDynamicAopProxy(config);
}
return new ObjenesisCglibAopProxy(config);
```

* 如果被代理对象实现了接口，那么使用JDK动态代理技术来实现AOP，否则使用CGLIB来实现AOP,默认则是使用JDK动态代理来实现AOP

####JdkDynamicAopProxy的实现
```
final class JdkDynamicAopProxy implements AopProxy, InvocationHandler, Serializable {	
@Override
public Object getProxy(ClassLoader classLoader) {
  if (logger.isDebugEnabled()) {
    logger.debug("Creating JDK dynamic proxy: target source is " + this.advised.getTargetSource());
  }
  Class<?>[] proxiedInterfaces = AopProxyUtils.completeProxiedInterfaces(this.advised);
  findDefinedEqualsAndHashCodeMethods(proxiedInterfaces);
  return Proxy.newProxyInstance(classLoader, proxiedInterfaces, this);
}
```

###SpringAOP的配置

####使用\<aop:config\>标签在xml中进行配置

* 下面是一个典型的事务型AOP的配置

```
<tx:advice id="transactionAdvice" transaction-manager="transactionManager"?>
  <tx:attributes >
    <tx:method name="add*" propagation="REQUIRED" />
    <tx:method name="append*" propagation="REQUIRED" />
    <tx:method name="insert*" propagation="REQUIRED" />
    <tx:method name="save*" propagation="REQUIRED" />
    <tx:method name="update*" propagation="REQUIRED" />
    <tx:method name="get*" propagation="SUPPORTS" />
    <tx:method name="find*" propagation="SUPPORTS" />
    <tx:method name="load*" propagation="SUPPORTS" />
    <tx:method name="search*" propagation="SUPPORTS" />
    <tx:method name="*" propagation="SUPPORTS" />
  </tx:attributes>
</tx:advice>
<aop:config>
  <aop:pointcut id="transactionPointcut" expression="execution(* net.aazj.service..*Impl.*(..))" />
  <aop:advisor pointcut-ref="transactionPointcut" advice-ref="transactionAdvice" />
</aop:config>
```

* 普通的AOP配置

```
<bean id="aspectBean" class="net.aazj.aop.DataSourceInterceptor"/>
<aop:config>
  <aop:aspect id="dataSourceAspect" ref="aspectBean">
    <aop:pointcut id="dataSourcePoint" expression="execution(public * net.aazj.service..*.getUser(..))" />
    <aop:pointcut expression="" id=""/>
    <aop:before method="before" pointcut-ref="dataSourcePoint"/>
    <aop:after method=""/>
    <aop:around method=""/>
  </aop:aspect>
</aop:config>
```

* \<aop:aspect\> 配置一个切面;
* \<aop:pointcut\>配置一个切点，基于切点表达式;
* \<aop:before\>,\<aop:after\>,\<aop:around\>定义不同类型的advise;
* aspectBean是切面的处理bean：

```
public class DataSourceInterceptor {
    public void before(JoinPoint jp) {
        DataSourceTypeManager.set(DataSources.SLAVE);
    }
}
```

####基于注解和@Aspect风格的AOP配置

* 事务型AOP：
* 首先启用基于注解的事务配置

```
<!-- 使用annotation定义事务 -->
<tx:annotation-driven transaction-manager="transactionManager" />
```

* 扫描Service包

```
<context:component-scan base-package="net.aazj.service,net.aazj.aop" />
```

* 在service上进行注解：

```
@Service("userService")
@Transactional
public class UserServiceImpl implements UserService{
  @Autowired
  private UserMapper userMapper;
  @Transactional (readOnly=true)
  public User getUser(int userId) {
    System.out.println("in UserServiceImpl getUser");
    System.out.println(DataSourceTypeManager.get());
    return userMapper.getUser(userId);
  }
  public void addUser(String username){
    userMapper.addUser(username);
//		int i = 1/0;	// 测试事物的回滚
  }
  public void deleteUser(int id){
    userMapper.deleteByPrimaryKey(id);
//		int i = 1/0;	// 测试事物的回滚
  }
  @Transactional (rollbackFor = BaseBusinessException.class)
  public void addAndDeleteUser(String username, int id) throws BaseBusinessException{
    userMapper.addUser(username);
    this.m1();
    userMapper.deleteByPrimaryKey(id);
  }
  private void m1() throws BaseBusinessException {
    throw new BaseBusinessException("xxx");
  }
  public int insertUser(User user) {
    return this.userMapper.insert(user);
  }
}
```

* 这种事务配置方式，不需要手动书写pointcut表达式，而是在需要事务的类或方法上上进行注解。但是如果我们自己来写切面的代码时，还是要写pointcut表达式
* 首先扫描@Aspect注解定义的切面：

```
<context:component-scan base-package="net.aazj.aop" />
```

* 切面代码

```
@Aspect	// for aop
@Component // for auto scan
@Order(0)  
public class DataSourceInterceptor {
  @Pointcut("execution(public * net.aazj.service..*.get*(..))")
  public void dataSourceSlave(){};
  @Before("dataSourceSlave()")
  public void before(JoinPoint jp) {
    DataSourceTypeManager.set(DataSources.SLAVE);
  }
}
```


* @Aspect注解用来定义一个切面
* @Component是配合\<context:component-scan/>进行扫描
* 其中@Order注解是spring 4.2引入的新特性,用来调整配置类的加载顺序，@Order定义了该切面切入的顺序，因为在同一个切点，可能同时存在多个切面，那么在这多个切面之间就存在一个执行顺序的问题。该例子是一个切换数据源的切面，那么他应该在事务处理切面之前执行，所以使用 @Order(0)来确保先切换数据源，然后加入事务处理。@Order的参数越小，优先级越高，默认的优先级最低；

```
/**
 * Annotation that defines ordering. The value is optional, and represents order value
 * as defined in the {@link Ordered} interface. Lower values have higher priority.
 * The default value is {@code Ordered.LOWEST_PRECEDENCE}, indicating
 * lowest priority (losing to any other specified order value).
 */
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.TYPE, ElementType.METHOD, ElementType.FIELD})
public @interface Order {
    /**
     * The order value. Default is {@link Ordered#LOWEST_PRECEDENCE}.
     * @see Ordered#getOrder()
     */
    int value() default Ordered.LOWEST_PRECEDENCE;
}
```

###切点表达式

####pointcut语法形式(execution)：

```
execution(modifiers-pattern? ret-type-pattern declaring-type-pattern? name-pattern(param-pattern)throws-pattern?)
```

* 带有?号的部分是可选的，所以可以简化成：ret-type-pattern name-pattern(param_pattern)返回类型，方法名称，参数三部分来匹配
* *表示任意返回类型，任意方法名，任意一个参数类型； 
* ..连续两个点表示0个或多个包路径，还有0个或多个参数
* 例子1：

```
execution(* net.aazj.service..*.get*(..))
```

* 表示net.aazj.service包或者子包下的以get开头的方法，参数可以是0个或者多个（参数不限）;
* 例子2：

```
execution(* net.aazj.service.AccountService.*(..))
```

* 表示AccountService接口下的任何方法，参数不限；
* 类名和包路径是一起来处理的，并没有进行区分，因为类名也是包路径的一部分
* 参数param-pattern： ()表示没有参数，(..)参数不限，(*,String) 第一个参数不限类型，第二参数为String

####within()语法：

* 只能指定(限定)包路径(类名也可以看做是包路径)，表示某个包下或者子包下的所有方法

```
within(net.aazj.service.*)
within(net.aazj.service..*)
within(net.aazj.service.UserServiceImpl.*)
```

####this()与target()

* this是指代理对象，target是指被代理对象(目标对象)。所以 this()和target()分别限定代理对象的类型和被代理对象的类型：

```
this(net.aazj.service.UserService) //实现了UserService的代理对象中的所有方法
target (net.aazj.service.UserService) //实现了UserService的被代理对象中的所有方法
```

####args()

* 限定方法的参数的类型

```
args(net.aazj.pojo.User)  //参数为User类型的方法
```



##一致性Hash

主要解决分布式系统中的数据迁移问题

[一致性Hash算法](http://blog.csdn.net/cywosp/article/details/23397179/)

[代码实现](http://www.blogjava.net/hello-yun/archive/2012/10/10/389289.html)

[Ketama一致性Hash算法实现](http://langyu.iteye.com/blog/684087)

[一致性hash算法在分布式系统中的应用](http://blog.codinglabs.org/articles/consistent-hashing.html)

###判断Hash算法好坏的四个定义

* 平衡性(Balance)：平衡性是指哈希的结果能够尽可能分布到所有的缓存中去，这样可以使得所有的缓冲空间都得到利用。很多哈希算法都能够满足这一条件；
* 单调性(Monotonicity)：单调性是指如果已经有一些内容通过哈希分派到了相应的缓存中，又有新的缓存加入到系统中。哈希的结果应能够保证原有已分配的内容可以被映射到原有的或者新的缓存中去，而不会被映射到旧的缓存集合中的其他缓存
* 分散性(Spread)：在分布式环境中，终端有可能看不到所有的缓存，而是只能看到其中的一部分。当终端希望通过哈希过程将内容映射到缓存上时，由于不同终端所见的缓存范围有可能不同，从而导致哈希的结果不一致，最终的结果是相同的内容被不同的终端映射到不同的缓存中。这种情况显然是应该避免的，因为它导致相同内容被存储到不同缓存去，降低了系统存储的效率。分散性的定义就是上述情况发生的严重程度。好的哈希算法应能够尽量避免不一致的情况发生，也就是尽量降低分散性
* 负载(Load)：负载问题实际上是从另一个角度看待分散性问题。既然不同的终端可能将相同的内容映射到不同的缓存中，那么对于一个特定的缓存而言，也可能被不同的用户映射为不同 的内容。与分散性一样，这种情况也是应当避免的，因此好的哈希算法应能够尽量降低缓冲的负荷


##BitMap

[经典算法BitMap](http://www.jianshu.com/p/6082a2f7df8e)

##设计模式
###单例模式

####Double Checked Locking

[单例Double Checked Locking](http://www.race604.com/java-double-checked-singleton/?hmsr=toutiao.io&utm_medium=toutiao.io&utm_source=toutiao.io)

[Double-checked-locking#Usage\_in\_Java](https://en.wikipedia.org/wiki/Double-checked_locking#Usage\_in_Java)

###桥接模式

[桥接模式](http://www.cnblogs.com/houleixx/archive/2008/02/23/1078877.html)

###装饰模式
[装饰模式](http://www.cnblogs.com/java-my-life/archive/2012/04/20/2455726.html)

##IO和NIO

[NIO与IO的区别](https://my.oschina.net/u/2001537/blog/353035)

##Redis
[RBD与AOF持久化对比](http://www.cnblogs.com/rollenholt/p/3874443.html)

##memcached

[memcached底层工作原理](http://blog.163.com/czg_e/blog/static/4610456120114755125970/)

##分布式开放消息系统(RocketMQ)的原理与实践

[RocketMQ](http://www.jianshu.com/p/453c6e7ff81c)

##MySQL

[MySQL索引背后的数据结构及算法原理](http://www.kancloud.cn/kancloud/theory-of-mysql-index/41857)

[SQL优化大全](http://blog.csdn.net/hguisu/article/details/5731629)

[MYSQL MVCC实现及其机制](http://www.cnblogs.com/perfectdesign/archive/2009/12/05/1617508.html)

##线程

###如何确定线程数

[如何确定线程数](http://blog.csdn.net/liu765023051/article/details/42103753)

###多线程下载文件
[多线程下载文件](http://blog.sina.com.cn/s/blog_604da7ed0102w4qm.html)

##系统架构

[系统架构设计理论与原则](http://www.cnblogs.com/jeffwongishandsome/p/talk-about-arch-design-and-load-balance-and-hign-availability-in-system-architecture.html)

##JVM

[JVM总结](http://blog.csdn.net/willfcareer/article/details/5910557)

##序列化

###序列化(Serializable详解)

*  序列化会忽略静态变量，即序列化不保存静态变量的状态。静态成员属于类级别的，所以不能序列化。即 序列化的是对象的状态不是类的状态。这里的不能序列化的意思，是序列化信息中不包含这个静态成员域
*  当一个对象的实例变量引用其他对象，序列化该对象时也把引用对象进行序列化
*  static,transient后的变量不能被序列化

[JAVA序列化Serializable详解](http://www.2cto.com/kf/201405/305380.html)

###Enum序列化
[Enum序列化的特点](http://mysun.iteye.com/blog/1581119)

##SpringMVC

###SpringMVC流程以及原理

[SpringMVC控制框架的流程及原理](http://www.cnblogs.com/tomlxq/p/5525676.html)

##JAVA阻塞队列

[java并发编程：阻塞队列](http://www.cnblogs.com/dolphin0520/p/3932906.html)