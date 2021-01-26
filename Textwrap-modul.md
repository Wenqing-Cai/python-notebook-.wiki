#Textwrap:
1. textwrap.warp() 

 `textwrap.warp(text,width=70,**kwrags)`

>用文本text包装单个段落，因此每行最多是width长度的字符。**返回一个输出行列表，不包含最终的换行**。如果包装的输出没有内容，则返回的列表为空。

```#-*- coding: utf-8 -*-
import textwrap
text = "Hello there, how are you this fine day?  I'm glad to hear it!"
result = textwrap.wrap(text,12)
print(result)
```

```(deeplearning) userdeMBP:pytorch user$ python test.py
['Hello there,', 'how are you', 'this fine', "day?  I'm", 'glad to hear', 'it!']
```

>从上面的结果可以看出来wrap的作用是将text封装成一段段长度小于12的段落。如果加上**下一个单词长度就超过width的话就不添加下一个单词，在这里不会将单词截断**


2.textwrap.fill()
`textwrap.fill(text,width=70,**kwargs)`
>将单个段落包装在文本text中，并返回包含已包装段落的单个字符串。fill()其实是下面的缩写：
"\n".join(textwrap.wrap(text, ...))
```
#-*- coding: utf-8 -*-
import textwrap
text = """\
This is a paragraph that already has
line breaks.  But some of its lines are much longer than the others,
so it needs to be wrapped.
Some lines are \ttabbed too.
What a mess!
"""
print('------------ after wrap------------')
wrap_result = textwrap.wrap(text, 45)
print(wrap_result)

fill_result = textwrap.fill(text, 45)
print('------------ after fill------------')
print(fill_result)

print('------------ compare --------------')
print('\n'.join(wrap_result) == fill_result)
```
输出结果：
```
(deeplearning) userdeMBP:pytorch user$ python test.py
------------ after wrap------------
['This is a paragraph that already has line', 'breaks.  But some of its lines are much', 'longer than the others, so it needs to be', 'wrapped. Some lines are  tabbed too. What a', 'mess!']
------------ after fill------------
This is a paragraph that already has line
breaks.  But some of its lines are much
longer than the others, so it needs to be
wrapped. Some lines are  tabbed too. What a
mess!
------------ compare --------------
True
```
3.textwrap.shorten()

`textwrap.shorten(text,width,**kwargs)`
>首先，文本中的空格被折叠(所有空格都被单个空格替换)。如果结果与宽度width相符，则返回。否则，从末尾删除足够多的单词，使剩余的单词加上占位符符合宽度:

```
>>> import textwrap
>>> textwrap.shorten("hello world!", width=12)
'hello world!'
>>> textwrap.shorten("hello world!", width=11)
'hello [...]'
>>> textwrap.shorten("hello world!", width=10, placeholder="...")
'hello...'
```

4. textwrap.dedent(text)

textwrap_example.py
```
sample_text = '''
    The textwrap module can be used to format text for output in
    situations where pretty-printing is desired.  It offers
    programmatic functionality similar to the paragraph wrapping
    or filling features found in many text editors.
    '''
```

```
import textwrap
from textwrap_example import sample_text

dedented_text = textwrap.dedent(sample_text)
print('Dedented:')
print(dedented_text)
```

输出结果：
```
python3 textwrap_dedent.py

Dedented:

The textwrap module can be used to format text for output in
situations where pretty-printing is desired.  It offers
programmatic functionality similar to the paragraph wrapping
or filling features found in many text editors.
```

>因为 ‘dedent’ 是 ‘indent’ 的反义词， 所以输出结果是一段删除了每一行中都存在的缩进空白的文字。如果某一行比其他行缩进的更多，多出的部分将不会被移除。(只删除公共空白行)

5. textwrap.indent()

`textwrap.indent(text,prefix,predicate=None)`

>用 indent() 函数在字符串每一行开头加入前缀文本。这个例子非常类似电子邮件回复中被引用的部分，使用 > 符号来做每行文字的前缀。

```
import textwrap
from textwrap_example import sample_text

dedented_text = textwrap.dedent(sample_text)
wrapped = textwrap.fill(dedented_text, width=50)
wrapped += '\n\nSecond paragraph after a blank line.'
final = textwrap.indent(wrapped, '> ')

print('Quoted block:\n')
print(final)
```

```
$ python3 textwrap_indent_predicate.py

Indent ' The textwrap module can be used to format text\n'?
Indent 'for output in situations where pretty-printing is\n'?
Indent 'desired.  It offers programmatic functionality\n'?
Indent 'similar to the paragraph wrapping or filling\n'?
Indent 'features found in many text editors.'?

Quoted block:

EVEN  The textwrap module can be used to format text
for output in situations where pretty-printing is
EVEN desired.  It offers programmatic functionality
EVEN similar to the paragraph wrapping or filling
EVEN features found in many text editors.

————————————————
原文作者：Python 技术论坛文档：《Python 3 标准库实例教程（）》
转自链接：https://learnku.com/docs/pymotw/textwrap-text-paragraph-formatting/3361
版权声明：翻译文档著作权归译者和 LearnKu 社区所有。转载请保留原文链接
```