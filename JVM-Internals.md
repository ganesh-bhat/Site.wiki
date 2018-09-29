
![](https://github.com/ganesh-bhat/Site/blob/master/java_class_file_format.jpg)

* Flags - public/private/final/ interface or class
* Constant pool - all sorts of literals of program, clas sname, method name,class name
* This Class - index into constant pool, find name for entry
* Super Class - class or interface ( extends or implements )
* Attributes- Random meta information about class - no functional purpose, you can extend the class, by adding extended attributes



JIT optimizations
1. Null check elimination
2. Branch prediction
3. Loop unrolling
4. Inlining methods
5. Thread Fields and Thread Local Storage (TLS) - The thread object is stored on the actual CPU register, making its fields a very efficient storage space.
