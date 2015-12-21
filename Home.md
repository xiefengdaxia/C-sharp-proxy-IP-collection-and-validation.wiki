> Welcome to the C-sharp-proxy-IP-collection-and-validation wiki!
# 抓代理ip逻辑:
手动采集一些代理ip的网站的如下相关信息保存到sqlite数据库
1. gs.Url = "http://www.004388.com/ip/index_";//网址
1. gs.Url_plus = ".html";//网址后缀
1. gs.Xpath = "//td[@class='info_list']";//xpath，ip信息所在的xpath路径
1. gs.Start = 2;//起始页
1. gs.End = 544;//尾页
1. gs.TxtName = "438ip";//保存的txt名字
读取sqlite数据库的内容创建线程发起http请求获取html源码，使用解析利器HtmlAgilityPack根据xpath获取到ip地址和端口号
并且保存到各个txt文件
# 读取txt代码逻辑：
其实就是选择读取本地一个包含代理ip的txt文件，逐行筛选存到内存里面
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