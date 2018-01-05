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

    参数 file 必需有两个方法，一个有整数参数的 read() 方法和一个无参数的 readline() 方法。两个方法应该返回字节。file 可以是一个在磁盘打开的能写入二进制的文件，io.BytesIO 实例。或是符合这个接口的自定义对象。

    可选参数是 fix_imports,encoding 和 errors，这三个参数通常是控制 pickle 生成器兼容 Python2 的。如果 fix_imports 是 true, pickle 将试着去映射 Python2 的名字到 Python3 的名字。encoding 和 errors 决定 pickle 怎么样解码 8字节字符串实例的 Python2 pickled;默认参数是"ASCII" 和 “strict”。

#### pickle.loads(bytes_object,*,fix_imports=True,encoding="ASCII",errors="strict")

    从一个字节对象中读取一个 pickled 对象，返回其中指定的重组对象层次结构。

    pickle 的协议版本是自动检测的，所以没有 protocol 参数。

    可选参数是 fix_imports,encoding 和 errors，这三个参数通常是控制 pickle 生成器兼容 Python2 的。如果 fix_imports 是 true, pickle 将试着去映射 Python2 的名字到 Python3 的名字。encoding 和 errors 决定 pickle 怎么样解码 8字节字符串实例的 Python2 pickled;默认参数是"ASCII" 和 “strict”。

pickle 模块定义了错误：

#### exception pickle.PickleError

    pickling 错误的基础类，它继承了 Exception。

#### exception pickle.PicklingError

    当序例化一个不可序例化的对象时，报这个错误。它继承 PickleError。

#### exception pickle.UnpicklingError

    当反序例化一个对象出现问题时报这个错误，例如数据损坏或安全违规。它继承 PickleError。

    注意，有一些错误在反序例化时也可能出现，包括（但不需要限制）AttributeError,EOFError,ImportError,和 IndexError。

pickle 模块导出两个类，Pickler 和 Unpickler:

#### class pickle.Pickler(file, protocol=None,*,fix_imports=True)

    这需要一个二进制文件来写入一个pickle数据流。

    可选 protocol 参数是一个整数。表示使用 pickle 的哪个版本。支持的版本从0到 HIGHEST_PROTOCOL 。如果不指定，默认使用 DEFAULT_PROTOCOL 的值。如果给一个负值，则使用 HIGHEST_PROTOCOL 的值。

    file 参数必需是有一个 write() 方法的接收单字节的参数。它可以是一个在磁盘打开的能写入二进制的文件，io.BytesIO 实例。或是符合这个接口的自定义对象。

    如果 fix_imports 是 true 和 协议小于 3，pickle 将映射 Python3 的名字到 Python2 的旧模块名，以便于 pickle 数据流在 Python2 是可读。

##### dump(obj)

    将对象序例化后写入文件。

##### persistent_id(obj)

    默认不做任何事情，因此子类可以覆盖它。

    如果persistent_id（）返回None，obj会像平常一样被序例。 任何其他值都会导致Pickler将返回的值作为obj的持久ID发出。 这个持久ID的含义应该由Unpickler.persistent_load（）定义。 请注意，由persistent_id（）返回的值本身不具有持久性ID。

    可以看 Persistence of External Objects 找详细的说明和使用示例。

##### dispatch_table

    pickler对象的dispatch table是可以使用copyreg.pickle（）声明的那种reduce函数的注册表。 它是一个映射，它的键是类，其值是简化函数。 约简函数采用关联类的单个参数，并且应该与__reduce __（）方法符合相同的接口。

    默认情况下，pickler对象不具有dispatch_table属性，而是使用由copyreg模块管理的全局调度表。 但是，要为特定的pickler对象自定义pickling，可以将dispatch_table属性设置为类似于dict的对象。 或者，如果Pickler的子类具有dispatch_table属性，那么这将被用作该类的实例的默认调度表。

    使用案例看 Dispatch Tables。

##### fast

    弃用

    如果你需要更紧凑的 pickles。使用 pickletools.optimize()。

#### class pickle.Unpickler(file,*,fix_imports=True,encoding="ASCII",errors="strict")

    这需要一个二进制文件来读一个pickle数据流。

    可选 protocol 参数是一个整数。表示使用 pickle 的哪个版本。支持的版本从0到 HIGHEST_PROTOCOL 。如果不指定，默认使用 DEFAULT_PROTOCOL 的值。如果给一个负值，则使用 HIGHEST_PROTOCOL 的值。

    file 参数必需是有一个 write() 方法的接收单字节的参数。它可以是一个在磁盘打开的能写入二进制的文件，io.BytesIO 实例。或是符合这个接口的自定义对象。

    如果 fix_imports 是 true 和 协议小于 3，pickle 将映射 Python3 的名字到 Python2 的旧模块名，以便于 pickle 数据流在 Python2 是可读。

