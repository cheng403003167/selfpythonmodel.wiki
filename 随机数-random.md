# 生成伪随机数
该模块实现了各种分布的伪随机数生成器。

对于整数，从一个范围内选择。对于序列，有一个随机元素的均匀选择，一个函数生成一个列表的随机排列，以及一个不需要替换的随机抽样的函数。

在实线上，有计算均匀、正常(高斯)、对数正态、负指数、伽玛和贝塔分布的函数。为了生成角的分布，von Mises分布是可用的。

几乎所有的模块函数都依赖一个基础的函数random()，它在一个半开放的范围[0.0,1.0)内生成一个随机的浮点数。Python使用Mersenne Twister作为核心生成器。它产生53位精度浮点数，并有一个周期为2 **19937-1。C中的底层实现是快速和线程安全的。Mersenne Twister是现存最广泛的测试随机数生成器之一。然而，它并不适合加密的场景。

这个模块提供的方法实际上是 random.Random 隐藏实例的绑定方法。您可以实例化自己的random实例来获取不共享状态的生成器。

如果你想自己定制一个不同的类，Random 也能生成子类。在这个例子中，覆盖 random()，seed()，getstate()，和 setstate() 方法。可选的是，一个新的生成器能提供一个 getrandbits() 方法——它允许 randrange() 在任意大范围内产生选择。

random模块也提供SystemRandom类，使用系统函数 os.urandom() 从操作系统提供的源生成随机数。

警告：这个伪随机数模块不应该用在安全目的。安全或加密可以看 secrets模块。

## 记账功能

### random.seed(a=None, version=2)

    初始化随机数生成器。

    如果 a 缺省或 None，使用当前系统时间。如果随机源是由操作系统提供的，则替换系统时间。（看 os.urandom() 方法获取详细信息）

    如果 a 是一个整数，那么它就直接被使用。

    在版本2(默认)中，一个 str 、bytes 或 bytearray 对象被转换成一个int类型，并使用它的所有位元。

    版本3.2:迁移到版本2，它使用字符串种子中的所有比特。

### random.getstate()

    返回一个生成器当前内部状态的对象。这个对象可以被传递给setstate()来恢复状态。

### random.setstate(state)

    state 是在之前的 getstate() 中获得的，setstate()将生成器的内部状态恢复到调用getstate()时的状态。

### random.getrandbits(k)

    返回一个带有k个随机位的Python整数。该方法由MersenneTwister生成器提供，其他一些生成器也可以提供它作为API的可选部分。当可用时，getrandbits()允许randrange()处理任意大范围。