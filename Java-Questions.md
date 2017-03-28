Java Questions
1. Why is Java called the “Platform Independent Programming Language”? 

Ans.

	Because java program can run any OS if that OS installed JVM or  Java Virtual Machine



2. What is the difference between JDK and JRE? 

Ans.

	JDK is JRE and debugging tools

	JRE is java virtual machine and java packages classes



3. What are the primitive data types supported by Java? What is “Autoboxing and Unboxing”? 

Ans.

	Autoboxing and Unboxing is automatic conversion to compile between the primitive type and the wrapper type 

	Autoboxing is convert primitive type to wrapper type. Ex. int to Integer.

	Unboxing is convert wrapper type to primitive type. Ex. Double to double.

	

4. What does the “static” keyword as seen in “public static void main(String[] args)” mean?

Ans.

	static is mean we can direct access without creating object.



5. Why can’t you access “non-static variables” in the “static” context? 

Ans.

	Because that variables is static and non-static variables want to create object to call it. 



6. What is a constructor? What does a “default constructor” look like?

Ans. 

	Constructor is method to set class in object form. 

        Default constructor is automatic generate constructor.



7. What is the difference between String s1 = new String(“CSC105”); and String s2 = “CSC105”;? 

Ans.

	s1 is constructor of string.

	s2 is string.

	s1 != s2



8. What is the difference between the “==” operator and the “equals” method? 

Ans.

	“==” is comparison between number and number.

	“equals” is comparison between string and string.



9. What is the difference between the “String”, “StringBuilder”, and “StringBuffer” classes? 

Ans.

	String is can not modified.

	StringBuilder and StringBuffer is can be modified the variable.

	StringBuilder is not safe but it’s performance is fast.

	StringBuffer is safe like String but it’s performance is very slow.


10. What is the difference between the “final” keyword and the “finally” keyword? 

Ans.

	final is use to apply on class, method and variable. Ex. final int x = 3;

	finally is use to important code. Ex. finally {System.out.println(“finally code”)};



11. What are Java’s “enum” classes? 

Ans.

	enum class is special data type that it help variable to set  predefined constant.

        Ex.

        public enum Direction{

             NORTH, SOUTH, EAST, WEST, NORTHEAST, NORTHWEST, SOUTHEAST, SOUTHWEST

        }



12. What are the basic “Interfaces” of the Java Collections Framework (JCF)?

Ans.

       java.util.Collection

           java.util.Set

           java.util.SortedSet

           java.util.NavigableSet

           java.util.Queue

           java.util.concurrent.BlockingQueue

           java.util.concurrent.TransferQueue

           java.util.Deque

           java.util.concurrent.BlockingDeque



       java.util.Map

           java.util.SortedMap

           java.util.NavigableMap

           java.util.concurrent.ConcurrentMap

           java.util.concurrent.ConcurrentNavigableMap