##### load()

    从一个打开的文件里读一个 pickled 对象，返回其中指定的重组对象层次结构。

##### persistent_load(pid)

    默认报一个 UnpicklingError 的错误。

    如果定义了，persistent_load() 应该返回一个指定的对象通过持久化的 ID pid。如果遇到无效的持久性ID，报一个 UnpicklingError 的错误。

    详细信息和使用示例看 Persistence of External Objects。

##### find_class(module, name)

    如有必要，导入模块，并返回名为name的对象，其中模块和名称参数是str对象。 请注意，与名称不同，find_class（）也用于查找函数。

    子类可以覆盖这个来获得对什么类型的对象以及它们如何被加载的控制，潜在地降低安全风险。详细信息看 Restricting Globals。

## 什么可以 pickled 和 unpickled ？

下面的类型可以 pickled:

1. None,True,False
2. 整数，浮点数，复数
3. 字符串，字节，bytearrays
4. 元组，列表，集合，仅仅包含可序例的对象的字典
5. 使用 def 定义的模块，不是 lambda
6. 在模块顶层的内置函数
7. 在模块顶层定义的类
8. __dict__类的实例或调用 __getstate__() 的结果是可序例化的（看 Pickling Class Instances 获取详细信息）

尝试序例化一个不可序例化的对象时会报一个 PicklingError 的错误，当发生这种情况时，一个不期待的字节数可能已经写进了底层文件。试图序例一个高度递归的数据结构可能会超过最大递归深度，会报一个 RecursionError 的错误。你可以小心的设置这个限制通过 sys.setrecursionlimit()。

注意函数（内置和用户定义）是通过名字引用，不是通过值。这意味着只有函数名称被序例化，以及定义该函数的模块名称。函数的代码和它的任何函数属性都不被序例化。 因此，定义模块必须是不可序例化的环境中可导入的，模块必须包含指定的对象，否则会引发异常。

类似地，类也被命名引用序例化，所以在不可序例化环境中的相同限制也适用。 请注意，没有任何类的代码或数据被序例化，因此在下面的示例中，在unpickling环境中不会恢复类属性attr：

这些限制是为什么可序例化的函数和类必须在模块的顶层定义。

同样，当类实例被序例化时，他们的类的代码和数据也不会随之被序例化。 只有实例数据被序例化。 这是有目的地完成的，所以你可以修复类中的错误或者向类中添加方法，并且仍然加载用早期版本的类创建的对象。 如果您计划使用能够查看多个版本的类的对象，则可能需要在对象中添加版本号，以便可以通过类的__setstate __（）方法进行适当的转换。

## Pickling 类实例

在本节中，我们将描述可用于定义，定制和控制如何对实例进行pickle和unpickled的一般机制。

在大多数情况下，不需要额外的代码来使实例可供序例化。默认，pickle将通过内省检索实例的类和属性。当一个类实例不可序例化时，它的 __init__() 方法通常不可调用。默认行为首先创建一个未初始化的实例，然后恢复保存的属性。下面代码显示了这个行为的实现：

    def save(obj):
        return (obj.__class__,obj.__dict__)

    def load(cls, attributes):
        obj = cls.__new__(cls)
        obj.__dict__.update(attributes)
        return obj

类能通过一个或几个指定的方法改变默认的行为：

#### object.__getnewargs_ex__()

    在协议2和更新版本中，实现__getnewargs_ex __（）方法的类可以指定在未 pickle 的情况下传递给__new __（）方法的值。该方法必须返回一对(args,kwargs)，其中 args 是位置参数的元组，kwargs 是一个用于构造对象的命名参数的字典。这些将被传递到 __new__() 方法进行 unpickle。

    如果类的__new__()方法只需要关键字参数，则应该实现此方法。否则，建议兼容实现__getnewargs__()。

#### object.__getnewargs__()

    此方法与__getnewargs_ex__()类似，但只支持位置参数。它必须返回一组参数args，这些参数将被传递给__new__()方法。

    如果定义了 __getnewargs__() 方法，__getnewargs__() 方法就不会调用。

#### object.__getstate__()

    类可以进一步影响其实例的 pickle 方式;如果类定义方法 __getstate__() ，则调用它，将返回的对象作为实例的内容 pickle ，而不是实例字典的内容。如果 __getstate__() 方法不存在，则实例的 __dict__ 将像往常一样被 pickle。

