**索引**

索引分为两种：

* 第一种是基于**位置（整数）**的索引，案例短平快，有个粗略的了解即可，实际中偶有用到，但它的应用范围不如第二种广泛。

* 第二种是基于**名称（标签）**的索引，这是要敲黑板练的重点，因为它将是我们后面进行数据清洗和分析的重要基石。

例子：

![](https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GIAYLQaAUnicZjyEic5KxVesuZCeTB8bibW402QF3H63bQHQ2ibKaj4lumO8VjLDAYJw7ibAxoJUu3yaBw/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

_**1.基于位置的索引（数字） **_

df.iloc[行索引，列索引]

例子：(行选取)

![](https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GIAYLQaAUnicZjyEic5KxVesukTl3GIEjxjB67VapI4bscNwSZmotVzsNI0N2mkkqovperSSdEibxxTg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

df.iloc[:13,:]

例子：(列选取)

df.iloc[:,[0,4]]
![]
(https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GIAYLQaAUnicZjyEic5KxVesubQFmvc1jR9VqMGCfGNK6aTsbtCr6uZvwLyD5QjAtrHfnD1VTO2J7aw/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

>如果我们要跨列选取，得先把位置参数构造成列表形式，这里就是[0,4]，如果是连续选取，则无需构造成列表，直接输入0:5（选取索引为0的列到索引为4的列）就好。

例子：(行列交叉选取)
df.iloc[13:18,0:4]
![]
(https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GIAYLQaAUnicZjyEic5KxVesuhfnYfkyySe6jTjsD20w4ShvhfVCpD6VXZU1fVH0hCR67nZE8LXZKzg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

2. 基于名称（标签）的索引 
例子：选择以及渠道的所有行
思路：这次我们不用一个个数位置了，要筛选流量渠道为"一级"的所有行，只需做一个判断，判断流量来源这一列，哪些值等于"一级"。
df['流量来源']=='一级'
![]
(https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GIAYLQaAUnicZjyEic5KxVesuMYts1333TRclnOqFu5vjUvERlsWKeMUINde8NdOU7gHO3XCKA3EibZQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

我们可以把这一列判断得到的值传入行参数位置，Pandas会默认返回结果为True的行（这里是索引从0到12的行），而丢掉结果为False的行，直接上例子：

df.loc[df['流量来源']=='一级',:]
![]
(https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GIAYLQaAUnicZjyEic5KxVesuTQu0VblWvnHqgRiajVWtljt5Wb69JiatzkEtv3ecyEvksBWBT7C6AFjQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)
