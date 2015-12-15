Welcome to the C-sharp-proxy-IP-collection-and-validation wiki!
# 代码逻辑：
其实就是读取本地一个西祠代理的txt文件，逐行筛选存到内存里面
每一行的结构是ip:端口号
先把读取到的txt所有行筛选包存到一个队列queue
存了后，根据定义的maxthread变量的多少，比如50
就分50队列，创建50个线程
一个线程处理当前队列的ip:端口号去验证代理ip是否可用
# 验证逻辑：
自定义了一个类（ 队列结果），封装了下面的属性
* checkedcount--验证计数
* fail--验证失败数
* touming--有效透明代理ip数
* gaoni--有效高匿代理ip数
然后定义了一个返回结果数组 public static queueresult[] qr;
每个队列处理的结果存在qr[队列id]里面，【避免n个线程处理同一个变量】