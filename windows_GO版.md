> ## 准备工作 
### **第一步**  
下载[Releases](https://github.com/sanshanya/hoshino_xcw/releases)里的  
basic.rar(环境包)  
xcw.rar(本体整合包)  
并解压后复制粘贴到你的服务器

***

### **第二步**  
安装环境包中的软件  
1. winrar-x64-590scp.exe(默认安装)  
2. VC_redist.x86.exe(默认安装)  
3. npp.7.8.6.Installer.exe(默认安装)  
4. Git-2.27.0-64-bit.exe(默认安装)  
5. ChromeSetup.exe(默认安装)  
6. python-3.8.3-amd64.exe(第一步要勾选add python 3.8 to path,其余默认即可)  
![Python安装要点](http://m1.027cgb.com/631148/%E5%9B%BE%E7%89%87/1111.png)  

**其余软件按自己需求安装...**  

***
### **第三步**  
将xcw包解压并放在C盘根目录,下面是目录结构示意图

```
C
└── xcw
      └── hoshino
      |        └── hoshino
      |                 └── config
      |                 ├── log          
      |                 └── ......         
      |
      ├── miraiGO
      ├── res
      ├── 装依赖
      └── ......
```


***

> ## 正式开始
***

### 修改ip(可选)
打开`notepad++`  **→**  点击`搜索`  **→**  点击`在文件中查找`  **→**  点击`文件查找`  **→**  输入查找目标`333.33.33.33`,目录选择到xcw,替换成你的公网ip,并保存  


***


### 配置cqhttp-go  
**第一步**  
在`C:\XCW\miraiGO`  
右键使用notepad++编辑`config.json`,如图:  
![2](http://m1.027cgb.com/631148/%E5%9B%BE%E7%89%87/2222.png)  

**以后默认采用这种方式编辑文件,不要直接使用记事本.**  

配置时参照我写的注释:  


**请不要复制粘贴**

`{`

​	`"uin": 0,	要进行配置的QQ号`

​	`"password": "",	QQ号密码`

​	`"encrypt_password": false,`

​	`"password_encrypted": "",`

​	`"enable_db": true,`

​	`"access_token": "",	可选，访问口令, 默认为空, 即不设置Token`

​	`"relogin": true,`

​	`"relogin_delay": 3,`

​	`"ignore_invalid_cqcode": false,`

​	`"force_fragmented": true,`

​	`"heartbeat_interval": 0,	心跳包发送间隔, 默认为 0毫秒,即是不发送`

​	`"http_config": {	 HTTP 相关配置`

​		`"enabled": true,	可选，是否启用HTTP API服务器, 默认为启用, 此项开始与否跟postUrl无关`

​		`"host": "0.0.0.0",	可选，HTTP API服务器监听地址, 默认为0.0.0.0`

​		`"port": 5700,	HTTP API服务器监听端口, 5700`

​		`"timeout": 0,`

​		`"post_urls": {}	可选，上报消息格式，string 为字符串格式，array 为数组格式, 默认为string`

​	`},`

​	`"ws_config": {	正向Websocket服务器`

​		`"enabled": true,	可选，是否启用正向Websocket服务器，默认不启用`

​		`"host": "0.0.0.0",	监听主机`

​		`"port": 6700	监听端口`

​	`},	可选，反向客户端服务`

​	`"ws_reverse_servers": [`

​		`{`

​			`"enabled": true,	可选，是否启用反向客户端，默认启用`

​			`"reverse_url": "ws://47.94.93.250:9222/ws",	反向Websocket路径`	

​			`"reverse_api_url": "ws://47.94.93.250:9222/api",	可选, 反向Websocket Api路径, 默认为reversePath`
​		

​			`"reverse_event_url": "ws://47.94.93.250:9222/event",	可选, 反向Websocket Event路径, 默认为reversePath`
​	

​			`"reverse_reconnect_interval": 3000	反向 WebSocket 客户端断线重连间隔，单位毫秒`

​		`}`

​	`],`

​	`"post_message_format": "string",	 可选，上报消息格式，string 为字符串格式，array 为数组格式, 默认为string`

​	`"debug": false,	Debug日志输出选项`

​	`"log_level": ""`

`}</u>`

这里是一个配置好了的例子(看不懂就直接照着改):  
![555](http://m1.027cgb.com/631148/%E5%9B%BE%E7%89%87/5555.png)  

配置好后保存即可   

***

**第二步**  
双击`go-cqhttp.exe`,按照指示完成账号登录,并关闭  

***
### 配置hoshino  
**第一步**  
来到`C:\XCW\装依赖`  
选择A号套餐  
先双击`升级pip.bat`,等待其自动关闭    
再双击`装依赖.bat`,等待其自动关闭  

***
**第二步**  
来到`C:\XCW\hoshino\hoshino\config`  
使用notepad++编辑`__bot__.py`,根据注释进行修改.  
首次使用hoshino请暂时只修改第13行  
![4](http://m1.027cgb.com/631148/%E5%9B%BE%E7%89%87/444.png)  
保存后关闭即可  

***
**第三步**
来到`C:\XCW\hoshino`双击`restart_hoshino.bat`  
来到`C:\XCW\miraiGO`双击`go-cqhttp.exe`  
**至此,你的bot就成功启动了,快向你的bot发一句"在?",确认吧!**

***
> # hoshino部分插件的配置  
https://github.com/sanshanya/hoshino_xcw/wiki/hoshino%E6%8F%92%E4%BB%B6%E7%9A%84%E9%85%8D%E7%BD%AE 

未完待续...



