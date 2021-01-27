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

![](https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GIAYLQaAUnicZjyEic5KxVesubQFmvc1jR9VqMGCfGNK6aTsbtCr6uZvwLyD5QjAtrHfnD1VTO2J7aw/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)
>如果我们要跨列选取，得先把位置参数构造成列表形式，这里就是[0,4]，如果是连续选取，则无需构造成列表，直接输入0:5（选取索引为0的列到索引为4的列）就好。

例子：(行列交叉选取)
df.iloc[13:18,0:4]

![](https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GIAYLQaAUnicZjyEic5KxVesuhfnYfkyySe6jTjsD20w4ShvhfVCpD6VXZU1fVH0hCR67nZE8LXZKzg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

2. 基于名称（标签）的索引 
例子：选择以及渠道的所有行
思路：这次我们不用一个个数位置了，要筛选流量渠道为"一级"的所有行，只需做一个判断，判断流量来源这一列，哪些值等于"一级"。
df['流量来源']=='一级'

![](https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GIAYLQaAUnicZjyEic5KxVesuMYts1333TRclnOqFu5vjUvERlsWKeMUINde8NdOU7gHO3XCKA3EibZQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

我们可以把这一列判断得到的值传入行参数位置，Pandas会默认返回结果为True的行（这里是索引从0到12的行），而丢掉结果为False的行，直接上例子：

df.loc[df['流量来源']=='一级',:]
![](https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GIAYLQaAUnicZjyEic5KxVesuTQu0VblWvnHqgRiajVWtljt5Wb69JiatzkEtv3ecyEvksBWBT7C6AFjQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

df.loc[:,['流量来源','客单价']]
![](https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GIAYLQaAUnicZjyEic5KxVesuKRDiaDySsu2bRpCvEV4icvcuURgoNS8nBxx8oDcpxVZZSPzPw2fwCAQw/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

df.loc[df['流量来源'].isin(['二级','三级'])，['流量来源','来源明细','访客数','支付转化率']]
![](https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GIAYLQaAUnicZjyEic5KxVesuWuOYD58u3miblllACHQjBBgWLhMibBTvt0cjMDzWQzVlbRuHDDQfsS4g/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

>此处插播一条isin函数的广告，这个函数能够帮助我们快速判断源数据中某一列（Series）的值是否等于列表中的值。拿案例来说，df['流量来源'].isin(['二级','三级'])，判断的是流量来源这一列的值，是否等于“二级”或者“三级”，如果等于（等于任意一个）就返回True，否则返回False。我们再把这个布尔型判断结果传入行参数，就能够很容易的得到流量来源等于二级或者三级的渠道。

![](https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GIAYLQaAUnicZjyEic5KxVesuc3xF5pXY1eESurouSjavgiaAFfOurh66sKibDFyYKS5DExOhCtwuwx6A/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)


例子：

对于流量渠道数据，我们真正应该关注的是优质渠道，假如这里我们定义访客数、转化率、客单价都高于平均值渠道是优质渠道，那怎么找到这些渠道呢？

思路：优质渠道，得同时满足访客、转化、客单高于平均值这三个条件，这是解题的关键。


![](https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GIAYLQaAUnicZjyEic5KxVesu9HtVDVSxO4ibObmmkPQ8whWRayTUQ42GX0VjTLrGPHicuFkiacVxHXOZQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

![](https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GIAYLQaAUnicZjyEic5KxVesuVswJ4PKDHTOBia965BUx0NntJicywCYpxL6pYkBXmqDNxnvozNmomtPg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)