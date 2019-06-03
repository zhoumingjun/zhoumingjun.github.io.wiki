# Overview

# References
https://docs.oracle.com/javase/8/docs/

# java

## common
* .class can run in macos/linux/windows, but .exe can not run in linux/macos
    java is cross-platform because there are different jres for different platform.
    on windows

    Linux: ELF  
    ```bash
    > file /usr/bin/kubectl        
    /usr/bin/kubectl: ELF 64-bit LSB executable
    ```
    MacOS: Mach-O   
    ```bash
    > file /usr/local/bin/kubectl
    /usr/local/bin/kubectl: Mach-O 64-bit executable x86_64
    ```

## compile (source code --> bytecode)

* how to compile .java files
    javac

* how to co mpile .java files if there are 3rd depnendencies    
    javac -cp

* how to view the bytecode
    javap


## loader (.class --> runtime Class)
* how to define class loader  
    Class loadClass(String name)  
    Class findClass(String name)    
    Class defineClass(byte[] code, String name)       

* loading linking initializating        
[see J2SE doc](https://docs.oracle.com/javase/specs/jvms/se7/html/jvms-5.html#jvms-5.4.4)

1. loading  
Loading is the process of finding the binary representation of a class or interface type with a particular name and creating a class or interface from that binary representation.
2. linking  
2.1 verification    
2.2 preparation             
    Preparation involves creating the static fields for a class or interface and initializing such fields to their default values (§2.3, §2.4). This does not require the execution of any Java Virtual Machine code; explicit initializers for static fields are executed as part of initialization (§5.5), not preparation.   
2.3 Resolution  
The Java Virtual Machine instructions anewarray, checkcast, getfield, getstatic, instanceof, invokedynamic, invokeinterface, invokespecial, invokestatic, invokevirtual, ldc, ldc_w, multianewarray, new, putfield, and putstatic make symbolic references to the run-time constant pool. Execution of any of these instructions requires resolution of its symbolic reference.

Resolution is the process of dynamically determining concrete values from symbolic references in the run-time constant pool.
* java class initialization sequenct    
    parent static field/code block (only once)  
    static field/code block (only once )    
    parent field/code block     
    parent constructor  
    field/code block
    constructor

## runtime
* jvm components
    heap    
    vm stack        
    native method stack     
    Method area     
        class information   
        bytecode of methods and constructors        
        runtime constant pool   
    pc  

    

* how to monitor jvm        
    jstat visualvm ...

* 

# maven

# spring

