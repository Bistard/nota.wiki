# 总览 - OverView

在此页没有概括到的代码规范之外, 只要不要太离谱, 可以随意发挥, 有需要我再加~
这里的规范比较简单, 只列出重要的部分.
* [命名 - Naming](#命名 - Naming)
* [注释 - Comments](#注释 - Comments)
* [类型 - Type](#类型 - Type)
* [接口 - Interface](#接口 - Interface)
* [其他 - Others](#其他 - Others)

## 命名 - Naming

大家要用驼峰命名法 (camelCase).

#### 函数

第一个字母小写.

```ts
function thisIsFunctionName(): void;
```

#### 类和接口

第一个字母大写 (接口除了第一个**I**, 第二个字母也是大写).

```ts	
interface ISomeInterface;
class SomeClass;
```

#### 属性

如果属性为private或者protected, 我们记以下 (不强求, 只是建议):

```ts
class SomeClass {
    private _someProperty: string;
    
    protected _someBaseMethod(): void {
        // ...
    }
}
```

#### 全局

如果变量, 常数的scope是全局, 推荐如下(P.S. 不强求) (P.S.S. 不过不要轻易写global):

```ts
export const MDNOTE_LOCAL_DIR_NAME = '.mdnote';
export const EVENT_EMITTER = new EventEmitter();
```

## 注释 - Comment

注释其实是多人项目里很重要的一部分😁.

#### 函数注释

函数稍微有一点复杂, 并且函数名不足以去完美的概括函数的功能, 建议按下面规范写注释:

```ts
/**
 * @description "this is your description."
 * 
 * `more detailed explaination is here.`
 * @param param "if param is not clear enough, write some comments"
 * @return "if return value is complicated, write some comments"
 */
export function funcName(): void {
    // ...
}
```

#### 类方法注释

如果类方法为public, 需要按上述方法写注释:

```ts
class someClass {
    // ...
  
    /**
     * @description "this is your description."
     */
    public classPublicMethod(): void {
        // ...
    }

}
```

如果类方法为private, 则看情况写注释, 足够简单或者明确的话就无所谓啦.

## 类型 - Type

#### 回调函数

拿回调函数举例, 如果参数不够清晰, 最好加一下type (见下例中的`files`):

```ts
// src/base/node/file.ts

fs.readdir(path, (err, files: string[]) => {
    if (err) {
		// ...
    }
	// ...
}
```

#### 函数返回值

如果函数返回值为any, 请加上type~:

```ts
// src/base/config.ts

const jsonObject: Object = JSON.parse(text);
```

#### 函数返回类型

函数哪怕返回的是`void`或者`Promise<void>`, 也请写上~

```ts
function _resizeView(event: MouseEvent): void;
async function saveMarkdownFile(nodeInfo: FileNode, newPlainText: string): Promise<void>;
```

## 接口 - Interface

接口命名**必须**在前面加一个大写的**I**代表这是一个接口!

```ts
// src/code/common/notebook.ts

interface INoteBook {
    readonly noteBookName: string;
    readonly noteBookDir: string;
    readonly firstCreatedDate?: Date;
    readonly fileTree: FileTree;
	// ...
}
```

## 其他 - Others

#### 符号

单行的话, 请务必在每行后面加哦`;`:

```ts
this._noteBookManager = new NoteBookManager();
```

多行的话, 想起来就加, 忘了也没关系滴 (~~因为我也常常忘~~):

```ts
ipcRendererOn('openDir', (_event, path, _stat) => {
    this._initNoteBookManager(path);
});
```

#### import路径

路径**必须**写成绝对路径, 这是一个很好的习惯, 因为相对路径给人的阅读压力会大很多 :-(

```ts
// src/code/workbench.ts

import { Component, ComponentType } from "src/code/workbench/browser/component";
import { IRegisterService } from "src/code/workbench/service/registerService";
import { ActionViewComponent } from "src/code/workbench/browser/actionView/actionView";
import { ActionBarComponent } from "src/code/workbench/browser/actionBar/actionBar";
import { EditorComponent } from "src/code/workbench/browser/editor/editor";
import { INoteBookManager, NoteBookManager } from "src/code/common/notebookManger";
// ...
```

#### var关键词

咋们不用`var`, 用`let`或者`const`代替.

#### 入参

入参太多太复杂的话, 可以考虑以下:

```ts
// src/base/node/fileTree.ts

class FileNode {
    constructor(
        path: string,
        name: string,
        baseName: string,
        nodes: Map<string, FileNode> | null, 
        level: number, 
        isFolder: boolean,
        isExpand: boolean
    ) {
	    // ...
    }
    
	// ...
}
```

#### 事件注册 (EventEmitter类)

在注册event的时候, event名称请务必加上一个大写的**E** (和interface类似):

```ts
EVENT_EMITTER.register('EFileOnClick', (nodeInfo: FileNode) => FileNode.fileOnClick(nodeInfo));
EVENT_EMITTER.register('EFolderOnClick', (nodeInfo: FileNode) => FileNode.folderOnClick(nodeInfo));
```

#### 标记

某些代码准备后续回来写的时候, 可以考虑用一些标记 (目前源代码只包含下面两种), 方便到时候全局搜索, 可以快速定位哦:

```ts
// TODO: ...
// FIX: ...
// DEBUG: ...
// REVIEW: ...
```

