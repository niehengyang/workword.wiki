### 一、确定是不是真的是磁盘空间不足

输入命令：df –lh 查看磁盘信息

![](https://img-blog.csdn.net/20170804191909692?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvY2szMjA3/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)

### 二、如何定位最大文件目录

输入命令： cd / 进入根目录。

输入命令：du -h max-depth=1 寻找当前目录，哪个文件夹占用空间最大

或者使用du -sh ./* 去查看不同的文件夹下所有文件夹大小

![](https://img-blog.csdn.net/20170804191958067?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvY2szMjA3/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)

### 三、如何定位最大文件

输入命令：ls –lhs 将文件以从大到小顺序展现

![](https://img-blog.csdn.net/20170804192128475?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvY2szMjA3/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)

### 四、删除占用文件

删除命令 rm -rf 文件名；
假如文件占用着需要先杀掉占用进程 kill -9 进程号，然后再将文件删除；
再次输入命令：df –lh 这时候可能你会发现占用空间还是不变，别慌！

### 五、磁盘占用释放

输入命令：lsof | grep 删除的文件名； 或者lsof | grep deleted;
直接查看是否删除完的进程还在，kill -9 进程号 干掉即可，当然，重启系统也是可以的。

### 六、查看磁盘占用

df -lh  

![](https://img-blog.csdn.net/20170804192105740?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvY2szMjA3/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)

完美！