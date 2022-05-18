# OverView
* [IListView](#IListView)
  * [Renderers](#IListView-Renderers)
* [UI Tree](#UI-Tree)
  * [Models](#UI-Tree-Models)
  * [Renderers](#UI-Tree-Renderers)

# IListView

## ListView
```ts
class ListView<T> implements IDisposable, ISpliceable<T>, IListView<T>;
```
最基本的`IListView<T>`.

## ListWidget
```ts
class ListWidget<T> implements IListWidget<T>;
```
建立在`ListView`之上的，添加更多的交互功能。

# IListView Renderers

## IListViewRenderer
```ts
interface IListViewRenderer<T, TMetadata>;
```

`IListView`中最基本的renderer, 所有renderers的接口。

## PipelineRenderer<T>
```ts
class PipelineRenderer<T> implements IListViewRenderer<T, any[]>;
```
renderer通用工具之一，作用是整合多个`IListViewRenderer`s当作一个`IListViewRenderer`。

## ListItemRenderer<T>
```ts
class ListItemRenderer<T> implements IListViewRenderer<T, HTMLElement>;
```

# UI Tree

## AbstractTree

## MultiTree

## AsyncMultiTree

# UI Tree Models

# UI Tree Renderers

## ITreeListViewRenderer<T, TFilter, TMetadata>
```ts
interface ITreeListViewRenderer<T, TFilter, TMetadata> extends IListViewRenderer<ITreeNode<T, TFilter>, TMetadata>;
```
一个最基础的渲染
