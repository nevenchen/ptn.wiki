# window做linux应用开发的难点   
有时候我们需要做go,python等开发。   
例如做go开发的时候，在window上你需要：    
1，写代码（使用goland）    
2，调试（goland）   
3, 构建linux可执行程序(windows安装linux虚拟机)   
4，打包docker镜像（linux虚拟机）   
过程异常复杂。   
   
go等和操作系统强相关的程序，在linux上开发更合适，windows上虽然可以有linux虚拟机,但是虚拟机里面运行goland，非常慢。   
所以需要搭建linux实体机开发环境。   
但是我们局域办公网内，linux一般不可以上网。我们有的是一台可以联网的笔记本。 
  
# 环境准备   
原材料：台式机（linux）,笔记本（windows）,网线一根。   
1、	保证笔记本通过“无线网络连接”可以正常上网。   
2、	将台式机通过网线和笔记本连接。   
3、	将笔记本的“本地连接”和“无线网络连接”的ipv4均设置为自动获取。   
4、	打开笔记本的“无线网络连接-属性-共享”，勾选“允许其他网络用户共享”，如下图   
5、	允许共享点击【确定】后，笔记本的“本地连接”的IP会自动变更为如下状态：    
【注：此文档中的每个地方的XXX在实际使用过程中都应是同一个值】   
IP地址为192.168.XXX.1   
子网掩码改为255.255.255.0   
其他项为空，如下图所示   
【注：若未自动变更则手动更改为以上设置】   
6、	然后修改台式机的IP地址为如下即可。   
IP地址为192.168.XXX.12   
子网掩码为255.255.255.0   
默认网关为192.168.XXX.1   
首选DNS为192.168.XXX.1   
上述配置源连接：https://www.cnblogs.com/surenliu/p/11282347.html   

# Linux网络配置   
上面的配置是支持两台windows, 当需要支持Linux的时候，linux需要做如下配置：   
1，关闭NetworkManager   
systemctl stop NetworkManager   
systemctl disable NetworkManager   
   
2, 配置dns   
vim /etc/resolv.conf   
添加：nameserver windows"本地网络”的IP   
   
3, 网络配置    
vi /etc/sysconfig/network-scripts/ifcfg-eno1      
`
BOOTPROTO=static   
IPADDR=x.x.x.x   
NETMASK=x.x.x.x   
GATEWAY=x.x.x.x   
NM_CONTROLLED=no // 取消NetworkManager管理服务      
ONBOOT=yes   
`   
systemctl restart network   

# 安装linux图形界面   
goland在linux下需要图形界面支持，很多linux都是最小化安装，没有图形界面，启动后会有如下异常：   
`Unable to detect fraphics environment`   
需要单独安装图形界面   
命令如下：   
yum -y groupinstall "Server with GUI"   
大概700多兆，安装完后，如果还是不行，执行：“show-installed”查看是否安装成功。   
@gnome-desktop   
        -caribou   
        -caribou-gtk2-module   
        -caribou-gtk3-module   
        -redhat-access-gui   
# 注意：  
## 图形界面安装   
goland需要在linux图形桌面执行，如果是命令终端，会抛出“Unable to detect fraphics environment”  
切换到图形界面的办法： startx  
切换到命名终端界面: Ctrl+Alt+F2   
## 代理机器重启后，linux服务器无法连接网络   
代理机器重启后，linux服务器无法连接网络，需要重新打开代理机器，重启进行一次网络共享操作。 

##错误：“Internet连接共享访问被启用时,出现了一个错误”   
* 在运行中输入services.msc   
* 重启“Internet Connection sharing”，注意，一定要是重启       