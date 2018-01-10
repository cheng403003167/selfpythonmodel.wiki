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

    environb 仅仅只在 supports_bytes_environ 为 True 时可用。

#### os.chdir(path)
#### os.fchdir(fd)
#### os.getcwd()

    以上方法描述在 Files and Directories。

#### os.fsencode(filename)

    将类似路径的文件名与“surrogateescape”错误处理程序(或“严格”)编码到文件系统中;返回字节不变。

    fsdecode() 是这个方法的反转。

    增加支持实现 os.PathLike 接口。

#### os.fsdecode(filename)

    从“surrogateescape”错误处理程序(或在Windows上“严格”)中从文件系统中解码类似路径的文件名;返回str不变。

    fsencode() 是这个方法的反转。

    增加支持实现 os.PathLike 接口。

#### os.fspath(path)

    返回路径的文件系统表示。

    如果传入了str或字节，那么它将保持不变。否则，调用__fspath__()，只要它是一个str或bytes对象，它的值就会返回。在所有其他情况下，都报TypeError。

#### class os.PathLike

    表示文件系统路径的对象的抽象基类，例如，pathlib.PurePath。

    abstractmethod __fspath__()

        返回路径的文件系统表示。

        该方法应该只返回一个str或字节对象，首选项是str。

#### os.getenv(key,default=None)

    如果环境变量 key 存在，返回它的值，不存在返回 default 的值。key,default 和 返回值是字符串。

    在 Unix，keys 和 value 被 sys.getfilesystemencoding() 解码和“surrogateescape”错误处理程序。如果你想使用不同的编码，使用 os.getenvb()。

    可利用：更多的是在 Unix,Windows。

#### os.getenvb(key,default=None)

    如果环境变量 key 存在，返回它的值，不存在返回 default 的值。key,default 和 返回值是字节。

    getenvb() 仅仅在 supports_bytes_environ 为 True 时可用。

    可利用：更多的是在 Unix。

#### os.get_exec_path(env=None)

    返回将在启动进程时搜索命名可执行文件的目录列表，类似于shell。在指定的时候，env应该是一个环境变量字典来查找路径。默认情况下，当env为None时，使用 environ。

#### os.getegid()

    返回当前进程的有效组id。这对应于在当前进程中执行的文件上的“set id”位。

    可利用：Unix

#### os.geteuid()

    返回当前程序的有效用户 id。

    可利用：Unix。

#### os.getgid()

    返回当前程序的组 id。

    可利用：Unix。

#### os.getgrouplist(user,group)

    用户所属的组id返回列表。如果组不在列表中，则包括;通常，组被指定为用户密码记录中的组ID字段。

    可利用：Unix。

#### os.getgroups()

    与当前进程相关联的补充组id的返回列表。

    可利用：Unix。

    注意：在 Mac OS X 里，getgroups() 的行为和在 Unix 平台里的不同。如果Python解释器是基于10.5或更早的部署目标构建的，getgroup()返回与当前用户进程关联的有效组id列表。此列表仅限于系统定义的条目数，通常为16，并且如果有适当的特权可以通过调用setgroups()进行修改。如果使用大于10.5的部署目标构建，getgroups()将返回与该进程的有效用户id关联的用户的当前组访问列表。组访问列表可能在流程的生命周期内更改，它不受对setgroups()的调用的影响，它的长度不限于16。可以通过sysconfig . get_config_var()获得部署目标值，MACOSX_DEPLOYMENT_TARGET。

#### os.getlogin()

    返回登录到进程控制终端的用户的名称。在大多数情况下，使用环境变量LOGNAME或USERNAME来查找用户是谁，或pwd.getpwuid(os.getuid())[0]来获取当前真实用户id的登录名更有用。

    可利用：Unix,Windows。

#### os.getpgid(pid)

    用进程id pid返回进程的进程组id。如果pid为0，则返回当前进程的进程组id。

    可利用：Unix。

#### os.getpgrp()

    返回当前程序组的 id。

    可利用：Unix。

#### os.getpid()

    返回当前程序 id。

#### os.getppid()

    返回父进程id。当父进程退出时，在Unix上返回的id是init进程(1)中的一个，在Windows上它仍然是相同的id，这可能已经被另一个进程重用了。

    可利用：Unix,Windows。

