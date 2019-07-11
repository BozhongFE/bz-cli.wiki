## bz css [options]

合并压缩，根据当前项目下的 package.json.application.css[] 配置编译 `css`

```bash
bz less [options]
```

配置规范如下：
```json
{
  "name": "project name",
  ...
  "application": {
    "less": [
      {
        "from": [
          "css/header.css",
          "css/footer.css"
        ],
        "to": "css/common.css"
        "cssmin": true,
        "debug": true
      }
    ]
  }
}
```

### [options]

+ -w, --watch  
监听文件变化，内部监听 `./**/*.css`

### package.json

+ package.json.browserslist  
内置了 [`autoprefixer`](https://github.com/postcss/autoprefixer) 来处理浏览器前缀兼容问题，参数可以配置到这里

+ package.json.application {object}  
`bz-cli` 的配置项内容

+ package.json.application.css {array[object]}  
`css` 命令对应的配置项，详细请看下面

### package.json.application.css

+ css[].debug {boolean}  
`debug` 模式，默认值：`true`
ps: `application.debug` < `application.css[].debug`

+ css[].from {array[string]}  
`css` 的源文件，需为数组

+ css[].to {string}  
`css` 的目标文件

+ css[].concat {object}  
合并 `css` 的配置项，[`gulp-concat`](https://github.com/gulp-community/gulp-concat)

+ css[].cssmin {boolean}  
是否压缩 `css`，默认值：`false`

+ css[].cleanCSS {object}  
压缩 `css` 的配置项，[`clean-css`](https://github.com/jakubpawlowicz/clean-css)

+ css[].header {string}  
支持 `css` 头部注释自定义，[`gulp-header`](https://github.com/tracker1/gulp-header) 

+ css[].base64 {object}  
默认小图转 `base64` 的配置项，[`gulp-base64`](https://github.com/Wenqer/gulp-base64)