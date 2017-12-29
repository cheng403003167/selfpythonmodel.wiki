# 生成伪随机数
该模块实现了各种分布的伪随机数生成器。

对于整数，从一个范围内选择。对于序列，有一个随机元素的均匀选择，一个函数生成一个列表的随机排列，以及一个不需要替换的随机抽样的函数。

在实线上，有计算均匀、正常(高斯)、对数正态、负指数、伽玛和贝塔分布的函数。为了生成角的分布，von Mises分布是可用的。

几乎所有的模块函数都依赖一个基础的函数random()，它在一个半开放的范围[0.0,1.0)内生成一个随机的浮点数。Python使用Mersenne Twister作为核心生成器。它产生53位精度浮点数，并有一个周期为2 **19937-1。C中的底层实现是快速和线程安全的。Mersenne Twister是现存最广泛的测试随机数生成器之一。然而，它并不适合加密的场景。

这个模块提供的方法实际上是 random.Random 隐藏实例的绑定方法。您可以实例化自己的random实例来获取不共享状态的生成器。

如果你想自己定制一个不同的类，Random 也能生成子类。在这个例子中，覆盖 random()，seed()，getstate()，和 setstate() 方法。可选的是，一个新的生成器能提供一个 getrandbits() 方法——它允许 randrange() 在任意大范围内产生选择。

random模块也提供SystemRandom类，使用系统函数 os.urandom() 从操作系统提供的源生成随机数。

警告：这个伪随机数模块不应该用在安全目的。安全或加密可以看 secrets模块。

## 记录功能

#### random.seed(a=None, version=2)

    初始化随机数生成器。

    如果 a 缺省或 None，使用当前系统时间。如果随机源是由操作系统提供的，则替换系统时间。（看 os.urandom() 方法获取详细信息）

    如果 a 是一个整数，那么它就直接被使用。

    在版本2(默认)中，一个 str 、bytes 或 bytearray 对象被转换成一个int类型，并使用它的所有位元。

    版本3.2:迁移到版本2，它使用字符串种子中的所有比特。

#### random.getstate()

    返回一个生成器当前内部状态的对象。这个对象可以被传递给setstate()来恢复状态。

#### random.setstate(state)

    state 是在之前的 getstate() 中获得的，setstate()将生成器的内部状态恢复到调用getstate()时的状态。

#### random.getrandbits(k)

    返回一个带有 k 个随机位的 Python 整数。该方法由 MersenneTwister 生成器提供，其他一些生成器也可以提供它作为 API 的可选部分。当可用时， getrandbits() 允许 randrange() 处理任意大范围。

## 整数方法

#### random.randrange(stop)

#### random.randrange(start, stop[, step])

    返回一个随机的元素从 range(start, stop, step)。它和 choice(range(start, stop, step)) 相等，但不生成一个 range 对象。

    位置参数模式与range()匹配。不应该使用关键字参数，因为函数可能会使用你不期望的方式运行。

    在版本3.2中更改:randrange()对于产生同样的分布式值更为复杂。以前它使用的是一个像int(random()* n)的样式，它可以产生稍微不均匀的分布。

#### randint(a, b)

    返回一个随机的整数 N ,它的范围是 a <= N <= b。别名方法是 randrange(a, b+1)。

## 序例函数

#### random.choice(seq)

    返回一个随机的元素从一个不为空的序例 seq里。如果 seq 为空，则报错 IndexError。

#### random.choices(population, weights=None, *, cum_weights=None, k=1)

    返回一个k大小的元素列表，其中的元素由 population 的填充。如果 population 为空，则报错 IndexError。

    如果指定了一个权重序列，则根据相对权重进行选择。另外，如果给定一个cum_weights序列，则根据累积权重进行选择（可能使用 itertools.accumulate()计算）。例如，相对权重 [10,5,30,5] 和累积权重 [10,15,45,50] 相等。在内部，做选择之前相对权重被转成累积权重，因此，提供累积权重可以节省工作。

    如果没有指定权重或cum_weights，选择的概率是相等的。如果有 weights，则它的长度必需和 population 相等。否则会报错，TypeError。

    权重或cum_weights可以使用任何与random()返回的浮点值进行交互的数值类型。包括整数，浮点数和分数，但没有小数。

#### random.shuffle(x[, random])
    
    shuffle:拖着脚走；（笨拙或尴尬地）把脚动来动去；坐立不安；洗（牌）网络随机播放；搅乱；混合

    将序例 x 中的数据顺序打乱。

    可选参数 random 是一个函数返回一个在 [0.0, 1.0)之间的随机浮点数；默认的函数是 random()。

    清洗一个不可变序例，返回一个新的清洗后的例表，使用 sample(x, k=len(x)) 替代。

    注意即使是小的 len(x), x 的总排列数可以比大多数随机数发生器的周期长得多。这意味着长序列的大多数排列永远不会生成。例如，一个长度为2080的序列是在 Mersenne Twister 随机数生成器周期内最大的序列。

#### random.sample(population, k)

    返回一个元素是 population 里的 k 长度的独立例表。原例表不改变。结果列表在选择顺序中，以便所有子片也都是有效的随机样本。这使得抽奖赢家(样本)被划分为大奖和第二名获奖者(子片)。

    population 的成员不必是唯一的。如果 population 包含重复元素，那么每个事件都是样本中可能的选择。

    选择一个样本从一个整数范围内时，使用 range() 对象作为一个参数。这是非常快和高效的，使用方法如：sample(range(100000000),k=60)。

    如果样本的大小大于 population的大小，会报一个 ValueError 的错。

    