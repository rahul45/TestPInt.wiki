#                                                       **DESIGN PATTERN**

## 1. **Singleton**
**Definition:** <br>
The singleton pattern is a design pattern that restricts the instantiation of a class to one object.  

        // Classical Java implementation of singleton
       // design pattern
        class Singleton
        {
        private static Singleton obj;
 
       // private constructor to force use of
       // getInstance() to create Singleton object
        private Singleton() {}
 
        public static Singleton getInstance()
          {
          if (obj==null)
              obj = new Singleton();
          return obj;
          }
        }

Here we have declared getInstance() static so that we can call it without instantiating the class. The first time getInstance() is called it creates a new singleton object and after that it just returns the same object. Note that Singleton obj is not created until we need it and call getInstance() method. This is called lazy instantiation.
The main problem with above method is that it is not thread safe. Consider the following execution sequence.

 ![image](https://github.com/rahul45/TestPInt/blob/dev/images/singleton-1.png)

This execution sequence creates two objects for singleton. Therefore this classic implementation is not thread safe.

**Method 2: make getInstance() synchronized **

           // Thread Synchronized Java implementation of
           // singleton design pattern
           class Singleton
               {
	         private static Singleton obj;

	          private Singleton() {}

	          // Only one thread can execute this at a time
	         public static synchronized Singleton getInstance()
	           {
	        	if (obj==null)
			       obj = new Singleton();
		        return obj;
	            }
                  }

Here using synchronized makes sure that only one thread at a time can execute getInstance(). 
The main disadvantage of this is method is that using synchronized every time while creating the singleton object is expensive and may decrease the performance of your program. However if performance of getInstance() is not critical for your application this method provides a clean and simple solution.
 
**Method 3: Eager Instantiation **

          // Static initializer based Java implementation of
          // singleton design pattern
          class Singleton
           {
	     private static Singleton obj = new Singleton();

	      private Singleton() {}

	      public static Singleton getInstance()
	        {
		return obj;
	       }
              }

Here we have created instance of singleton in static initializer. JVM executes static initializer when the class is loaded and hence this is guaranteed to be thread safe. Use this method only when your singleton class is light and is used throughout the execution of your program.

**Method 4 (Best): Use “Double Checked Locking” **

           // Double Checked Locking based Java implementation of
           // singleton design pattern
           class Singleton
            {
	       private static volatile Singleton obj = null;

	       private Singleton() {}

	       public static Singleton getInstance()
	         {
		      if (obj == null)
		         {
			// To make thread safe
			     synchronized (Singleton.class)
			       {
				   // check again as multiple threads
				    // can reach above step
				   if (obj==null)
					  obj = new Singleton();
			         }
		            }
		          return obj;
	              }
                 }


We have declared the obj volatile which ensures that multiple threads offer the obj variable correctly when it is being initialized to Singleton instance. This method drastically reduces the overhead of calling the synchronized method every time.
