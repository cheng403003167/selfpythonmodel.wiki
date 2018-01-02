pickle 模块实现了用于序列化和反序列化Python对象结构的二进制协议。“Pickling”是将Python对象层次结构转换为字节流的过程，“unpickling”是反向操作，即一个字节流(从二进制文件或字节类对象)转换回对象层次结构。Pickling (和 unpickle )也被称为“序列化”、“编组”[1]或“扁平化”;然而，为了避免混淆，这里使用的术语是“pickling”和“unpickling”。

警告:pickle 模块不能防止错误或恶意构造的数据。永远不要从一个不可信的或未经验证的源接收到 unpickle 数据。

## 和 Python 另一些模块的关系

### 和 marshal 比较

Python 有更原始的序列化模块叫 marshal，但 pickle 总是首选的序例化 Python 对象的方法。marshal 的存在主要是为了支持 Python 的 .pyc 文件。

pickle 模块和 marshal 有几个重要的不同是：

1.pickle 模块跟踪已经序例化的对象，之后对相同对象引用时就不会再次序例化。marshal 不会这样。这对递归对象和对象共享都有影响。递归对象是对象包含引用自己的对象。marshal 不处理这个，实际上，使用 marshal 处理递归对象在 Python 解释器里会造成冲突。当对象层次结构中不同位置的同一对象有多个引用时，对象共享就会发生。pickle只存储一次这样的对象，并确保所有其他引用指向主副本。共享对象仍然共享，这对于可变对象来说非常重要。

2.marshal 不能用于序列化用户定义的类及其实例。pickle可以透明地保存和还原类实例，但是，类定义必须是可输入的，并且与存储对象时的模块相同。

3.marshal序列化格式不保证可以跨Python版本移植，因为它主要的工作是支持 .pyc 文件。当需要时，Python实现者保留更改非向后兼容方式的序列化格式的权利。pickle序列化格式保证在Python发行版中向后兼容。

### 和 json 比较
pickl e协议和 JSON 之间存在根本的区别：

1.JSON 是一个文本序例化格式（它输出unicode文本，尽管大多数时间它被编码到utf -8），pickle 是一个二进制序例化格式。

2.JSON 是一个人类可读的，pickle 不是；

3.JSON 是在 Python 生态系统之外的可互操作和广泛使用的格式。pickle 是特定于 Python 的。

4.默认情况下，JSON 只能表示 Python 内置类型的子集，而不表示自定义类。pickle可以表示极其大量的Python类型（很多都是自动的，通过聪明地使用Python的内省设备;复杂的情况可以通过实现特定的对象api来解决）。

## 数据流格式

pickle 数据流格式是 Python 特定的。这有一个优点，即不存在像JSON或XDR这样的外部标准强加的限制（不能代表指针共享）；然而这也意味着非 Python 项目不能重建 Python 对象。

默认情况下，pickle数据格式使用相对紧凑的二进制表示形式。如果您需要最优的尺寸特征，您可以有效地压缩pickle数据。

模块 pickletools 包含用于分析 pickle 生成的数据流的工具。pickletools 源代码对 pickle 协议使用的操作码有广泛的评论。

pickling 目前可以使用5个不同的协议。使用的协议越高，就越需要使用Python来读取所生成的pickle。

1.协议0是基于人类可读的协议，向后兼容 Python 早期的版本。

2.协议1是旧的二进制格式，也兼容早期的 Python 版本。

3.协议2是在 Python2.3 加入的，它提供了更高效的新式类的 pickle。参考PEP 307了解协议2所带来的改进信息。

4.协议3是在 Python3 加入的，它对字节对象有显式的支持，并且不能被Python 2. x进行 unpickle。这是默认协议，在需要与其他 Python 3 版本兼容时推荐的协议。

5.协议4在 Python3.4 加入。它增加了对非常大的对象的支持，对更多种类的对象进行pickle，以及一些数据格式的优化。参考PEP 3154，了解第4协议带来的改进信息。

请注意：序列化是比持久性更原始的概念，虽然 pickle 用于读取和写入文件对象，但它不处理命名持久对象的问题，也不处理并发访问持久对象的(更复杂的)问题。pickle 模块可以将一个复杂的对象转换成一个字节流，它可以将字节流转换为具有相同内部结构的对象。对于这些字节流，最明显的事情可能是将它们写到一个文件中，但也可以通过网络将它们发送到数据库或将它们存储到数据库中。shelve 模块提供了一个简单的接口，可以在 dbm 样式的数据库文件中 pickle 和解 pickle 对象。

## 模块接口

序例化一个对象，你可以简单的调用 dumps() 函数。相反的，反序例化一个数据流，调用 loads() 方法。然而，如果你想要更多的控制序例化和反序例化，你能分别创建一个 Pickler 或 Unpickler 对象。

pickle模块提供了以下常量：

#### pickle.HIGHEST_PROTOCOL

    一个整数，当前最高的协议版本。该值可以作为协议值传递给函数dump（）和dumps（）以及Pickler构造函数。

#### pickle.DEFAULT_PROTOCOL

    一个整数，表示 pickling 默认的协议版本。可能小于 HIGHEST_PROTOCOL 。当前默认的协议是 3 。一个为 Python3 设计的新协议。

pickle 模块提供了下例函数：

#### pickle.dump(obj, file, protocol=None, *, fix_imports=True)

    将一个对象写进一个文件。这个方法相当于 Pickler(file, protocol).dump(obj)。

    可选 protocol 参数是一个整数。表示使用 pickle 的哪个版本。支持的版本从0到 HIGHEST_PROTOCOL 。如果不指定，默认使用 DEFAULT_PROTOCOL 的值。如果给一个负值，则使用 HIGHEST_PROTOCOL 的值。

    file 参数必需是有一个 write() 方法的接收单字节的参数。它可以是一个在磁盘打开的能写入二进制的文件，io.BytesIO 实例。或是符合这个接口的自定义对象。

    如果 fix_imports 是 true 和 协议小于 3，pickle 将映射 Python3 的名字到 Python2 的旧模块名，以便于 pickle 数据流在 Python2 是可读。

#### pickle.dumps(obj, protocol=None, *,fix_imports=True)

    将对象的 pickle 表示形式作为字节对象返回，而不是将其写入文件。

    参数 protocol 和 fix_imports 和 dump() 函数的一样。

#### pickle.load(file, *,fix_imports=Ture, encoding="ASCII",errors="strict")

    从一个打开的文件对象中读取一个 pickled 对象，返回其中指定的重组对象层次结构。这个方法相当于 Unpickler(file).load()。

    pickle 的协议版本是自动检测的，所以没有 protocol 参数。