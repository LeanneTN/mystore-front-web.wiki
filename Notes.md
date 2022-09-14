# webpack的使用
## 提取公共模块的方法
公共模块是webpack的配置项控制的，当一个包被其它包多次引用之后，就会被提取到一个公共模块当中
```
optimization : {
        //get public module
        splitChunks:{
            cacheGroups : {
                commons : {
                    name : 'util', //chunk's name
                    chunks : 'all',
                    minChunks : 2, //if a package is invoked twice or more, it will be managed by util
                    minSize : 0
                }
            }
        }
    }
```

## webpack对css的加载
webpack不能直接识别css并引入js文件当中，需要使用一个css-loader来代替完成

安装css-loader: npm install --save-dev style-loader css-loader

然后在webpack.config.js文件下加入
```
module: {
        rules: [
            {
                // every file suffix by css will use style-loader and css-loader
                test: /\.css$/i,
                use: ['style-loader', 'css-loader'],
            }
        ]
    }
```
或者使用插件MiniCssExtractPlugin，在下载该插件之后，加入或更改如下代码
```
const MiniCssExtractPlugin = require("mini-css-extract-plugin");
  module: {
          rules: [
              {
                  // every file suffix by css will use style-loader and css-loader
                  test: /\.css$/i,
                  use: [MiniCssExtractPlugin.loader, 'css-loader'],
              }
          ]
      },
  plugins:[
      new MiniCssExtractPlugin({filename: 'css/[name].css'})
  ],
```

## webpack对html的管理
下载插件html-webpack-plugin并引入（与引入css的插件一样的方法）
```
new HtmlWebpackPlugin({
            template : './src/view/index.html',  //where the html pages storing
            filename : 'view/index.html',        //where to put the packed pages
            inject : true,                       //css and js will be injected into pages
            hash : true,                         //generate a hash code
            chunks : ['util', 'index']           //inject util into index
        })
```

##模块热替换
使用模块热替换功能作为热部署方法，需要安装webpack-dev-server

在webpack配置文件中加入
```devServer: {
        static : './dist'
    }
```

在package.json文件中加入
```
"start": "webpack serve --open"
```
使用npm run start启动服务器

使用html-loader插件可以用来加载项目中的html

## CSS reset
重设浏览器样式，在早期浏览器兼容性不太好时需要先重新设置浏览器的样式再重新添加自己的样式

这一操作相当于清除了之前浏览器中预设的样式，以便于自己在后面添加样式

## 图标方案
font awesome网站可以下载到很多图标且是免费的

里面包括了图标和字体等，下载方式为npm install awesome-font@4.7.0

更高的版本可能会导致使用CSS3样式的图标无法正确加载，需要使用其他加载器进行加载，在这里不做讨论