## html

把当前项目下的 _*.html 文件编译成 *.html
ps：构建全部 _*.html 时，只构建一天之内修改过的文件

```bash
bz html [options]
```

### [options]

+ -w, --watch

监听文件变化，内部监听 `./**/_*.html`、`./package.html`