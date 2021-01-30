datetime 是模块，内部包含datetime类。

导入datetime类时：from datetime import datetime 

1.调用当前时间：
now=datetime.now()
2.生成一个时间：
dt=datetime(2015,12,03,15,35,0)

timestamp(): datetime转换为timestamp
>timestamp = 0 = 1970-1-1 00:00:00 UTC+0:00

>timestamp = 0 = 1970-1-1 08:00:00 UTC+8:00
   
```
from datetime import datetime
dt=datetime(2015,4,12,12,20)
dt.timestamp()
```
timestamp 转换为 datetime
```
from  datetime import datetime
t = 1429417200.0
print(datetime.fromtimestamp(t))
```

str和 datetime之间的相互转换：
```
from datetime import datetime
cday=datetime.strptime('2015-6-1  18:19:59' ,'%Y,%m,%d %h:%m:%s')
```
```
from datetime import datetime
now=datetime.now()
print(now.strftime('%a %b %d %H:%M'))
```

datetime加减
```
from datetime import datetime
now=datetime.now()
now+timedelta(hours=10)
now+delta(days=2,hours=12)
```
本地时间转换为UTC时间
```
tz_utc_8=timezone(timedelta(hours=8))
now=datetime.now()
dt=now.replace(tzinfo=tz_utc_8)
```
时区转换
```
from datetime import datetime
utc_dt=datetime.utcnow().replace(tzinfo=timezone.utc)
print(utc_dt)
bj_dt=utc_dt.astimezone(timezone(timedelta(hours=8)))
print(bj_dt)
```