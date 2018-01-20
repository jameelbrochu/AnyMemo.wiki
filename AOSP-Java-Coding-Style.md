# AOSP Java Coding Style Tips for AnyMemo Application

AnyMemo is an android application written in Java. Here is a list of Java coding conventions we should keep in mind while contributing to this app:

NOTE: The following website was used to get the guidelines: https://source.android.com/setup/code-style 

***
1. Don't ignore exceptions. Handle errors even if you think your code will not produce them. 
2. Use Javadoc standard comments. Do not write Javadoc comments for trivial get and set methods. 
3. Write short methods. Keep it below 40 lines. 
4. Define fields either at the top of the file or before the methods that use them. 
5. Declare local variables at the point they are first used. Every local variable should have be initialized. 
6. Loop variables should be declared in the for statement itself. 
7. Use the following order for import statements: 
   
    a. Android imports
   
    b. Imports from third parties (com, junit, net, org)
   
    c. java and javax
8. Use standard Java Annotations (@Override, @Deprecated, etc.)
9. Use TODO Comments for temporary code (Ex: a small fix, or code that can be removed later)
10. For test method naming conventions, use an underscore to separate what is being tested from the specific case being tested. (Ex: testMethod_specificCase1)


