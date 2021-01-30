# re.findall():
在字符串中找到正则表达式所匹配的所有子串，并返回一个**列表**；如果没有找到匹配的，则返回**空列表**。

findall(patern, string, flags=0)
* pattern : 正则中的模式字符串。
* string : 要被查找替换的原始字符串。
* flags : 标志位，用于控制正则表达式的匹配方式，如：是否区分大小写，多行匹配等等。



re.findall() doesn't contain group() and groups(), because it returns a list.

在使用findall()方法时的“坑”：注意正则表达式中括号()的使用:
1. 在正则表达式中，当没有括号时进行正常匹配。
2. 当正则表达式中有一个括号时，其输出的内容就是括号匹配的内容而不是整个表达式所匹配得到的结果
3. 当正则表达式中有两个括号时，其输出的内容是一个list，其中包含两个tuple

Example 1：
    import re
     
     
    str1 = '2345  3456  4567  5678  6789'
    pattern_1 = re.compile('\w+\s+\w+') # \w 表示匹配包括下划线的任何单词字符，等价于[A-Za-z0-9_]
    print(pattern_1.findall(str1))
Example 2：
    import re
     
    str1 = '2345  3456  4567  5678  6789'
    pattern_1 = re.compile('(\w+)\s+\w+') # \w 表示匹配包括下划线的任何单词字符，等价于[A-Za-z0-9_]
    print(pattern_1.findall(str1))
Example 3：
    import re
     
    str1 = '2345  3456  4567  5678  6789'
    pattern_1 = re.compile('((\w+)\s+\w+)') # \w 表示匹配包括下划线的任何单词字符，等价于[A-Za-z0-9_]
    print(pattern_1.findall(str1))

Example 4：
    import re
    content = 'Hello 123456789 Word_This is just a test 666 Test'

    results = re.findall('\d+', content)    
    print(results)
    for result in results:
        print(result)

`re.research(pattern,string,flags=0)`

pattern: 匹配的正则表达式

string:传入的字符串

flags:标志位与、用于控制正则表达式的匹配方式

research 扫描整个字符串，并返回第一个成功的匹配

也需要用到group()