#### object.__setstate__()

    在 unpickle 中，如果类定义 __setstate__() ，则调用 unpickl e状态。在这种情况下，不需要将状态对象作为字典。否则，pickle 状态必须是一个字典，它的条目被分配给新实例的字典。

    注意：如果 __getstate__() 返回一个 False 值，__setstate__() 在 unpickling 时将不会调用。

有关如何使用方法__getstate__()和__setstate__()的更多信息，请参阅 Handling Stateful Objects。

注意：在 unpickle 时，可以调用__getattr__()、__getattribute__()或__setattr__()之类的方法。如果这些方法依赖于某些内部不变式，那么类型应该实现__getnewargs__()或__getnewargs_ex__()来建立这样一个不变的;否则，将不会调用__new__()或__init__()。

如我们所见，pickle 不直接使用上面描述的方法。实际上，这些方法是实现 __reduce__() 特殊方法的 copy 协议的一部分。copy 协议提供了一个统一的接口，用于检索 pickle 和复制对象所需的数据。

尽管强大，在类中直接实现 __reduce__() 是容易出错的。出于这个原因，类设计人员应该使用高级接口(也就是。在可能的情况下，__getnewargs_ex__()、__getstate__()和__setstate__())。然而，我们将展示使用 __reduce__() 是唯一的选择或导致更高效的 pickling 或两者兼而有之的情况。

#### object.__reduce__()

    接口目前定义如下。__reduce__()方法不接受任何参数，并返回一个字符串，或者最好是一个tuple(返回的对象通常被称为“reduce值”)。

    如果返回一个字符串，则该字符串应该被解释为全局变量的名称。它应该是对象的本地名称相对于它的模块;pickle模块搜索模块名称空间以确定对象的模块。这种行为通常适用于单例。

    当一个元组被返回时，它必须在2到5个项目之间。可选项可以省略，也可以不作为其值提供。每一项的语义学顺序如下:

    1.一个可调用的对象，它将被调用来创建对象的初始版本。

    2.可调用对象的一个元组参数。如果callable不接受任何参数，则必须给出一个空元组。

    3.可选地，对象的状态，将被传递到对象的 __setstate__() 方法，如前所述。如果对象没有这样的方法，那么该值必须是一个字典，并且它将被添加到对象的__dict__属性中。

    4.可选地，一个迭代器(而不是一个序列)产生连续的项。这些项将被添加到对象中，或者使用 obj.append (项)，或者在批处理中使用obj.extend(list_of_items)。这主要用于列表子类，但是其他类可以使用它，只要它们有 append() 和 extend() 方法并具有适当的签名。(是否使用 append() 或 extend() ，取决于使用的 pickle 协议版本以及添加的项的数量，因此必须支持这两个版本。)

    5.可选地，迭代器(不是序列)产生连续的键值对。使用 obj[key]=value 将这些项存储到对象中。这主要用于 dictionary 子类，但是其他类可以使用它，只要它们实现 __setitem__() 。

#### object.__reduce_ex__(protocol)

    或者，可以定义 __reduce_ex__() 方法。唯一的区别是该方法应该采用单个整数参数，即协议版本。在定义时，pickle 将在 __reduce__() 方法上选择它。此外，__reduce__() 自动成为扩展版本的同义词。此方法的主要用途是为旧的 Python 版本提供向后兼容的 reduce 值。

## 扩展对象的持久性

为了对对象持久性的好处，pickle 模块支持对 pickle 数据流之外的对象引用的概念。这些对象由一个持久的 ID 引用，这个 ID 应该是一个字符串的字母数字字符(对于协议0)或只是一个任意对象(对于任何较新的协议)。

pickle 模块未定义此类持久id的解析;它将把该解析委托给 pickler 和 unpickler 、persistent_id() 和 persistent_load() 的用户定义的方法。

为了 pickle 具有外部持久id的对象，pickler 必须具有自定义的 persistent_id() 方法，该方法将对象作为参数，并返回该对象的任何一个或一个持久id。当没有人返回时，pickler只是简单地将对象pickle为正常。当返回一个持久ID字符串时，pickler将把该对象和一个标记一起pickle，以便unpickler将它识别为持久ID。

对于 unpickle 外部对象，unpickler 必须具有自定义 persistent_load() 方法，该方法获取持久ID对象并返回被引用的对象。

