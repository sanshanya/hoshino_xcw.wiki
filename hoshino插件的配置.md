# 插件开关的方法
一般情况下,hoshino开关某插件只需要去`__bot__.py`中的`MODULES_ON`列表去注释或取消注释某模块  


这是一个实操例子.  


A想关掉涩图插件,于是他去`C:\XCW\hoshino\hoshino\config`找到了`__bot__.py`,他利用notepad++打开,然后在48行找到了`'shebot_old',`并在前面加了个`#`后保存,再重启hoshino,发现涩图插件被成功关闭了  
B想关掉涩图插件,于是他去`C:\XCW\hoshino\hoshino\config`找到了`__bot__.py`,他利用notepad++打开,然后在48行找到了`'shebot_old',`并前面的`#`删除,再重启hoshino,发现涩图插件被成功开启了  

***

# 插件的默认添加方法
一般情况下,把相应的模块的文件放入`C:\XCW\hoshino\hoshino\modules`,然后再在`__bot__.py`的`MODULES_ON`列表中添加一行'XXX',XXX为模块文件的名字.  

但事实上很多模块是比较特殊的,特殊的模块一般会有相应的`readme.txt`或`readme.md`放置在模块文件中,按照说明去做即可  


***
# 部分插件的配置方法  
**前情提要**:在xcw.rar的`__bot__.py`中,可以看到很多模块是被注释的,其中大部分模块被注释的原因是需要对模块进行再配置才能启用,配置方法被放在了对应的模块文件中,请阅读并配置后再开启,下面我会对其中一些模块的配置进行说明.

### shebot_old
1.修改`shebot_old/setu` 下`config.py`文件，设置r18/非r18/搜索的图存放文件夹。必须在框架文件夹下新建路径 例如`C:/XCW/miraiGO/data/images/r18_setu`,注意image后只能有一层目录----**使用releases中的文件为基础搭建的可无视第一点**  
2.打开`shebot/setu/api.py` ，get_setu函数中找到apikey，修改为自己的apikey，申请网址为`https://api.lolicon.app`,请按网址说明去申请key  



### shebot
**注意:**本插件与`pcrdescguess`(猜人物)不兼容,请谨慎开启.  
未完待续...  


### acggov
API_KEY 申请地址`https://www.acg-gov.com/account  ` 
填入setu_acggov的`config.py`  





