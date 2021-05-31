
#### Comparable vs Comparator 
Java provides two interfaces to sort objects using data members of the class: 
 
1. Comparable
2. Comparator

#### Differences

* Comparable is meant for objects with natural ordering which means the object itself must know how it is to be ordered. For example Roll Numbers of students. Whereas, Comparator interface sorting is done through a separate class.
* Logically, Comparable interface compares “this” reference with the object specified and Comparator in Java compares two different class objects provided.
* If any class implements Comparable interface in Java then collection of that object either List or Array can be sorted automatically by using Collections.sort() or Arrays.sort() method and objects will be sorted based on there natural order defined by CompareTo method.
* A basic differentiating feature is that using comparable we can use only one comparison. Whereas, we can write more than one custom comparators as you want for a given type, all using different interpretations of what sorting means. Like in the comparable example we could just sort by only one attribute, i.e., year but in the comparator, we were able to use different attributes like rating, name, and year as well.

**To summarize, if sorting of objects needs to be based on natural order then use Comparable whereas if you sorting needs to be done on attributes of different objects, then use Comparator in Java.**

### Difference Between User Threads Vs Daemon Threads

There are two types of threads in java. One is User Thread and another one is Daemon Thread. User threads are high priority threads which always run in foreground. Where as Daemon threads are low priority threads which always run in background. User threads are designed to do some specific task where as daemon threads are used to perform some supporting tasks. In this post, we will discuss some of the differences between user thread vs daemon thread and see how they differ from each other.

1) User threads are created by the application (user) to perform some specific task. Where as daemon threads are mostly created by the JVM to perform some background tasks like garbage collection.

2) JVM will wait for user threads to finish their tasks. JVM will not exit until all user threads finish their tasks. On the other side, JVM will not wait for daemon threads to finish their tasks. It will exit as soon as all user threads finish their tasks.

3) User threads are high priority threads, They are designed mainly to execute some important task in an application. Where as daemon threads are less priority threads. They are designed to serve the user threads.

4) User threads are foreground threads. They always run in foreground and perform some specific task assigned to them. Where as daemon threads are background threads. They always run in background and act in a supporting role to user threads.

5) JVM will not force the user threads to terminate. It will wait for user threads to terminate themselves. On the other hand, JVM will force the daemon threads to terminate if all the user threads have finished their task.

6) User threads are chosen to do the core work of an application. The application is very much dependent on the user threads for it’s smooth execution. Where as daemon threads are chosen to do some supporting tasks. The application is less dependent on the daemon threads for it’s smooth running.




![image](https://github.com/rahul45/TestPInt/blob/dev/images/UserVsDaemon.png)

| User Threads                                                                                                	| Daemon Threads                                                                                                         	|
|-------------------------------------------------------------------------------------------------------------	|------------------------------------------------------------------------------------------------------------------------	|
| JVM waits for user threads to finish their work. It will not exit until all user threads finish their work. 	| JVM will not wait for daemon threads to finish their work. It will exit as soon as all user threads finish their work. 	|
| User threads are foreground threads.                                                                        	| Daemon threads are background threads.                                                                                 	|
| User threads are high priority threads.                                                                     	| Daemon threads are low priority threads.                                                                               	|
| User threads are created by the application.                                                                	| Daemon threads, in most of time, are created by the JVM.                                                               	|
| User threads are mainly designed to do some specific task.                                                  	| Daemon threads are designed to support the user threads.                                                               	|
| JVM will not force the user threads to terminate. It will wait for user threads to terminate themselves.    	| JVM will force the daemon threads to terminate if all user threads have finished their work.                           	|