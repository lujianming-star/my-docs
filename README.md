**# 欢迎来到我的笔记库** 

这是一个测试页面。

docsify指令

初始化

```
docsify init .
```

本地预览

```
docsify serve
```

自动生成笔记目录

```
docsify generate .
```

修改 `index.html` 以显示md文件大纲

```
window.$docsify = {
  name: '我的笔记',
  repo: '',
  loadSidebar: true,   // 必须开启侧边栏
  // 关键配置在这里：
  subMaxLevel: 3,      // 设置生成的目录最大层级（例如设置为 3，则会提取到 h3 标题）
}
```