#### os.getpriority(which,who)

    计划调度优先级。值 which 是PRIO_PROCESS、PRIO_PGRP或PRIO_USER其中一个，以及 who 被解释为与哪个(PRIO_PROCESS的进程标识符、PRIO_PGRP的进程组标识符、PRIO_USER的用户ID)相关。who表示(分别)调用进程、调用进程的进程组或调用进程的实际用户ID的零值。

    可利用：Unix。

#### os.PRIO_PROCESS
#### os.PRIO_PGRP
#### os.PRIO_USER

    getpriority() 和 setpriority() 的参数。

    可利用：Unix。

#### os.getresuid()

    返回一个元组(ruid, euid, suid)，表示当前进程的真实、有效和保存的用户id。

    可利用：Unix。

#### os.getresgid()

    返回一个tuple (rgid, egid, sgid)，表示当前进程的真实、有效和保存的组id。

    可利用：Unix。

#### os.getuid()

    返回当前程序真实的用户id。

    可利用：Unix。

#### os.initgroups(username,gid)

    调用系统initgroups()来初始化组访问列表，其中包含指定用户名的所有组，加上指定的组id。

    可利用：Unix。

#### os.putenv(key,value)

    设置环境变量名 key 的值为 value。对环境的这些更改会影响从os.system()、popen()或fork()和execv()开始的子进程。

    可利用：大部分在 Unix,和 Windows。

    注意：在一些平台，包括 FreeBSD 和 Mac OS X，设置 environ 可能造成内存泻漏。阅读 putenv 的系统文档。

    当 putenv() 被支持时，对项目 os.environ 的赋值会自动转换为对 putenv() 的相应调用;然而，调用 putenv() 不更新 os.environ，所以它实际上更适合分配给 os.environ 的项目。

#### os.setegid(egid)

    设置当前程序的有效 id 组。

    可利用：Unix。

#### os.seteuid(euid)

    设置当前程序的有效用户 id。

    可利用：Unix。

#### os.setgid(gid)

    设置当前程序的 id 组。

    可利用：Unix。

#### os.setgroups(groups)

    设置与当前进程关联的补充组id列表到 groups。groups 必需是一个列表，列表里的每一项必需是整数。此操作通常只对超级用户可用。

    可利用：Unix。

    注意：在Mac OS X上，组的长度可能不会超过系统定义的有效组id的最大数量，通常为16。查看 getgroups() 的文档，它可能不会返回与调用
 setgroups() 相同的组列表。

#### os.setpgrp()

    调用系统调用setpgrp()或setpgrp(0,0)，这取决于实现了哪个版本(如果有的话)。参见Unix手册中的语义。

    可利用：Unix。

#### os.setpgid(pid,pgrp)

    调用系统调用setpgid()，将id为id的进程组id设置为id pgrp的进程组。参见Unix手册中的语义。

    可利用：Unix。

#### os.setpriority(which,who,prioity)

    设置程序调度优先级。值 which 是 PRIO_PROCESS,PRIO_PGRP或PRIO_USER。who 是和 which 相对的（一个程序对应 PRIO_PROCESS，程序组对应 PRIO_PGRP，用户 ID 对应 PRIO_USER）。零值的 who 表示调用程序，程序组，或用户的真实 ID。priority 是-20到19间的值。默认是0；低优先级会导致更有利的调度。

    可利用：Unix。

#### os.setregid(rgid,egid)

    设置当前程序的真实有效的 id 组。

    可利用：Unix。

#### os.setresgid(rgid,egid,sgid)

    设置当前进程的真实、有效和保存的组id。

    可利用：Unix。

#### os.setresuid(ruid,euid,suid)

    设置当前进程的真实、有效和保存的用户id。

    可利用：Unix。

#### os.setreuid(ruid,euid)

    设置当前程序的真实有效的用户 id。

    可利用：Unix。

#### os.getsid(pid)

    调用系统调用 getsid()。

    可利用：Unix。

#### os.setsid()

    调用系统调用 setsid()。

    可利用：Unix。

#### os.setuid(uid)

    设置当前程序的用户 id。

    可利用：Unix。
 
#### os.strerror(code)

    返回在 code 里错误代码的错误信息。