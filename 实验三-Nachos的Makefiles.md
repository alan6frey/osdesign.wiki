_**一.首先介绍一下gcc**_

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

_**gcc的执行过程**_

使用gcc由C语言源代码文件生成可执行文件的过程不仅仅是编译的过程，而是要经历四个相互关联的步骤∶

预处理 - Preprocessing

编译 - Compilation

汇编 - Assembly

链接 - Linking

具体过程也就是如下图所示：

![gcc执行过程](https://github.com/alan6frey/osdesign/blob/master/images/gcc1.png)

上图过程不是很明白，待补全

_**gcc的基本用法和选项**_

gcc [options] [filenames]

1.-c，只编译，不连接成为可执行文件。编译器只是由输入的.c等源代码文件生成.o为后缀的目标文件，通常用于编译不包含主程序的子程序文件。

2.-o output_filename 确定输出文件的名称为output_filename。如果不给出这个选项，gcc就给出预设的可执行文件a.out。

3.-g，产生符号调试工具(GNU的gdb)所必要的符号信息，要想对源代码进行调试，我们就必须加入这个选项。

4.-O，对程序进行优化编译、连接。采用这个选项，整个源代码会在编译、连接过程中进行优化处理，产生的可执行文件的执行效率可以提高，但是编译、连接的速度就相应地要慢一些。

5.-O2，比-O更好的优化编译、连接，当然整个编译、连接过程会更慢。

6.-Idirname，(I是include的简写)将dirname所指出的目录加入到程序头文件目录列表中，是在预编译过程中使用的参数，这个命令有几点需要介绍

第一点，首先介绍，包含头文件的两种方式：

第一种用尖括号，形如：

#include <stdio.h>
	
这时预处理程序cpp只在系统预设包含文件目录(如/usr/include)中搜寻相应的文件

第二种用双引号，形如：

#include "myinc.h" 
	
这时预处理程序cpp先在_**当前目录**_中搜寻头文件， 如果在当前目录中没有找到需要的文件，就到指定的dirname目录中去寻找.

第二点要说明使用双引号来包含头文件时那个“先在当前目录中搜寻头文件”中的当前目录指的是什么？现在我将以一句命令来解释：

g++ -MM -g -Wall -Wshadow -I../threads -I../machine -DTHREADS -DHOSTS_ALPHA -DCHANGED main.cc

这句命令是什么意思呢？首先说明一下写这句命令时所处的环境：这句命令是在Ubuntu的终端中写的，写这条前，路径已经被切换到~/CSC/nachos-3.4-UALR05/nachos-3.4/code/threads，如下图所示，我们可以看到终端中已经被切换到了这个路径，切换到这个路径是因为我们想查看该目录中的程序main.cc依赖于哪些程序，上面这条命令就可以列main.c这个程序所依赖的程序。刚开始我以为当前目录指的是main.cc所在目录，但后来的实验告诉我，当前目录并不是这个意思，详见以下的解释：

执行上面这条命令后，首先进入程序main.cc,寻找其头文件，再通过main.cc的头文件，寻找main.cc的头文件是否还包含别的头文件，以此类推，如果某个头文件找不到，这样就无法继续后续的查找过程，就会报错(无法知道那个找不到的头文件是否包含其他头文件)；如果找到了所有main.cc依赖的头文件(也就是说最后找到的那些头文件不再包含其他头文件了)，该命令就完美的执行完毕，并返回所有main.cc依赖的程序。

现在关键的问题就是该命令是如何查找头文件的？为了搞清这一过程，我们将上面这条命令和下面这条命令进行对比，查看它们的执行结果分别是什么，如此一来，我们就可以真正了解查找头文件的过程是怎样的了(也就是可以搞清查找头文件的过程中，先在当前目录中搜寻头文件的当前目录指的是什么)：

g++ -MM -g -Wall -Wshadow -I../machine -DTHREADS -DHOSTS_ALPHA -DCHANGED main.cc

从下图中我们可以看到，第一条命令返回的结果是：

main.o: main.cc copyright.h utility.h ../machine/sysdep.h \

../threads/copyright.h system.h thread.h scheduler.h list.h \

../machine/interrupt.h ../threads/list.h ../machine/stats.h \

../machine/timer.h ../threads/utility.h

也就是main.cc依赖的所有的头文件的名称(包含路径)

而第二条命令执行后却报错了，由此我们可以推断当前目录指的是当前寻找到的头文件所在的目录，原因如下：报错信息说从utility.h的第78行和main.cc的第55行(main.cc通过utility.h间接引用)，都可以引用到头文件sysdep.h,然而从sysdep.h无法找到其第14行引用的头文件copyright.h，如果说当前目录指命令行切换到的路径，由于copyright.h这一文件是在~/CSC/nachos-3.4-UALR05/nachos-3.4/code/threads目录中，是不应该报错的，因此当前目录指的是当前寻找到的头文件所在的目录，由于当前寻找到的头文件是sysdep.h,而sysdep.h所在目录是~/CSC/nachos-3.4-UALR05/nachos-3.4/code/machine，所以当前目录是~/CSC/nachos-3.4-UALR05/nachos-3.4/code/machine，这样的话对于第二条命令来说：gcc先在当前目录~/CSC/nachos-3.4-UALR05/nachos-3.4/code/machine中寻找copyright.h，没找到，然后去看-I列出的路径../machine，这个路径和~/CSC/nachos-3.4-UALR05/nachos-3.4/code/machine等价，因此从-I列出的路径也是无法找到copyright.h的，因此报错；而第一条命令由于-I列出了../threads这一路径，可以找到copyright.h

p.s.    ../**这种写法..是指的哪些省略信息？答：指的是当前终端切换到的路径回退一层所在路径，以上文来说，当前终端切换到的路径是~/CSC/nachos-3.4-UALR05/nachos-3.4/code/threads,回退一层就是~/CSC/nachos-3.4-UALR05/nachos-3.4/code，因此..指的是~/CSC/nachos-3.4-UALR05/nachos-3.4/code/



![gcc2](https://github.com/alan6frey/osdesign/blob/master/images/gcc2.png)

7.-Ldirname，(L是link的简写)将dirname所指出的目录加入到程序函数库文件的目录列表中，是在连接过程中使用的参数。
在预设状态下，连接程序ld在系统的预设路径中(如/usr/lib)寻找所需要的库文件
这个选项告诉连接程序，_**首先**_到-L指定的目录中去寻找，然后到系统预设路径中寻找，如果函数库存放在多个目录下，就需要依次使用这个选项，给出相应的存放目录。有关Linux系统中库的更详细介绍见： https://blog.csdn.net/dong_zhao_/article/details/80603535

8.-lname，(l是link的简写)在连接时，装载名字为“libname.a”的函数库，该函数库位于系统预设的目录或者由-L选项确定的目录下。
例如，-lm表示连接名为“libm.a”的数学函数库。

_**gcc的使用举例**_

1.假定我们有一个程序名为test.c的C语言源代码文件，要生成一个可执行文件，最简单的办法就是∶ 

gcc test.c

这句命令没有给出-o这个选项，那么gcc便给出预设的可执行文件名称a，最后输出可执行文件a.out

2.如果整个源代码程序由两个文件testmain.c 和testsub.c组成，程序中使用了系统提供的数学库，同时希望给出的可执行文件为test，这时的编译命令可以是∶ 

gcc -lm -o test testmain.c testsub.c

其中-lm指明使用系统提供的数学库，-o test的意思是确定输出的可执行文件的名称是test

_**gcc和g++**_

gcc 是 GNU 的 C 和 C++ 编译器。实际上，gcc 能够编译三种语言：C、C++ 和 Object C（C 语言的一种面向对象扩展）。利用 gcc 命令可同时编译并连接 C 和 C++ 源程序。

gcc 命令只能编译 C++ 源文件，而不能自动和 C++ 程序使用的库连接。通常使用 g++ 命令来完成 C++ 程序的编译和连接，该程序会自动调用 gcc 实现编译。

_**二.makefile的介绍**_

一个工程中的源文件不计其数，按类型、功能、模块分别放在若干个目录中。在调试过程中，如果只简单使用上面介绍的gcc编译命令，程序的编译将是一件非常繁琐的任务。

makefile带来的好处就是“自动化编译”，一旦写好，只需要一个make命令，整个工程完全自动编译，极大地提高了软件开发的效率。

_**makefile文件里的主要内容，是关于：**_target目标文件是从哪些别的文件(dependencies依靠文件)中产生的，产生target目标文件的命令是什么，也就是说makefile的基本格式是
![makefile1](https://github.com/alan6frey/osdesign/blob/master/images/makefile1.png)

GNU Make的主要工作是读进一个文本文件 makefile，并解释makefile中的指令

make会检查磁盘上的文件，如果目标文件的时间戳（该文件生成或被改动的时间）比它的任何一个依靠文件旧的话， make就执行相应的命令，以便更新目标文件

_**makefile的一个简单例子：**_
![makefile2](https://github.com/alan6frey/osdesign/blob/master/images/makefile2.png)
正如上图中所述，需要特别注意两点：

_**myprog是这个makefile文件的最终目标**_

_**makefile的命令(command)前面必须是Tab**_

对上图中makefile的详细解释：

在默认的方式下，输入make命令
 
make会在当前目录下找名字叫“Makefile”或“makefile”的文件。
 
如果找到，它会找文件中的第一个目标文件，在上面的例子中，他会找到“myprog”这个文件，并把这个文件作为最终的目标文件。
 
如果myprog文件不存在，或是myprog所依赖的后面的[.o]文件的文件修改时间要比myprog这个文件新，那么，他就会执行后面所定义的命令来生成myprog这个文件。

但是，在检查myprog所依赖的[.o]文件的时间戳之前，make会往下查找把[.o]文件作为目标的规则。

找到关于foo.o的规则，该文件的依靠文件是foo.c,foo.h和bar.h。它从下面再找不到生成这些依靠文件的规则，它就开始检查磁盘上这些依靠文件的时间戳。如果这些文件中任何一个的时间戳比foo.o 的新，命令 ‘gcc -o foo.o foo.c’ 将会执行,从而更新文件foo.o。

接下来对文件bar.o做类似的检查，依靠文件在这里是文件bar.c和bar.h 

现在,make 回到‘myprog’的规则。如果刚才两个规则中的任何一个被执行，myprog 就需要重建（因为其中一个 .o 文件就会比 ‘myprog’新），因此连接命令将被执行。

_**更复杂的makefile的例子**_
 ![makefile3](https://github.com/alan6frey/osdesign/blob/master/images/makefile3.png)
详细的说明见上图

_**三.Nachos的Makefiles结构**_
 
查看一下code目录，我们可以发现Nachos的Makefiles结构如下图所示：
![makefile4](https://github.com/alan6frey/osdesign/blob/master/images/makefile4.png)

现在我们具体来看一看Makefiles结构中各个单独的Makefile文件，这些文件包括Makefile,Makefile.local,../Makefile.common,../Makefile.dep等，现在我们分别介绍一下这些Makefile文件：

_**Makefile：**_

首先我们看没有后缀的Makefile文件：Makefile，首先如下图所示打开这个文件查看一下这个文件的内容
![makefile5](https://github.com/alan6frey/osdesign/blob/master/images/makefile5.png)
![makefile6](https://github.com/alan6frey/osdesign/blob/master/images/makefile6.png)
我们可以看到Makefile包含了：Makefile.local和../Makefile.common,包含的方式是通过如下代码块：

`ifndef MAKEFILE_THREADS`

`define MAKEFILE_THREADS`

`……`

`include Makefile.local`

`include ../Makefile.common`

`endif # MAKEFILE_THREADS`

_**Makefile.local:**_

该文件定义了一系列宏：CCFILES, INCPATH, SFILES和DEFINES，以threads文件夹中的Makefile.local为例，我们看看该文件是怎么定义这些宏的
![makefile7](https://github.com/alan6frey/osdesign/blob/master/images/makefile7.png)
从该图中我们可以看到如果想添加更多的c++文件，应该添加到CCFILES中；如果我们想make c语言文件(.c),我们可以定义CFILES

_**../Makefile.common:**_

为了获取和系统有关(system-dependent)的定义,../Makefile.common包含了文件../Makefile.dep
![makefile8](https://github.com/alan6frey/osdesign/blob/master/images/makefile8.png)

这些系统相关的定义包括：

宏CPP, CC, LD和AS (C Preprocessor, C++ Compiler, C++ Linker and Assembler，即C预处理器，C++编译器，C++链接器和汇编器)

宏HOST, arch, CPPFLAGS, GCCDIR, LDFLAGS和ASFLAGS

为子目录定义的宏: arch_dir, obj_dir, bin_dir和depends_dir，这些定义都可以在../Makefile.dep中找到

vpath是makefile中的特殊变量，如果没有这个变量，make只会在当前路径寻找相关文件，定义后，当前路径找不到就到指定路径下找。

![makefile9](https://github.com/alan6frey/osdesign/blob/master/images/makefile9.png)

从上图可见定义了CFLAGS,这是编译时gcc的编译选项，编译选项中变量INCPATH,DEFINES的定义见文件Makefile.local;HOST的定义见文件Makefile.dep。这部分我们可以看到单看Makefile.common文件的话，是找不到INCPATH,DEFINES这两个定义的，那么Makefile.common这个文件是如何让这两个定义起作用的呢。在这里我想这是因为我们最后用到的都是Makefile，而Makefile首先包含了Makefile.local，然后包含了Makefile.common,而由参考链接中所说，包含头文件就相当于把这个头文件的内容全部键入到Makefile中，所以说上面的包含过程就相当于先定义了INCPATH,DEFINES,再引用它们，所以没有问题(从这里也可以看出头文件包含的顺序是很重要的)。因为我们在命令行(终端)中不会单独引用Makefile.common文件，所以从Makefile.common中找不到(这里的找包括直接找和间接找)那两个定义也是没关系的。

接下来Makefile.common定义了宏：s_ofiles,c_ofiles,cc_ofiles和ofiles,这些宏是为了目标文件(object files)定义的，产生目标文件是g++编译的目标(targets)之一.

![makefile10](https://github.com/alan6frey/osdesign/blob/master/images/makefile10.png)

s_ofiles = $(SFILES:%.s=$(obj_dir)/%.o)

c_ofiles = $(CFILES:%.c=$(obj_dir)/%.o)

cc_ofiles = $(CCFILES:%.cc=$(obj_dir)/%.o)

ofiles = $(cc_ofiles) $(c_ofiles) $(s_ofiles)

前三句命令将SFILES（CFILES, CCFILES）中的所有字符串结尾的.s(.c,.cc)替换为.o，并在其前面加上路径,第四句命令将上述三个宏放在一起，为后面生成最终目标做准备。

接下来的命令生成最终目标nachos,首先定义宏program为最终目标nachos，注意这里我们需要指定nachos所在的文件夹B，这样系统从当前命令行所在路径A向下找，nachos最终所在文件夹是A/B,以这句命令为例，首先我们看文件夹B是什么，这里文件夹B是用一个变量bin_dir指代的，该变量定义在Makefile.dep中，我们发现Makefile.dep中根据操作系统的不同，赋予变量arch的值也不同，从而bin_dir的值也不同(arch_dir=arch/$(arch),bin_dir=$(arch_dir)/bin),这里由于我们用的Ubuntu 32位系统，如下面第二个图所示，if语句定位在此处，arch=unknown-i386-linux,因此bin_dir=arch/unknown-i386-linux/bin,以命令行当前路径~/CSC/nachos-3.4-UALR05/nachos-3.4/code/thread为例，则最终nachos在文件夹~/CSC/nachos-3.4-UALR05/nachos-3.4/code/thread/arch/unknown-i386-linux/bin中
![makefile12](https://github.com/alan6frey/osdesign/blob/master/images/makefile12.png)
![makefile11](https://github.com/alan6frey/osdesign/blob/master/images/makefile11.png)

这之后的规则是：
	
        program = $(bin_dir)/nachos
	$(program): $(ofiles)
	$(bin_dir)/% :
		@echo ">>> Linking" $@ "<<<"
		$(LD) $^ $(LDFLAGS) -o $@
		ln -sf $@ $(notdir $@)

首先规则$(program): $(ofiles)定义了nachos依赖的文件，下面那四行是第二个规则，第二个规则目标中的%将匹配其它规则的目标，最后匹配的结果可使该规则和其它规则合并(第二条规则因没有依赖文件所以一定要和别的规则合并)。事实上第二个规则和第一个规则会合并(有关这两个规则为什么会合并可看GNU make手册第55页)

ln -sf $@ $(notdir $@)命令解释：

根据GNU make手册有：

$@ 

表示规则的目标文件名。如果目标是一个文档文件（Linux中，一般称.a文件为
文档文件，也称为静态库文件），那么它代表这个文档的文件名。在多目标模式
规则中，它代表的是哪个触发规则被执行的目标文件名。

$^ 

规则的所有依赖文件列表，使用空格分隔。如果目标是静态库文件，它所代表的
只能是所有库成员（.o文件）名。一个文件可重复的出现在目标的依赖中，变量
“$^”只记录它的一次引用情况。就是说变量“$^”会去掉重复的依赖文件。

因此$@代表最终的目标$(bin_dir)/nachos，也就是：arch/unknown-i386-linux/bin/nachos

对ln命令的简介：

它的功能是为某一个文件在另外一个位置建立一个不同的链接，这个命令最常用的参数是-s，具体用法是：ln –s 源文件 目标文件

ln命令会保持每一处链接文件的同步性，也就是说，不论你改动了哪一处，其它的文件都会发生相同的变化；

ln的链接分软链接和硬链接两种，软链接就是ln–s ** **，它只会在你选定的位置上生成一个文件的镜像，不会占用磁盘空间，硬链接ln** **，没有参数-s， 它会在你选定的位置上生成一个和源文件大小相同的文件，无论是软链接还是硬链接，文件都保持同步变化。

详见https://blog.csdn.net/netwalk/article/details/38039155

因此我们上面的命令就是为arch/unknown-i386-linux/bin/nachos生成一个软链接nachos，该链接被保存在当前命令行所在位置下，我们到文件管理器中查看，发现在这个位置确实生成了一个链接nachos，查看其属性，其类型为：到可执行文件的链接

生成.o文件(目标文件)的规则：

首先是:

    $(obj_dir)/%.o: %.cc
		@echo ">>> Compiling" $< "<<<"
		$(CC) $(CFLAGS) -c -o $@ $<

其中$<代表第一个依赖文件

上面规制只列出了与.o文件直接相关的.cc文件，却没有列出.cc文件的依赖文件，为了生成.cc(还可能有.c，.s)的依赖文件，我们在Makefile.common中编写如下规则，它可以自动生成.cc(以及可能的.c,.s)文件的所有直接和间接的依赖头文件：

    s_dfiles = $(SFILES:%.s=$(depends_dir)/%.d)
    c_dfiles = $(CFILES:%.c=$(depends_dir)/%.d)
    cc_dfiles = $(CCFILES:%.cc=$(depends_dir)/%.d)
    dfiles = $(cc_dfiles) $(c_dfiles) $(s_dfiles)

    $(depends_dir)/%.d: %.cc
	@echo ">>> Building dependency file for " $< "<<<"
	@$(SHELL) -ec '$(CC) -MM $(CFLAGS) $< \
	| sed '\''s@$*.o[ ]*:@$(depends_dir)/$(notdir $@) $(obj_dir)/&@g'\'' > $@‘

$(CC) -MM $(CFLAGS) $<用来生成依赖文件，利用sed将依赖文件.d存储到指定的$(depends_dir)文件夹下，并指明这些.d文件与$(obj_dir)文件夹中.o文件的生成有关


参考链接：https://www.cnblogs.com/xiel/p/3613919.html

https://blog.csdn.net/betty13006159467/article/details/78394974

https://www.cnblogs.com/xiel/p/3613919.html

https://blog.csdn.net/dong_zhao_/article/details/80603535

有关头文件包含顺序的介绍：https://yq.aliyun.com/articles/246476/

https://blog.csdn.net/u012234115/article/details/37929715

https://zh-google-styleguide.readthedocs.io/en/latest/google-cpp-styleguide/headers/#include