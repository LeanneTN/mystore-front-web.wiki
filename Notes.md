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
      new MiniCssExtractPlugin()
  ],
```
