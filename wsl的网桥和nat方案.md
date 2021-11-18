## 1 名词 ##

**WSL**：windows subsystem for linux

**WSL linux**: 在本文中指运行在wsl中的linux系统，即ubuntu 18.04

**host win**：win 10

**WSL网卡**：win10 中的虚拟网卡


## 2 默认方案（NAT） ##

WSL linux和host win10的网络方式默认是NAT的方案，所谓NAT（Network Address Translation），其实就是最常见的组网方案，公司和家里的路由器和局域网内的PC，平板，手机就是采用NAT方式，网内机器通过路由器访问外部网络，而默认网内机器是不能向外网做服务的，除非有显式的端口暴露和转发。

对应到WSL上，win 10有个WSL的虚拟网卡，他就是和WSL linux通讯用的，此时win10 扮演路由器的角色，而WSL linux就是内网机器。所以wsl的服务就需要端口转发出去，外网才能使用。比如我们用到的ide下装和调试端口，61499，91498，以及java入库服务8086等等。

对应到代码上，也就下边两行，

```
netsh interface portproxy show all
netsh interface portproxy add v4tov4 listenport=61499 connectaddress=ubuntu1804.wsl connectport=61499 listenaddress=* protocol=tcp
```

青州的WSL linux网络情况如下（注意hrg.mshome.net，后边解释）。

<img width="413" alt="1635731399867_E6D6E496-FCC3-4893-92F0-678A71DF2EC1" src="https://user-images.githubusercontent.com/1047435/139612699-7519698e-c3cb-4931-ac76-216306ec2d19.png">

而微软在处理WSL的网络时，有个很吊诡的现象，就是wsl 网卡和wsl linux的网卡的ip在每次关闭再打开wsl之后，会发生变化。这是我们使用NAT网络的第一个**挑战**。

另外，微软其实对wsl的网络做了一些方便的措施：

1. localhost:port是会访问wsl linux的服务

所以如果fbn能够支持域名解析的话，其实端口映射也不用强制做了，在host win上完全可以调试forte。（但是调试工程师的笔记本还是不能调试，不方便）

2. 在wsl linux中， 开启自动配置nameserver以及保留默认的ip和网关的情况下（/etc/wsl.conf），hostname.mshome.net和hostname.local是两个特殊的ip（hostname是win 10的hostname）

分两种情形，win 10 home的情况下，hostname.mshome.net和hostname.local指向同一个地址，就是win host的wsl网卡地址，而win 10 pro的情况，hostname.mshome.net指向win 10 host 的default switch hyper V网卡，而hostname.local依旧。

另外，我们加了go-wsl-host服务之后，host win的hosts中会增加ubuntu1804.wsl的主机名，指向wsl linux的ip。

