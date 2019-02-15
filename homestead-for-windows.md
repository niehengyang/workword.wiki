# Git Bash

> 在windows内使用linux命令

* 下载地址

https://git-for-windows.github.io/

**复制链接，用迅雷下载，速度就会快很多了**

* 安装

勾选创建桌面快捷方式外，其他的一律默认

* 使用

打开gitbash，然后就可以用linux命令来操作windows


# Vagrant

> Vagrant 是一个管理虚拟机环境的包，可以简化系统搭建和配置的流程，可以快速的完成搭建进入开发。

* 想要了解更多

官网： https://www.vagrantup.com/intro/index.html

* 下载

https://www.vagrantup.com/downloads.html

请根据系统选择 32位或 64位 ，点击下载

**用迅雷下载会不成功，直接点击下载就可以了**

* 安装

一直下一步就可以

安装完成后会提示重启电脑，先选稍后重启



# VitrualBox

> 虚拟机环境，和wmware一样，但个头小很多

* 下载

https://www.virtualbox.org/wiki/Downloads

选择windows host

**复制链接，使用迅雷下载，速度比较快**

* 安装

一直下一步，安装即可


**安装完 VitrualBox 后重启电脑**


# HomeStead

> homestead 是集成了Laravel所需运行环境的虚拟机镜像


## Homestead 安装有两种方式

1. 执行命令

    打开gitbash ， 敲入以下命令
    ``` shell
     vagrant box add laravel/homestead
    ```
    然后会让你选择使用的虚拟机环境，我们使用的是vitrualbox，然后就是等待
    
    **当然，因为有GFW的存在，这个等待会及其漫长，甚至直接就是无法连接，所以可以使用第二种方式来安装**
    
2. 下载homestead包安装

    * 下载地址
    
     https://atlas.hashicorp.com/laravel/boxes/homestead/versions/2.1.0/providers/virtualbox.box
     
    复制到迅雷中下载,下载是及其缓慢的。
    
    **我会放一个到公司内网供大家下载**。
    
    * 更改文件名
    
    将下载到的文件更改为homestead.box
    
    * 载入到vagrant中
    
    打开gitbash执行以下命令
    
    ```
    vagrant box add laravel/homestead file:///c:/Users/Administrator/Documents/homestead.box
    ```
    
    **file:///之后是homestead.box 所在的路径**
     
3. 配置

    完成后，你会发现自己的用户文件夹里多出了一个.vagrant.d的文件夹（C:\Users\MyUserName.vagrant.d）。

    **注意 ： MyUserName对应的是你的用户名**

    * 进入目录C:\Users\MyUserName\.vagrant.d\boxes\laravel-VAGRANTSLASH-homestead
    
    在目录内新建一个文件，命名为metadata_url，在文件内加入以下内容
    
    ```
    https://atlas.hashicorp.com/laravel/homestead
    ```
    
    不能留任何空白行和空格，保存。
    
# 配置HomeStead

1. 克隆homestead配置信息

    打开gitbash, 执行以下命令
 
     ```bash
      git clone https://github.com/laravel/homestead.git ~/Homestead
     ```

2. 进入下载目录，生成Homestead.yaml

    在gitbash中执行以下命令
    
    ```bash
    #进入目录
    cd ~/Homestead
    
    #初始化homstead
    
    bash init.sh
    
    ```
    
    完成后，在~/Homestead目录中会多出一个Homestead.yaml的文件，该文件就是Homestead的主机配置文件。
    
3. 生成SSH密钥

> 为了方便你登入你的虚拟机系统

在 ~/Homestead 目录内执行以下命令

 ```bash
 ssh-keygen -t rsa
 ```
 遇到需要填入信息的地方，直接回车
 
 完成后，我们会在用户根目录下看到一个.ssh文件夹
 ```
 id_rsa.pub
 id_rsa
 ```



# homestead.yaml中的配置

* 目录映射

```yaml

folders:
    - map: ~/Code
      to: /home/vagrant/Code

```

~/Code 代表的是本地的开发目录， 可以更改~/Code 为你的开发目录，示例中的~/Code/是C盘/用户/{你的用户名} 目录下的 Code ,需要你自己创建。

这个目录会与虚拟机同步，也就是说你在你windows下修改的信息都会同步到虚拟机的/home/vagrant/Code目录下

* 创建站点

```yaml

sites:
    - map: homestead.app
      to: /home/vagrant/Code/Homestead/public
    - map: mbms.com
      to: /home/vagrant/Code/mbms/public

```

在这里可以增加站点，map是域名，to是域名指向的目录，完成配置后，homestead会自动在你的虚拟机Nginx中增加虚拟主机配置

* 配置hosts

```yaml
ip: "192.168.10.10"
```

Homestead.yaml中的IP配置就是你虚拟主机的IP地址，只需要在hosts中增加ip和域名映射就可以在你windows中访问

如 192.168.10.10 homestead.app , 这样用homestead.app就可以访问到你配置的站点上


# 运行Homestead

进入到~/Homestead 目录，执行以下命令

```bash

vagrant up

```

**会遇到的问题**

Timed out while waiting for the machine to boot.

解决方法

1） 修改BIOS，CPU设置里，Virtualization 设置为true，保存，重启即可

**联想的台式机可能会有这个问题，注意**


# 使用

## ssh 接入虚拟机

在 ~/Homestead 目录下执行下面的命令

```
vagrant ssh 
```

## 更改虚拟主机配置后生效

在 ~/Homestead 目录下执行下面的命令

```
vagrant provision
```


# 问题总结

* cnpm 无法运行，提示软连接错误

打开gitbash时候用右键，然后管理员身份打开，然后在打开的gitbash中vagrant up ， 就可以了





# 总结

1. 你已经拥有了一个可以运行laravel所需的虚拟机环境，这个环境与我们的实际运行环境是一致的。
2. 你在你的PC上就可以完成项目开发所需的绝大部分东西
3. Linux是必须的一课，无论是前端工程师（node,webpack,vue),这些都需要Linux环境，还有PHP的composer
4. 后续有说明如何安装composer、nodejs等环境，并且如何完成开发流