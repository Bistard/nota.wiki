# OverView
* [IListView](#IListView)
  * [Renderers](#Renderers)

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

# Renderers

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