那么以上措施之后，我们基本上可以使用wsl linux和host win的网络一起完成apc的部署和调试工作。但是第二个**挑战**来了，就是当开发出[opcdata_batch_save](https://github.com/hrg-hgzy/opcdata_batch_save.git) 之后，我们发现，netsh+iphlpsrv搭配wsl NAT网络的性能完全不够用，大约只能支撑每两秒50个http请求的转发，而该问题对于opcdata_batch_save来讲，是不能忍受的，要么修改opcdata_batch_save的架构，将每秒128个请求合并为一个请求，或者修改网络架构来解决。而我决定尝试修改一下网络架构，毕竟NAT方案其实对于APC应用来讲，是不方便的。每每新加一个网络服务，比如forte，都要增加端口映射，麻烦。


## 3 网桥方案（最终方案） ##

我找到了以下项目，[hrg-hgzy/WSL2-Network-Fix](https://github.com/hrg-hgzy/WSL2-Network-Fix.git) 开头的一句话还是说到我心里去了。

”How to run WSL2 and Hyper-V VMs as if your Linux was normal VM, with own ip address: no redirects needed. no special software. As it should have been from the start. or As if MS decided not to overwrite your config every single reboot.“

抛开技术细节，这个方案最终的网络拓扑呈现就是wsl linux拥有自己的ip，和host win在同样一个网络上，可以直接以网络服务的形式接受外部的请求（不需要安装任何的外部转发程序）。

具体要做的事情如下：


1 将win 10 家庭版升级为pro，以前也想过这个事情，当时只是单纯觉得home这个版本，有点不像生产环境能用的OS，果然，我们还是找到充分的理由升级了。以下是淘宝12块钱的key

```
==

您好！订单2063397736759553852
升级密钥：X8JHN-R78PQ-Y2J23-RCPRQ-Y4G6T,激活密钥：TQJN6-P874X-MRR96-3FWBF-VMGVD
升级和激活步骤（win10家庭/企业/教育版均可升级到专业版）：
1.升级：去【开始——设置——更新和安全——激活】，点击更改产品密钥，复制【升级密钥】粘贴进去，点激活升级，如果提示错误就去更新界面点【检查更新】，然后重启电脑
2.激活：成功升级到专业版后使用【激活密钥】激活（还是去【开始——设置——更新和安全——激活——更改产品密钥】）
请确保网络畅通，解决不了请及时联系客服

如果以上步骤不成功的话，就让windows尝试一下更新，更新几个包之后，应该就可以升级到pro了。
==
```
我本身的home已经激活，那个激活密钥就没有用。看个人基础win10的情况吧。


2. [hyper-v-requirements](https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/reference/hyper-v-requirements)
长话短说，win+r 
```
rundll32.exe shell32.dll,Control_RunDLL appwiz.cpl,,2
```
就是"启用或者关闭windows功能"。打开hyper V相关的两个选项。

![image](https://user-images.githubusercontent.com/1047435/139628432-66ac3d34-c0f5-4fbf-99fc-fcdeae92be21.png)

3. 将[hrg-hgzy/WSL2-Network-Fix](https://github.com/hrg-hgzy/WSL2-Network-Fix.git)中的start.bat添加至计划任务，具体办法见 [计划任务](https://github.com/hrg-hgzy/apc-wiki/blob/main/%E9%83%A8%E7%BD%B2/%E4%BD%BF%E7%94%A8%E4%BB%BB%E5%8A%A1%E8%AE%A1%E5%88%92%E7%A8%8B%E5%BA%8F%E5%90%AF%E5%8A%A84pic.md)，另外，就是加一个30s的延迟，另外，确保start.bat中指向了实际的resetWindowsNet.ps1。
![image](https://user-images.githubusercontent.com/1047435/139631216-cb204561-1b88-49fc-9c66-124ea1c1c8d9.png)


5. 将configureWSL2Net.sh放入wsl linux中，修改resetWindowsNet.ps1参数，如下所示，配置wsl linux的ip和网关。

```powershell

$global:logPath = "C:\Startup\wsl2_boot.log"
#find the name from win+r "control.exe ncpa.cpl"
$global:cardname =  "e2"
$ip = "192.168.103.99/24"
$gw = "192.168.103.1"
$global:wslarguments =  "-u root /usr/local/hiit/configureWSL2Net.sh",$ip,$gw
```


我阅读了一下上边用到的脚本，其实核心就是一句
```
  Set-VMSwitch WSL -NetAdapterName $cardname
```
这一句的意思是，将wsl网卡和一个具体的网卡做连接，一般我们就选固网的网卡。然后wsl linux的bash脚本其实就是将wsl linux中的网卡设置IP和路由。此时wsl linux就拥有了自己的ip，以及以** 独立自主 ** 的身份加入了网络。



这些脚本执行完毕后，win10 pro的win+r 运行“control.exe ncpa.cpl”结果如下：

![image](https://user-images.githubusercontent.com/1047435/139645352-44b08913-72cb-4477-b67e-dfa415af3c6b.png)

其中红色的三个网卡组成了一个局域网，而该局域网另外一台主机就是wsl linux

* e2应该是交换机，因为他的协议栈几乎全部都去掉了，只留下了2个，
* 而此时”vEthernet（WSL）2“代替之前的e2访问网络，
* vEthernet（WSL）是个windows启动时自动设置的ip，原本是用于直接和wsl linux通讯，但在桥接模式下，也许没有用了，待验证 **todo**
* wsl linux

e2的协议栈如下图所示：

![image](https://user-images.githubusercontent.com/1047435/139645551-5e113f4f-a455-4127-a18e-13a4de9085fc.png)


拓扑如下图所示

![image](https://user-images.githubusercontent.com/1047435/139790734-ac880342-b828-42e8-9094-1d4892bd3657.png)


所有ps脚本中有两个网卡的地址需要设置，一个是wsl linux，一个是host win，以能够同时接入生产环境。



蓝色的vEthernet (Default Switch)是个windows启动自动设置的ip，貌似我们不使用他。


需要注意的是：因为设置了30秒启动延时，大概率你登录的时候，wsl网络设置还没生效。**稍等片刻**。。。。








 















