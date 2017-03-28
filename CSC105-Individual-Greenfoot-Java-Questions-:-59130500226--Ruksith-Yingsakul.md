**1. Why is Java called the “Platform Independent Programming Language”?**

It's called like that because it can run on any platforms that have JVM.


**2. What is the difference between JDK and JRE?**

JRE is where the Java application run, but JDK contained JRE and can use to compile, execute, and develop Java application.


**3. What are the primitive data types supported by Java? What is “Autoboxing and Unboxing”?**

The primitive data types in Java are byte, short, int, long, float, double, boolean,and char.
Autoboxing is to convert the different primitive data type such as int and double to make it equivalent.
Unboxing is like the re-do of Autoboxing.


**4. What does the “static” keyword as seen in “public static void main(String[] args)” mean?**
 
It makes main method static without creating any object.


**5. Why can’t you access “non-static variables” in the “static” context?**
 
Non-static variables are instance variables that available when we create an instance for the class, but static context is created when the class is loaded not during instance creation.




**6. What is a constructor? What does a “default constructor” look like?**

A constructor is a method to set values to object or it can be set default. It's usually has the same name as class name.

Default Constructor :

public Something(){

}

**7. What is the difference between String s1 = new String(“CSC105”); and String s2 = “CSC105”;?**
They are not the same because they came from different instances.


**8. What is the difference between the “==” operator and the “equals” method?**

The "==" operator is used to compare the value between 2 objects, but equals is a method that used to compare String.


**9. What is the difference between the “String”, “StringBuilder”, and “StringBuffer” classes?**

String can't change its value, but StringBuilder and StringBuffer can. 
The difference between StringBuilder and StringBuffer is synchronization. StringBuffer is synchronized, but StringBuilder is not. 

**10. What is the difference between the “final” keyword and the “finally” keyword?**

We use final with the variables,class but we use finally for the entire code.

**11. What are Java’s “enum” classes?**

It has variable(s) to collect the same type of data.

**12. What are the basic “Interfaces” of the Java Collections Framework (JCF)?**

The basic interfaces of JCF are Collection, List, Set, and Map

