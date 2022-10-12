## 介绍

目前，T88的GUI部分主要特点是：仅客户端、非Inventory/Container、尽量贴近原版风格、带有一些Swing风格。

在T88中，`TWidget`是最基本的接口，所有组件都实现此接口；`widget`包中包含基本组件，`advanced`包中包含一些略复杂的组件，`combine`包中包含一些由组件组合而成的组件。目前有`EditBoxFocusedEvent`、`TWidgetContentUpdatedEvent`两个事件。



## 快速Q&A

Q：我可以将原版或者第三方的GUI类转移到T88吗？

A：可以。在大多数情况下，只需要实现`TWidget`接口即可。

---

Q：我要如何新建自己的组件？

A：继承`TPanel`即可。

在构造函数中使用`add(TWidget child)`方法以添加子组件。继承于`TWidget`的子组件会自动地被渲染（调用其`render`方法），不需要您在`render(PoseStack...)`中手动指出。

和Swing的`LayoutManager`类似，在`layout()`方法中使用`setBounds(int x, int y, int width, int height)`对子组件以相对坐标设置位置和大小。

如果要使用tick方法，请使用`tickT()`方法。T88中与原版重名的方法均在后面加`T`。

>请注意，在正常情况下，重写`layout()`、`tickT()`、`render(PoseStack...)`之后，在方法末尾调用超类的相应方法。

---



## 结构图

这是一张T88的GUI类结构图,在新标签页打开以放大查看。不保证即时性和完整性。

![image](https://user-images.githubusercontent.com/57312492/195380891-4db4c83d-440f-426f-b58b-ee3d8eaab819.png)




## TWidget

`TWidget`是整个T88的基础。

由于重名的缘故，对`visible`的getter和setter为`isVisibleT()`和`setVisibleT(boolean visible)`。

> ```java
> void setBounds(int x, int y, int width, int height)
> ```
>
> 指定组件的位置和大小。使用相对位置，即`(0,0)`表示父类的最左上角。



> ```java
> void setAbsBounds(int x, int y, int width, int height)
> ```
>
> 指定组件的位置和大小。使用绝对位置，即`(0,0)`表示窗口（Screen）的最左上角。



> ```java
> Vec2i getPreferredSize()
> ```
>
> 返回组件自我建议的大小。以按钮为例，其返回`(52,20)`表示一个长度为52，但高度为20的黄金比例大小。
>
> 没有指定建议的大小时应返回当前大小。



> ```java
> default boolean isInRange(double pMouseX, double pMouseY, double xPadding, double yPadding)
> ```
>
> 判断输入的鼠标位置是否在本组件的范围内。padding为向外延伸的容差值。



> ```java
> default void onFinalClose()
> ```
>
> 在Screen关闭时调用，可以用于取消注册等。



> ```java
> default @Nullable <T extends TWidget> T getParentInstanceOf(Class<T> c)
> ```
>
> 返回指定类型的父组件。若找不到则返回`null`。



> ```java
> default double getParentScrollAmountIfExist()
> ```
>
> 返回父滚动面板（`TScrollPanel`）的滚动值。若无父滚动面板则返回0。
>
> 此返回值在向上滚动（向下滚滚轮）时为正，故若要将此用于鼠标判定修正，则取此数；若要用于渲染修正，则取相反数。



## TComponent

`TComponent`是`GuiComponent`和`TWidget`的基本实现。

>```java
>public void add(TWidget child)
>public void remove(TWidget tWidget)
>```
>
>将组件添加到子组件表（或移除）。在本组件的`layout()`、`tickT()`、`render(PoseStack...)`等方法执行完成之后，子组件的对应方法将被相应地调用。



> ```java
> public void setBorder(Border border)
> ```
>
> 设置一个边界框。通常为外边框。通常用于开发环境调试。
>
> ```java
> public Border(int color, int thickness)
> ```
>
> 以`0xaarrggbb`格式指定边界框的颜色，指定边界框的厚度。



> ```java
> public void setBackground(int background)
> ```
>
> 以`0xaarrggbb`格式指定背景颜色。























