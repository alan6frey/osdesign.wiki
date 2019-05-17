_**1.首先介绍一下gcc**_

gcc（GNU Compiler Collection）是GNU推出的功能强大、性能优越的多平台编译器，是GNU的代表作品之一。

gcc编译器能将C、C++语言源程序、汇编程序和目标程序编译、链接成可执行文件。

与一般的编译器相比， gcc编译产生的代码的执行效率平均要高20%~30%

_**gcc通过后缀来区别输入文件的类别：**_
.c为后缀的文件，C语言源代码文件；

.a为后缀的文件，是由目标文件构成的函数库文件；

.C，.cc或.cpp 为后缀的文件，是C++源代码文件；

.i 为后缀的文件: 是已经预处理过的C源代码文件

.ii为后缀的文件: 是已经预处理过的C++源代码文件

.h为后缀的文件，是程序所包含的头文件；

.o为后缀的文件，是编译后的目标文件；

.s为后缀的文件: 是汇编语言源代码文件

.S为后缀的文件: 是经过预编译的汇编语言源代码文件。

_**gcc的执行过程 **_

使用gcc由C语言源代码文件生成可执行文件的过程不仅仅是编译的过程，而是要经历四个相互关联的步骤∶

预处理 - Preprocessing

编译 - Compilation

汇编 - Assembly

链接 - Linking

具体过程也就是如下图所示：

![gcc执行过程](https://github.com/alan6frey/osdesign/blob/master/images/gcc1.png)

参考链接：https://www.cnblogs.com/xiel/p/3613919.html

https://blog.csdn.net/betty13006159467/article/details/78394974