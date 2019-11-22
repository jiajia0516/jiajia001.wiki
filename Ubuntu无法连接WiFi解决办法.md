`问题：安装好Ubuntu后发现不能连接WiFi（甚至没有WiFi的选项），只能连上有线网络`

`解决办法：`
`首先打开终端查看网卡驱动：`

`````
`lspci -v`
`````
`查看输出信息，找到Network / Wireless一栏 查看型号。`
`如果没有找到Network / Wireless一栏，那就是电脑没有无线网卡了。`
`https://img-blog.csdnimg.cn/20191117142916755.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3dlaXhpbl80Mzc5MzE4MQ==,size_16,color_FFFFFF,t_70`
`如图，这款电脑的无线网卡驱动型号是： RTL8821CE`
`那么你需要百度一下这款型号的网卡驱动在Ubuntu系统下如何开启就可以连上WiFi了。`
`在这里我提供以下无线网卡型号的驱动解决方法：`
 `**① RTL8821CE**`
 `Github地址：[https://github.com/jiajia0516/jiajia001/tree/master/rtl8821ce](https://github.com/jiajia0516/jiajia001/tree/master/rtl8821ce)`
`终端输入以下命令行，可以单独克隆RTL8821CE文件夹：`

````cpp`
`svn checkout  https://github.com/jiajia0516/jiajia001/trunk/rtl8821ce`
`````
`在rtl8821ce文件目录下终端输入：`

````cpp`
`make`
`sudo make install`
`sudo modprobe -a 8821ce`
`````
`重启电脑`
`方法链接：[https://blog.csdn.net/weixin_43793181/article/details/103206849](https://blog.csdn.net/weixin_43793181/article/details/103206849)`