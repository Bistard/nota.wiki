## OverView
| mark        | Description |
| ----------- | ----------- |
| bullet      | not started |
| checkmark   | completed   |
| ⭐          | important  |
| 🐄          | on-going (Chris)|
| ⚡️          | on-going (Jody) |
| ⛄         | on-going (Cindy) |
| 🚳          | not for now |
| ...         | lots of unfinished |
## Description
This roadmap list is currently maintained by Chris Li ([@Bistard](https://github.com/Bistard)), Jody Zhou ([@JodyZ0203](https://github.com/JodyZ0203)), Cindy Yang ([@cindy-cyber](https://github.com/cindy-cyber)).
## Folder Structure (2022.01.11)
```plaintext
├─base   # 基础代码
│  ├─browser       # 通用元件
│  │  ├─basic          # 基础元件
│  │  ├─icon           # 图标文件
│  │  └─secondary      # 复合元件
│  ├─common        # 公用接口
│  ├─electron      # electron相关接口
│  └─node          # nodeJS相关接口
├─code   # 主入口
│  ├─common        # 公用ts文件
│  │  ├─model          # model类
│  │  ├─service        # 公用服务类
│  │  └─viewModel      # viewModel类
│  ├─platform      # 平台相关功能
│  ├─electron-main # electron主入口
│  └─browser       # 渲染模块主入口
│      ├─service       # 渲染进程服务类
│      └─workbench     # 工作区
├─styles # css文件
└─test   # 测试文件
```

## 之后的事情 - After February 2022
> 新的milestones全部写在了Github的Discussion Section区域。

> All the newest milestones are posted in the Github discussion section.

## 二月 - February - 2022
* Doc
  * UML
    * [ ] ListView & scrollableWidget & Scrollbar & Scrollable
* vscode源码阅读
  * data structure
    * [ ] B tree
    * [ ] index tree
  * services
    * [ ] storageService
    * [ ] themeService
  * UI
    * [ ] explorerView / explorerModel
      * [ ] AsyncDataTree
      * [ ] ObjectTree
        * [ ] ObjectTreeModel
          * [ ] IndexTreeModel
      * [ ] AbstractTree (view model)
        * [ ] TreeNodeList (view)
        * [ ] ITreeModel (model)
    * [x] ListView
    * [x] ListWidget
      * [x] ListTrait
      * [x] pipelineRenderer
* Unit Test
  * [ ] diskFileSystemProvider
  * [ ] fileService [exist/createFile(Dir)/move/copy/delete/warn]
    * [ ] compare different reading methods (buffer at once vs stream)
  * [x] new event emitters (Pauseable/Delayable/Singal)
  * [x] shortcutService (need a TestKeyboardService)
* Base
  * [ ] uri (refactor)
  * [x] scrollable (refactor)
  * [x] hash (🚳object hashing)
  * Event
    * [x] DomEmitter / PauseableEmitter / DelayableEmitter / SingalEmitter / AsyncEmitter
    * [ ] 🐄priorityEmitter
* Core
  * [ ] replace old event emitter
  * [ ] noteBookManager (code refactor)
    * [ ] file tree (code refactor)
  * Services
    * [x] keyboardService
      * [x] shortcutService
    * [x] IpcService
* UI
  * MVVM
    * [ ] explorer [tree model] / [tree view] / [tree view model]
  * Component
    * [ ] actionView (code refactor)
      * [ ] UI redesign
    * [ ] markdown redesign
      * [ ] ⚡testing `milkdown`
    * ActionView
      * [ ] ExplorerView (NotebookView)
        * [ ] dropDown to select notebook
      * [ ] outlineView
    * Editor
      * [ ] tabBarView (code refactor)
      * [ ] toolBarView
  * Secondary
    * [ ] ⚡️custom context menu (code refactor)
    * [x] ListWidget
      * [x] pipelineRenderer
      * [x] focus support
      * [x] selection support
      * [ ] 🐄drag and drop support
    * [x] ListView (basic functionality)
      * [x] IListViewRenderer
      * [x] ListViewCache
## 一月 - January - 2022
* vscode源码阅读
  * services
    * [x] layoutService
    * [x] sash / resizeable
  * browsers
    * [x] BaseActionViewItem / ActionViewItem
    * [x] ActionBar
    * [x] CompositeBar
  * UI
    * [x] ScrollableElement / Scrollable / Scrollbar
    * [x] Range / RangeMap
    * [x] RowCache / Renderer
* Unit Test
  * [x] instantiationService
  * [x] dependency graph
* UI
  * [x] HarmonyOS sans
  * Component
    * [x] actionBar (code refactor)
  * Basic
    * [x] Widget
    * [x] Button (code refactor)
    * [x] sash && 🚳resizeable
    * [x] new icon system (`fantasticon`)
  * Secondary
    * [x] WidgetBar
    * [x] ScrollableWidget
      * [x] scrollbar (vertical && horizontal)
* Platform
  * [x] i18n (en && zh-cn)
* Base
  * [x] Scrollable
  * [x] Range
  * [x] visibility controller
* Core
  * [x] WorkbenchLayout
  * Services
    * [x] logService
## 十二月 - December - 2021
* Doc
  * UML
    * [x] configService (code refactor)
* Research
  * vscode源码
    * [x] fileService related code
    * [x] eventEmitter
* Unit Test
  * [x] uri
  * [x] buffer
  * [x] stream
  * [x] configService (code refactor)
  * [x] fileService
    * [x] read/write
  * [x] list
  * [x] eventEmitter
  * [x] Disposable
* Core
  * [x] event emitter system (code refactor)
  * [x] Unit-Testing-System (using `mocha`)
  * [x] Dispose Pattern Implementation
  * Services
    * [x] configService refactor
    * [x] fileService
      * [ ] 🐄new events (relies on the new eventEmitter)
      * provider
        * [x] diskFileSystemProvider
          * [x] unbuffered read/write
          * [x] open/read/write/close in low level file operations
          * [x] rename/move/copy/delete operations
      * [x] stream
        * [ ] 🚳highWaterMark?
        * [ ] 🚳readableBufferedStream?
      * [x] buffer
      * [ ] 🚳simplify URI functionality?
* common
  * data structure
    * [x] list
* Utility
  * [x] path.ts
## 九月 - September - 2021
* Core
  * Services
    * [x] Dependency Injection Service (依赖注入系统)
      * [x] registerSingleton
    * [x] configService && globalConfigService
      * [x] isolate both from NoteBookManagerService
    * [x] contextMenuService
    * [x] componentService
    * [x] unitTestService
      * [x] support URI
  * textModel
    * [ ] initialization
    * [ ] MVVM (model-view-viewModel框架)
* Feature
  * Component
    * [x] TabBarComponent (重构）
  * UI
    * Component
      * [x] tabBar new UI
* Research
  * [x] idle-until-urgent 模式
    * [x] requestIdleCallback()
  * vscode源码阅读
    * [x] fileService.ts && buffer.ts && stream.ts
  * 数据结构
    * [ ] Piece Table
* Discussion
* Test
  * [ ] [性能检测](https://www.electronjs.org/docs/tutorial/performance) (通过chrome devtool或者chrome tracing去分析哪一步可以优化)
## 八月 - August - 2021
* Core
  * 🚳 ~~implement MVVM~~ # MVVM一大特色是two-way data binding, 但其全程检测数据变化会影响性能, 因此目前认为不适合所有部件全部按MVVM架构设计.
  * services
    * [x] eventEmitter 事件触发系统
  * fileSystem
    * configSystem 配置系统
      * [x] global config 软件根目录下的mdnote.config.json
      * [x] default config 软件根目录下的config.json 
      * [x] local config 笔记根目录下的.mdnote/config.json
      * [x] NoteBookManager类 (本地文件管理)
      * [x] NoteBook类
        * [x] 重构FileTree类
* Feature
  * editor
    * [x] read file
  * UI
    * secondary
      * [X] Context Menu
* Research
  * [x] dependency injection 依赖注入 (IoC Inversion of Control)
  * [x] observer pattern 观察者模式
* Discussion
  * [x] editor上半部分UI基调
## 七月 - July - 2021
* [x] base code