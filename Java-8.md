Significant reason for introducing JAVA 8 was to introduce Conciseness in the code.

#### Main Feature:
* Lambda Expression
* Stream API
* Default methods in the interface
* static methods
* functional interface
* Optional 
* Method references
* Date API
* Nashron JavaScript engine

Q1. **Advantage of using java code**

* Compact mode (Less boiler plate code)
* More readable and re usable code
* More testable code
* Parallel operations 

Q2. **Lambda Function**
 Lambda expression is an anonymous function(without name ,return type and access modifier and having access modifier having one lambda(->) symbol)
Java lambda expression is consisted of three components.
1) Argument-list: It can be empty or non-empty as well.
2) Arrow-token: It is used to link arguments-list and body of expression.

3) Body: It contains expressions and statements for lambda expression.
> Normal Programming

     public void add(int a,int b){
                sout(""+(a+b));
        } 

> Lambda programming

       (a,b) -> sout(a+b);
***
#### Java Method References

Java provides a new feature called method reference in Java 8. Method reference is used to refer method of functional interface. It is compact and easy form of lambda expression. Each time when you are using lambda expression to just referring a method, you can replace your lambda expression with method reference. In this tutorial, we are explaining method reference concept in detail.

##### Types of Method References

There are following types of method references in java:

1. Reference to a static method.

>ContainingClass::staticMethodName  

2. Reference to an instance method.
>containingObject::instanceMethodName  

3. Reference to a constructor.
>ClassName::new  

     interface Messageable{  
         Message getMessage(String msg);  
     }  
     class Message{  
          Message(String msg){  
            System.out.print(msg);  
            }  
        }  
     public class ConstructorReference {  
       public static void main(String[] args) {  
             Messageable hello = Message::new;  
             hello.getMessage("Hello");  
           }  
        }  

![image](types-of-method-references.jpg)


