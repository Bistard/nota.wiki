# 总览 - OverView
* [渲染器-Renderers](#渲染器-Renderers)


# 渲染器-Renderers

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
