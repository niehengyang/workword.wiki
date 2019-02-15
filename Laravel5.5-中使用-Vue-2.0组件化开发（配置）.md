### 1. 在根目录下修改 package.json, 可在 devDependencies 下配置你所需的所有依赖。我的配置如下：  

`{`  
  `"private": true,`  
  `"scripts": {`  
    `"prod": "gulp --production",`  
    `"dev": "gulp watch"`  
  `},`  
  `"devDependencies": {`  
    `"bootstrap-sass": "^3.3.7",`  
    `"gulp": "^3.9.1",`  
    `"jquery": "^3.1.0",`  
    `"laravel-elixir": "^6.0.0-9",`  
    `"laravel-elixir-vue": "^0.1.4",`  
    `"laravel-elixir-webpack-official": "^1.0.2",`  
    `"laravel-elixir-browsersync-official": "^1.0.0",`  
    `"babel-helper-vue-jsx-merge-props": "^2.0.2",`
    `"babel-plugin-syntax-jsx": "^6.18.0",`
    `"babel-plugin-transform-vue-jsx": "^3.5.0",`
    `"babel-preset-es2015": "^6.24.1",`
    `"lodash": "^4.14.0",`    
    `"vue": "^2.0.0-rc.2",`    
    `"vue-resource": "^0.9.3",`  
    `"element-ui": "^2.1.0" ,` 
    `"vue-router": "^2.7.0"`    
  `}`  
`}`  

### 2. 安装配置的依赖，在根目录下，运行：  
`sudo composer install`  
`npm install`  

### 3.后端`Laravel`的工作  

首先在`resources/views`路径下面新建一个`admin.blade.php`模板文件，作为后台管理模块的入口页面，  
然后在后端路由文件`web.php`中加入  

`Route::view('/admin',admin)`;  
这样在浏览器中输入 项目域名/admin就可以导航到`admin.blade.php` 入口文件了。  

`admin.blade.php`文件是这样的  

`<!DOCTYPE html>`  
 `<html lang="en">`  
 `<head>`  
   `<meta charset="UTF-8">`  
   `<meta name="viewport"`  
    `content="width=device-width, user-scalable=no, initial-scale=1.0, maximum-scale=1.0, minimum-scale=1.0">`  
    `<meta http-equiv="X-UA-Compatible" content="ie=edge">`  
    `<meta name="csrf-token" content="{{csrf_token()}}">`  
     `<title>博客系统管理后台</title>`  
     `<link rel="stylesheet" href="{{mix('css/admin.css')}}">` 
 `</head>`  
 `<body>`  
 `<div id="app"></div>`  
 `<script src="{{mix('js/manifest.js')}}"></script>`  
 `<script src="{{mix('js/vendor.js')}}"></script>`  
 `<script src="{{mix('js/admin.js')}}"></script>`  
 `</body>`  
 `</html>`  

### 4. 在 js 文件夹下创建 App.vue 文件

`App.vue`：  

`<template>`  
  `<div id="app">`  
    `<router-view></router-view>`  
  `</div>`  
`</template>`  

### 5.前端的工作  

项目根目录下`webpack.mix.js`文件中加入  

`mix.js('resources/assets/js/admin/admin.js','public/js')`  
    `.extract(['vue','axios','element-ui'])`  
    `.sass('resources/assets/sass/admin.scss', 'public/css');`  
即指定编译好的`admin.js`文件放在`public/js`目录下，编译好的`admin.scss`文件放在`public/css`目录下，供在html文件中引入。  

前端`VueJS`的代码都在`resources/assets/js`目录下，创建一个`admin`目录，后台管理模块的前端代码都写在这里，`admin `   
下面的admin.js文件是编译入口文件，如下：  

`require('../bootstrap');`  
`window.Vue = require('vue')` //引入Vue  

`import VueRouter from 'vue-router'` //引入vue-router   
`Vue.use(VueRouter)` //使用vue-router  
`import ElementUI from 'element-ui'` //引入element-ui  
`import 'element-ui/lib/theme-chalk/index.css'` //引入element-ui样式文件  
`Vue.use(ElementUI)` // 使用element-ui  

`import App from './App.vue'` // 引入App最外层页面组件  
`import HelloAdmin from './components/hello.vue'` //引入hello组件  

`const router = new VueRouter({` // 定义VueRouter路由对象  
    `mode: 'hash',` // 前端路由模式为/#/  
    `routes: [`  // 定义前端路由  
        `{`  
            `path: '/helloadmin'`,  
            `component: HelloAdmin`  
        `}`  
    `]`  
`})`  

`new Vue(Vue.util.extend({router}, App)).$mount('#app')` // 使用前面定义好的前端路由，以App.vue作为最外层的Vue组件，启动Vue编 
 译，并把输出挂在到id为app的DOM元素上  

### 6.编译、启动项目  

在项目根目录下执行  

`sudo npm run watch-poll`  
编译项目，`watch-poll`参数的意思是检测到项目代码的变化自动重新编译，可以节省时间。  

然后访问 域名/admin/#/`helloadmin`即可看到前端`App.vue`最外层组件及`hello.vue`组件的内容。  
