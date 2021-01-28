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


![](https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GKLrG7gnbHtOJibu3tCqGqqhGDiaWU6Nib6wmAA8hnOuEdZIrMgn84JxYJLjTBDwBSnCaQ6j0rjUdT9Q/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)


**数据纵向合并：**

`df=pd.contact([d1,d2,d3])`

`df`
![](https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GKLrG7gnbHtOJibu3tCqGqqhG4qVpVVTAvzOaWkmnb2naPjQylh2Gu72TlLkSibe4UYxG9keEa0kz8w/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

**数据横向合并：**
```h1=DataFrame({'语文':[93,80,85,76,58],'数学':[87,99,95,85,70],'英语':[80,85,97,65,88]},index=['韩梅梅','李雷','李华','王明','铁蛋'])
h1
h2=DataFrame({'篮球':[93,80,85,76],'舞蹈':[87,99,95,85]},index=['李花','王明','铁蛋','刘强'])
h2
```

```pd.merge(left=h1,right=h2,left.index=True,right.index=True,how='inner')```

>我们来详解一下merge的参数，left和rgiht分别对应着需要连接的左表和右表，这里语数外成绩表是左表，篮球、舞蹈成绩是右表。


left_index与right_index是当我们用索引（这两个表的名字在索引中）连接时指定的参数，设置为on表示用该表的索引作为连接的条件（或者说桥梁）。假设姓名是单独的一列值，且需要根据姓名进行匹配，那就需要用“left_on = '姓名',right_on = '姓名'”，我们可以分别指定左表的匹配列和右表的匹配列。


how是指定连接方式，这里用的inner，表示我们基于姓名索引来匹配，只返回两个表中共同（同时出现）姓名的数据。下面详解一下inner还涉及到的其他参数——left,right,outer。

![](https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GKLrG7gnbHtOJibu3tCqGqqhxuxCVgHcS43AfmjwC7jOCbIRGtpqKGibN5RoWDdMrKIBVJGlQykX1ug/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

>左连接（left）和右连接（right），我们可以直观理解为哪边的表是老大，谁是老大，就听谁的（所有行全部保持），先看左连接，左表h1原封不动，右边根据左表进行合并，如果存在相关的名字，就正常返回数据，如果不存在（韩梅梅、李雷），就返回空(NAN)值；右连接就是听右表的，左表有则返回无则为空。

![](https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GKLrG7gnbHtOJibu3tCqGqqhRzMbRxbvicNVvgYiaxsnglT3PVtibnpysaAw8ibzviaJ6tx2hgIWDP8oGSw/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

>外连接是两张表妥协的产物，我的数据全保留，你的也全保留，你有我无的就空着，你无我有的也空着。



**删除**

在一些场景，源数据的缺失（空值）对于分析来说是干扰项，需要系统的删除。上文我们合并后的df数据集就是有缺失数据的：

![](https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GKLrG7gnbHtOJibu3tCqGqqhJEUAVOIMjKvwQER8gHbmMIxeDeaqzJyC6hRkiamYpNr6KZ0XUVOjelQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

`df.dropna()`
![](https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GKLrG7gnbHtOJibu3tCqGqqh92VTj7ia146txbwYzUsjU1UseY6fPqv87pSuJkicYBQibwdg9bJVauTsA/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

dropna函数默认删除所有出现空值的行，即只要一行中任意一个字段为空，就会被删除。我们可以设置subset参数，例如dropna(subset = ['city'])，来指定当一行中的city字段为空时，才会被删除。



**去重**

![](https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GKLrG7gnbHtOJibu3tCqGqqha2fPbGsiczmZ7QhZU4hauT8goCnzxneF1o8Jfc7VqeUiawUia7XeGXbtg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

![](https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GKLrG7gnbHtOJibu3tCqGqqhybiaHuXk4QNP4YAmuM0x0iaBe07mU5AlIrVbOSljOjNoLcwUUaicGFqSQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

去重后的数据集一共15行。

`df.drop_duplicates(subset='流量级别')`
`df.drop_duplicates(subset=''流量级别，keep='last')`
![](https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GKLrG7gnbHtOJibu3tCqGqqhrjLiaaicvthBIAYicY9gcJfWTSINsyeia2P3dK3mzFGJdGXIxfBMofRAXg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

keep值等于last， 保留最后一行数据，不输入keep值时，系统会默认给keep赋值为first，就会保留第一行数据而删掉其他的。

按条件索引/筛选

df.loc[(df['访客数']>10000)&(df['流量级别']=='一级'),:]
![](https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GKLrG7gnbHtOJibu3tCqGqqhK47VeYsEUgpTr46zaUTQuTKZGUiajbEf5vIibITDu4caR2EhKHUtmGCg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

排序

很多情况下，我们都需要通过排序来观察数据规律，以及快速筛选出TOP N的数据项。对于案例数据，我们怎么样按交易金额进行排序并筛选出TOP3的渠道呢？

```sort_df=df.sort_values('支付金额'，ascending=False)
sort_df
```

![](https://mmbiz.qpic.cn/mmbiz_png/jGeK1U7D2GKLrG7gnbHtOJibu3tCqGqqhPvbaMozlDX8De08lNZ1QicWXL5pVkOvWEJaASo2fnOBkbTgPrCDSHibA/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

整个操作十分简单，sort_values函数，顾名思义是按照数值进行排序，首先要传入的参数是列参数，即我们根据哪一列的数值来进行排序，ascending参数决定了排序顺序，等于Flase则是从大到小的降序，设置为True则是升序。

分组和切分


