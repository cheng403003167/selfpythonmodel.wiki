这个模块提供了一种使用操作系统相关功能的移动方式。如果您只想读取或写入一个文件，请查看open()，如果您想要操作路径，请参见操作os.path模块，如果您想要读取命令行上所有文件中的所有行，请参阅fileinput模块。要创建临时文件和目录，请查看tempfile模块，对于高级文件和目录处理，可以查看shutil模块。

关于这些功能的可用性说明:

1.Python的所有内置操作系统的设计都是这样的，只要有相同的功能，它就会使用相同的接口;例如，函数os.stat(path)以相同的格式返回关于路径的统计信息(恰好是由POSIX接口产生的)。

2.特定操作系统特有的扩展也可以通过操作系统模块获得，但是使用它们当然是对可移植性的威胁。

3.接受路径或文件名的所有函数都接受字节和字符串对象，如果返回路径或文件名，则会产生相同类型的对象。

4.“Availability:Unix”说明这一功能在Unix系统中很常见。它并没有在特定的操作系统上声明它的存在。

5.如果没有单独注明，所有声称“Availability:Unix”的函数都在mac os x上支持，这是在Unix内核上构建的。

注意 该模块中的所有函数都在无效或不可访问的文件名和路径的情况下抛出OSError，或者其他具有正确类型的参数，但是操作系统不接受。

#### exception os.error

    内置 OSError 的别名

#### os.name

    操作系统提供的名字。有下面几个名字：'posix','nt','java'。

    sys.platform 的粒度更细。os.uname()提供了系统相关的版本信息。platform 模块提供了系统的详细信息。

## 文件名，命令参数，环境变量

在 Python里，文件名，命令参数，环境变量用字符串类型表示。在一些系统里，在将这些字符串发送到操作系统之前，必须将这些字符串进行解码并从字节中解码。Python使用文件系统编码来执行此转换（看 sys.getfilesystemencoding()）。

在3.1版有改变：在一些系统里，使用文件系统编码的转换可能会失败。在 Python里使用 surrogateescape 编码错误处理程序，意味着无法解码的字节被Unicode字符U + DCxx替换为解码，而这些字节又被转换为编码的原始字节。

文件系统编码必须保证成功解码128下的所有字节。如果文件系统编码不能提供此保证，API函数可能会引起单值错误。

## Process Parameters

这些函数和数据项提供信息，并对当前的进程和用户进行操作。

#### os.ctermid()

    返回对应于进程控制终端的文件名。

    Availability:Unix

#### os.environ

    表示字符串环境的映射对象。例如，environ['HOME']是你 home 的路径名（在一些平台），就像 C 中的 gotenv("HOME")。

    这个映射在 os 模块第一次被导入时获取，通常在Python启动处理site.py的一部分。在这之后的改变 os.environ 不会反映到这个映射里，除非直接修改 os.environ。

    如果平台支持 putenv() 函数，这个映射可以用来修改环境和查询环境。当映射被修改时 putenv() 将自动被调用。

    在 Unix, 键和值用sys.getfilesystemencoding()和“surrogateescape”错误处理程序。如果你想要使用不同的编码使用 environb。

    注意：直接调用 putenv() 不改变 os.environ,因此最好是修改 os.environ。

    注意：在一些平台里，包括 FreeBSD 和 Mac OS X，设置 environ 可能造成内存泻漏。请参考putenv()的系统文档。

    如果没有 putenv()，可以将此映射的修改副本传递给适当的流程创建函数，以使子进程使用修改后的环境。

    如果平台支持 unsetenv()函数，你如删除映射里的项到未设置的环境变量。当 os.environ 里的项被删除时，unsetenv() 将自动调用，删除的方法有 pop() 和 clear()。

#### os.environb

    environ 的字节版：将环境表示为字节字符串的映射对象。environ 和 environb 是同步的（修改 environ 也会更新 environb，反之也一样）。