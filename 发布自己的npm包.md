# 一.依赖
（1） 安装nodejs  
（2）npm网站上注册一个账号，这个账号之后会用到。 

npm网站地址：https://www.npmjs.com/

npm网站注册地址：https://www.npmjs.com/signup

# 二.环境配置  
（1）登录npm    
输入以下命令，会提示输入用户名、密码、邮箱，这些都是注册时填写过的：  
`npm login`

（2）下载基础配置文件  
输入以下命令，会提示配置包的相关信息，名称版本等等，都是包的基本配置信息（一般只用填写包名字，版本，入口文件，作者）：  
`npm init`

# 三.创建包  
（1） 著代码  
在你的入口文件中写上代码保存。  
（2）包发布  
退出当前文件夹，开始命令行发布包，命令如下：  
`npm publish 你的包名`
  
# 四.撤销发布  
接下来说明一下怎么撤销自己发布的版本：
删除要用force强制删除。超过24小时就不能删除了。自己把握好时间。  
`npm --force unpublish 包名称`

# 五.包升级
更改包下的package.js中版本号然后重新发布就可以了。  
# 六.可能遇到的问题  
（1）no_perms Private mode enable, only admin can publish this module  
**错误输出**：  
`npm ERR! publish Failed PUT 403`  
`npm ERR! code E403`  
`npm ERR! no_perms Private mode enable, only admin can publish this module:`  

**出现原因**：使用的是淘宝源cnpm,登陆到的是cnpm  
**解决方法**：切换到npmjs的网址，代码如下：  
`npm config set registry http://registry.npmjs.org/`

（2）You do not have permission to publish "npmtest". Are you logged in as the correct user?   
**错误输出**： 
`npm ERR! publish Failed PUT 403`  
`npm ERR! code E403`  
`npm ERR! You do not have permission to publish "npmtest". Are you logged in as the correct user?`  
**出现原因**：  所要publish的包的name和npmjs网上已经发布的包的名字重复，所以收你没有权限发布这个名字的包。（简单解释就是你想要的名字被别人抢先注册了）  
**解决方法**：  找到package.json文件，把name的值换掉。如果还出现上述错误就是还是重名的，继续换！

（3） You should bug the author to publish it (or use the name yourself!)  
**错误输出**：   
`npm ERR! 404`  
`npm ERR! 404 Note that you can also install from a`  
`npm ERR! 404 tarball, folder, http url, or git url.`  
**出现原因**：未登录到npm  
**解决方法**：`npm login`
