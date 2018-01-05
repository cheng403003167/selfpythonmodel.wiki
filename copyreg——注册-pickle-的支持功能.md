copyreg模块提供了一种定义在pickle特定对象时使用的函数的方法。pickle和copy模块在pickling/copying这些对象时使用这些函数。该模块提供了关于对象构造函数的配置信息，而不是类。这样的构造函数可能是工厂函数或类实例。

#### copyreg.constructor(object)

    声明对象是一个有效的构造函数。如果对象不是可调用的(因此不作为构造函数有效)，则会引发类型错误。

#### copyreg.pickle(type,function,constructor=None)

    声明该函数应该用作type类型对象的“还原”函数。函数应该返回包含两个或三个元素的字符串或元组。

    如果提供了可选的构造函数参数，它是一个可调用的对象，可以使用在pickle时函数返回的参数的tuple来重建对象。如果对象是类或构造函数不可调用，则会引发类型错误。

    有关函数和构造函数的接口的更多细节，请参见pickle模块。注意，pickle对象的dispatch_table属性或pickle的子类pickle.Pickler还可以用于声明还原功能。

## 例子

下面的示例将展示如何注册pickle函数以及如何使用它:

    >>> import copyreg, copy, pickle
    >>> class C(object):
    ...     def __init__(self, a):
    ...         self.a = a
    ...
    >>> def pickle_c(c):
    ...     print("pickling a C instance...")
    ...     return C, (c.a,)
    ...
    >>> copyreg.pickle(C, pickle_c)
    >>> c = C(1)
    >>> d = copy.copy(c)
    pickling a C instance...
    >>> p = pickle.dumps(c)
    pickling a C instance...
