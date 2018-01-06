这个模块包含了与pickle模块的详细信息有关的各种常量，一些关于实现的冗长注释，以及一些用于分析pickle数据的有用功能。该模块的内容对于正在处理pickle的Python核心开发人员非常有用;pickle模块的普通用户可能不会用到相关的pickletools模块。

## 使用命令行

当从命令行调用时，python -m pickletools将分解一个或多个pickle文件的内容。请注意，如果希望看到存储在pickle中的Python对象，而不是pickle格式的细节，您可能需要使用- m pickle。但是，当您想要检查的pickle文件来自一个不可信的源时，- m pickletools是一个更安全的选择，因为它不执行pickle字节码。

例子，这文件x.pickle 里有一个元组 (1,2)：

    $ python -m pickle x.pickle
    (1, 2)
    
    $ python -m pickletools x.pickle
        0: \x80 PROTO      3
        2: K    BININT1    1
        4: K    BININT1    2
        6: \x86 TUPLE2
        7: q    BINPUT     0
        9: .    STOP
    highest protocol among opcodes = 2

## 命令行选项

#### -a, --annotate

    用一个简短的操作码描述注释每一行。

#### -o, --output=<file>

    应该写入输出的文件的名称。

#### -l, --indentlevel=<num>

    用来缩进一个新的标记级别的空格的数目。

#### -m, --memo

    当多个对象被拆解时，在拆卸之间保存备忘录。

#### -p, --preamble=<preamble>

    当指定一个以上的pickle文件时，在每个分解之前打印给定的preamble。

## 编程接口

#### pickletools.dis(pickle,out=None,memo=None,indentlevel=4,annotate=0)

    将pickle的符号分解输出到类似于文件的对象，默认为sys.stdout。pickle可以是一个字符串或类似文件的对象。memo可以是Python字典，它将被用作pickle的备忘录;它可以用来在同一个pickle器创建的多个pickle中执行反程序集。在流中由标记操作码表示的连续的级别被indentlevel空间缩进。如果给定一个非零值来注释，那么输出中的每个操作代码都有一个简短的描述。注释的值被用作注释应该开始的列的提示。

#### pickletools.genops(pickle)

    在pickle中为所有的操作码提供迭代器，返回一个序列(opcode,arg,pos)三元组。opcode是一个OpcodeInfo类的实例;arg是对opcode的参数的解码值，作为Python对象;pos是opcode所在的位置。pickle可以是一个字符串或类似文件的对象。

#### pickletools.optimize(picklestring)

    在删除未使用的PUT操作码后返回一个新的等效pickle字符串。优化后的 pickle 更短，传播时间更短，需要更少的存储空间和更有效的unpickle。