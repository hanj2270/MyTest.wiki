# Linux虚拟机安装


---
一、准备工作

1.下载[virtual box](http://rj.baidu.com/soft/detail/15321.html?ald)

2.到debain官网下载debain的镜像[debian 8](https://www.debian.org/distrib/)

二、安装镜像

l.新建一个文件夹，用于存放虚拟硬盘，如D:\virtualOS\debain

2.在virtual box中点击新建，按照向导步骤创建虚拟机，其中内存配置为1G，硬盘配置选择不设置硬盘。

3.选择刚创建的虚拟机Debian_8，点击右侧的存储，打开设置页面，点击控制器标签右侧的添加按钮，选择创建新的虚拟盘。硬盘属性使用默认设置，配置硬盘的大小和名称，并把路径放在最初新建的文件夹。

4.点击控制器ide，打开属性栏。点击分配光驱右侧的按钮，选择一个虚拟光盘文件，指定debain的iso镜像所在路径。

5.选择刚才创建的虚拟机Debian_8，点击启动按钮.进入linux安装界面，选择第二项Graphical install，即用图形界面安装，然后敲回车键。

6.安装完成后进行分区，选择primary和beginning，采用ext4文件系统。分别把两个分区的mount point设置为/root和/home。

7.分区完成后选择Finish partitioning and write changes to disk，点击continue。开始自动进行安装。

参考资料：[在virtual Box中安装debian](http://www.th7.cn/system/lin/201309/45121.shtml)


三、安装jdk

1.安装virtual box增强功能

crtl+alt+F1进入命令行（startx命令可以从命令行进入图形界面）

```
sudo apt-get install dkms build-essential Linux-headers-$(uname -r)
sudo mount /dev/cdrom /mnt
sudo /mnt/VBoxLinuxAdditions.run
```

2.在windows中新建一个文件夹作为共享文件夹，右击状态栏上共享文件夹图标或菜单栏“设备-共享文件夹”，打开共享文件夹设置。选择之前本机设置的共享文件夹，勾选固定分配，不勾选自动挂载。

```
$ mount -t vboxsf share /mnt/share/
//如需设置自动挂载，重启虚拟机系统共享仍在。
//可以在/etc/fstab中编辑
$ vim /etc/fstab
在最后一行增加 share /mnt/share vboxsf rw,gid=110,uid=1100,auto 0 0
：wq保存并退出
```

3.把linux版的jdk拷入共享文件夹，然后在虚拟机种建立java的存放路径（以usr/java为例）

```
mv jdk...tar.gz /usr/java
tar -zxvf jdk...tar.gz
//之后进入/etc/profile.d中新建一个文件
touch java.sh
vim java.sh
添加以下内容
export JAVA_HOME=/usr/local/jdk1.7.0_71
export CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar
export PATH=$JAVA_HOME/bin:$PATH

source java.sh  //让环境变量立刻生效
java -version   //检验jdk是否安装成功

```
参考资料：[linux安装jdk](http://blog.sina.com.cn/s/blog_6eba443801018c6v.html)
四、安装GCC编译环境\ssh\mysql

```
apt-get install gcc
apt-get install ssh
apt-get install mysql-server mysql-client
```
五、常用命令
```
-vi 打开编辑器模式，再输入：q可以退出
待续

```