这里有一个综合的示例，展示了如何通过引用来使用持久ID来pickle外部对象。

    # Simple example presenting how persistent ID can be used to pickle
    # external objects by reference.
    
    import pickle
    import sqlite3
    from collections import namedtuple
    
    # Simple class representing a record in our database.
    MemoRecord = namedtuple("MemoRecord", "key, task")
    
    class DBPickler(pickle.Pickler):
    
        def persistent_id(self, obj):
            # Instead of pickling MemoRecord as a regular class instance, we emit a
            # persistent ID.
            if isinstance(obj, MemoRecord):
                # Here, our persistent ID is simply a tuple, containing a tag and a
                # key, which refers to a specific record in the database.
                return ("MemoRecord", obj.key)
            else:
                # If obj does not have a persistent ID, return None. This means obj
                # needs to be pickled as usual.
                return None
    
    
    class DBUnpickler(pickle.Unpickler):
    
        def __init__(self, file, connection):
            super().__init__(file)
            self.connection = connection
    
        def persistent_load(self, pid):
            # This method is invoked whenever a persistent ID is encountered.
            # Here, pid is the tuple returned by DBPickler.
            cursor = self.connection.cursor()
            type_tag, key_id = pid
            if type_tag == "MemoRecord":
                # Fetch the referenced record from the database and return it.
                cursor.execute("SELECT * FROM memos WHERE key=?", (str(key_id),))
                key, task = cursor.fetchone()
                return MemoRecord(key, task)
            else:
                # Always raises an error if you cannot return the correct object.
                # Otherwise, the unpickler will think None is the object referenced
                # by the persistent ID.
                raise pickle.UnpicklingError("unsupported persistent object")
    
    
    def main():
        import io
        import pprint
    
        # Initialize and populate our database.
        conn = sqlite3.connect(":memory:")
        cursor = conn.cursor()
        cursor.execute("CREATE TABLE memos(key INTEGER PRIMARY KEY, task TEXT)")
        tasks = (
            'give food to fish',
            'prepare group meeting',
            'fight with a zebra',
            )
        for task in tasks:
            cursor.execute("INSERT INTO memos VALUES(NULL, ?)", (task,))
    
        # Fetch the records to be pickled.
        cursor.execute("SELECT * FROM memos")
        memos = [MemoRecord(key, task) for key, task in cursor]
        # Save the records using our custom DBPickler.
        file = io.BytesIO()
        DBPickler(file).dump(memos)
    
        print("Pickled records:")
        pprint.pprint(memos)
    
        # Update a record, just for good measure.
        cursor.execute("UPDATE memos SET task='learn italian' WHERE key=1")
    
        # Load the records from the pickle data stream.
        file.seek(0)
        memos = DBUnpickler(file, conn).load()
    
        print("Unpickled records:")
        pprint.pprint(memos)
    
    
    if __name__ == '__main__':
        main()

## 调度表

如果想要自定义某些类的pickle，而不打扰依赖pickle的其他代码，那么可以创建一个带有私有分派表的pickler。

copyreg模块管理的全局调度表可用作copyreg.dispatch_table。因此，你可以选择使用copyreg.dispatch_table 修改后的拷贝。dispatch_table作为一个私有调度表。

例如：

    f = io.BytesIO()
    p = pickle.Pickler(f)
    p.dispatch_table = copyreg.dispatch_table.copy()
    p.dispatch_table[SomeClass] = reduce_SomeClass

创建pickle实例。Pickler带有一个专用的用于处理SomeClass类的专用调度表。另外,代码

    class MyPickler(pickle.Pickler):
        dispatch_table = copyreg.dispatch_table.copy()
        dispatch_table[SomeClass] = reduce_SomeClass
    f = io.BytesIO()
    p = MyPickler(f)

## 处理状态对象

下面是一个演示如何修改类的pickle行为的示例。TextReader类打开一个文本文件，每次调用readline()方法时，返回行号和行内容。如果一个TextReader实例被pickle，那么除了文件对象成员之外的所有属性都将被保存。当实例unpickle时，该文件将重新打开，并从最后一个位置读取简历。__setstate__()和__getstate__()方法用于实现该行为。

    class TextReader:
        """Print and number lines in a text file."""
    
        def __init__(self, filename):
            self.filename = filename
            self.file = open(filename)
            self.lineno = 0
    
        def readline(self):
            self.lineno += 1
            line = self.file.readline()
            if not line:
                return None
            if line.endswith('\n'):
                line = line[:-1]
            return "%i: %s" % (self.lineno, line)
    
        def __getstate__(self):
            # Copy the object's state from self.__dict__ which contains
            # all our instance attributes. Always use the dict.copy()
            # method to avoid modifying the original state.
            state = self.__dict__.copy()
            # Remove the unpicklable entries.
            del state['file']
            return state
    
        def __setstate__(self, state):
            # Restore instance attributes (i.e., filename and lineno).
            self.__dict__.update(state)
            # Restore the previously opened file's state. To do so, we need to
            # reopen it and read from it until the line count is restored.
            file = open(self.filename)
            for _ in range(self.lineno):
                file.readline()
            # Finally, save the file.
            self.file = file

