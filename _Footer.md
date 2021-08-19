# OverView
## Folder Structure
├─assets # 静态资源
│  ├─icon
│  └─svg
├─base # 基础公用
│  ├─browser # 通用视图元件
│  │  └─ui
│  ├─common # 公用js文件
│  ├─ipc # electron相关API代码
│  └─node # nodeJS相关API代码
├─code # 主入口
│  ├─common # 公用js文件
│  ├─electron-main # electron主入口
│  └─workbench # 渲染模块主入口
│      ├─browser # 组件类
│      │  ├─actionBar
│      │  ├─actionView
│      │  │  ├─folder
│      │  │  └─outline
│      │  └─editor
│      │      ├─markdown
│      │      └─titleBar
│      └─service # 服务类 (暂定)
└─styles # css系列
    ├─actionBar
    ├─actionView
    │  ├─folder
    │  └─outline
    ├─editor
    │  ├─markdown
    │  └─titleBar
    └─theme