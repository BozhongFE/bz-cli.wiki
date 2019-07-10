## bz less [options]

根据当前项目下的 package.json.application.less[] 配置编译 `less`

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
        "from": "less/style.less",
        "to": "css/style.css"
        "cssmin": true,
        "debug": true
      }
    ]
  }
}
```

### [options]

+ -w, --watch

监听文件变化，内部监听 `./**/*.less`

### package.json

+ package.json.browserslist

内置了 [`autoprefixer`](https://github.com/postcss/autoprefixer) 来处理浏览器前缀兼容问题，参数可以配置到这里

+ package.json.application {object}

`bz-cli` 的配置项内容

+ package.json.application.less {array[object]}

`less` 命令对应的配置项，详细请看下面

### package.json.application.less

+ less[].debug {boolean}

`debug` 模式，默认值：`true`
ps: `application.debug` < `application.less[].debug`

+ less[].from {string}

`less` 的源文件，默认为 `./less/style.less`

+ less[].to {string}

`less` 的目标文件，默认为 `./css/style.css`

+ less[].options

[`lesscss`](http://lesscss.org/usage/#less-options) 的 `options` 配置

+ less[].cssmin {boolean}

是否压缩 `less`，默认值：`false`

+ less[].cleanCSS {object}

压缩 `css` 的配置项，[`clean-css`](https://github.com/jakubpawlowicz/clean-css)

+ less[].header {string}

支持 `css` 头部注释自定义，[`gulp-header`](https://github.com/tracker1/gulp-header) 

+ less[].base64 {object}

默认小图转 `base64` 的配置项，[`gulp-base64`](https://github.com/Wenqer/gulp-base64)