可以这样使用：

   >>> reader = TextReader("hello.txt")
   >>> reader.readline()
   '1: Hello world!'
   >>> reader.readline()
   '2: I am line number two.'
   >>> new_reader = pickle.loads(pickle.dumps(reader))
   >>> new_reader.readline()
   '3: Goodbye!'
 
## 全局限制

默认情况下，unpickle 将导入它在 pickle 数据中找到的任何类或函数。对于许多应用程序来说，这种行为是不可接受的，因为它允许 unpickler 输入和调用任意代码。考虑一下这个手工制作的 pickle 数据流在加载时做了什么:

    >>> import pickle
    >>> pickle.loads(b"cos\nsystem\n(S'echo hello world'\ntR.")
    hello world
    0

在本例中，unpickler导入了os.system()函数，然后应用字符串参数“echo hello world”。虽然这个例子是无害的，但是不难想象一个会破坏你的系统的例子。

出于这个原因，您可能希望通过自定义unpickler.find_class()来控制 unpickle 的内容。与它的名称不同的是，unpickler.find_class()在全局(即，请求一个类或一个函数)。因此，可以完全禁止全局限制或将其限制为安全子集。

这里有一个unpickler的例子，它只允许装入构建模块中的几个安全类:

    import builtins
    import io
    import pickle
    
    safe_builtins = {
        'range',
        'complex',
        'set',
        'frozenset',
        'slice',
    }
    
    class RestrictedUnpickler(pickle.Unpickler):
    
        def find_class(self, module, name):
            # Only allow safe classes from builtins.
            if module == "builtins" and name in safe_builtins:
                return getattr(builtins, name)
            # Forbid everything else.
            raise pickle.UnpicklingError("global '%s.%s' is forbidden" %
                                         (module, name))
    
    def restricted_loads(s):
        """Helper function analogous to pickle.loads()."""
        return RestrictedUnpickler(io.BytesIO(s)).load()

我们的unpickler工作的示例用法是:

    >>> restricted_loads(pickle.dumps([1, 2, range(15)]))
    [1, 2, range(0, 15)]
    >>> restricted_loads(b"cos\nsystem\n(S'echo hello world'\ntR.")
    Traceback (most recent call last):
      ...
    pickle.UnpicklingError: global 'os.system' is forbidden
    >>> restricted_loads(b'cbuiltins\neval\n'
    ...                  b'(S\'getattr(__import__("os"), "system")'
    ...                  b'("echo hello world")\'\ntR.')
    Traceback (most recent call last):
      ...
    pickle.UnpicklingError: global 'builtins.eval' is forbidden

正如我们的例子所示，你必须小心你所允许的 unplicked 的东西。因此，如果安全性是一个问题，您可能需要考虑其他替代方法，例如xmlrpc.client中的编组API或第三方解决方案。

## 性能

最近版本的pickle协议(从协议2和向上)为几个常见的特性和内置类型提供了高效的二进制编码。另外，pickle模块有一个用C编写的透明优化器。

## 例子

一个简单的使用 dump()和load()函数的代码：

    import pickle
    
    # An arbitrary collection of objects supported by pickle.
    data = {
        'a': [1, 2.0, 3, 4+6j],
        'b': ("character string", b"byte string"),
        'c': {None, True, False}
    }
    
    with open('data.pickle', 'wb') as f:
        # Pickle the 'data' dictionary using the highest protocol available.
        pickle.dump(data, f, pickle.HIGHEST_PROTOCOL)

下面的例子是读 pickled 的数据

    import pickle
    
    with open('data.pickle', 'rb') as f:
        # The protocol version used is detected automatically, so we do not
        # have to specify it.
        data = pickle.load(f)

涉及到的库

copyerg——用于扩展类型的Pickle接口构造函数注册。

pickletools——用于处理和分析pickle数据的工具。

shelve——索引的数据库对象;使用 pickle。

copy——浅层和深的对象复制。

marshal——高性能的内置类型的序列化。