Hogan是在程序中使用到的页面动态渲染方法。

## intro
Hogan是一个经典的js第三方组件，用于实现页面上的动态渲染，使用的是现在被较为广泛采用的mustache语法。

如今广泛使用的VUE，React和Angular等框架的底层都有hogan的存在，VUE所使用的页面渲染是原生的Hogan

## 使用demo
在js页面中
```
let htmlTemplate = '<h1>{{test}}</h1>'

let data = {test : 'abc'}

let template = Hogan.compile(htmlTemplate)

let result = template.render(data);

$('#aaa').html(result)
```js

在对应的html页面中
```
<div id="aaa"></div>
```html

