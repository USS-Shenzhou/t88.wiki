这是GUI介绍页面的第二篇，简述一些稍复杂的组件。



以下是三种更高级的输入框。

## TSimpleConstrainedEditBox

特殊的`TEditBox`，允许简单地限定输入内容。

> 
> ```java
> public TSimpleConstrainedEditBox(ArgumentType<?> argument)
> ```
>
>填入所需`ArgumentType`的实现即限定允许输入的内容。在检测到非法输入时，输入框内的文字将变为红色。



## TCommandConstrainedEditBox

借用原版指令系统来进行更高级的判断。

> ```java
> public TCommandConstrainedEditBox(Consumer<CommandDispatcher<CommandSourceStack>> consumer)
> ```
>
> 填入一个`Consumer`，像编写原版指令那样对`CommandDispatcher<CommandSourceStack>`进行任何你想要的处理。
>
> 未经完整测试。不保证实现`Commands`的所有功能。



## TSuggestedEditBox

在限定输入上与`TCommandConstrainedEditBox`相同，额外地在输入时提供一个候选菜单。使用键盘的`↑`和`↓`移动选择框，`tab`填入选中项。

