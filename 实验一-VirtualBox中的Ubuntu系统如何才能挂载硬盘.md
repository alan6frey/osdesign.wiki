使用的Ubuntu系统的版本为16.04 LTS

VirtualBox版本为6.0.6

以下是具体步骤：

1.安装Guest Additions功能，中文名叫作安装增强功能，这个选项就在最上方的设备栏中

2.到VirtualBox的官网下载扩展包(Oracle VM VirtualBox Extension Pack)，具体的官网地址是：https://www.virtualbox.org/wiki/Downloads，
注意在选择扩展包的版本时一定要和当前VirtualBox的版本匹配，否则扩展包是无法安装上的，如我的VirtualBox版本是6.0.6,那么扩展包的版本也应该是6.0.6，旧版本的扩展包在VirtualBox older builds中，下载完成后我的扩展包的名字是：Oracle_VM_VirtualBox_Extension_Pack-6.0.6.vbox-extpack，双击它进行安装（前提是你已经安装过了VirtualBox软件，否则双击它是没用的），在安装过程中，对话框一直点同意或是就可以了。

3.安装完扩展包后，打开终端，尝试运行命令：sudo adduser your_user_name vboxusers，其中your_user_name 是你当前登录用户的用户名，你要根据实际情况更改。如果提示说vboxusers这个组不存在，你需要运行另一条命令：sudo adduser $USERNAME vboxusers来添加用户组，其中USERNAME是你当前登录用户的用户名，然后你再运行步骤3最开始的那条命令，你就会发现问题解决了！

4.重启宿主机

5.重启后，先插上U盘，再启动虚拟机，点击此虚拟机的VirtualBox菜单：设备→分配USB设备，在列出的USB设备列表中找到你的U盘名字，点击。然后虚拟机里应该就会出现找到新硬件的提示了(这步我不知道有没有用：设备→USB→USB设置→添加是你USB名称的USB筛选器(利用最右侧第二个蓝按钮))。如若不行，原因应该是USB控制器的版本选择不对，以我为例，我的U盘的名字是：Kingston DataTraveler 3.0，所以应选择3.0的控制器，而之前我选择的是2.0的，所以无法挂载U盘，这时需要在VirtualBox的设置中的“USB设备”设置里，将“启用USB3.0（xHCI）控制器”选中，如下图所示，再重启虚拟机，这时再重复步骤5的第一句话，done!
![USB控制器设置](https://github.com/alan6frey/osdesign/blob/master/images/exp11.png)

参考链接：https://www.cnblogs.com/ppneo/p/5798330.html

https://a280606790.iteye.com/blog/1049813
