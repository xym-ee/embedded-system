


## 基本语法

https://gdquest.github.io/learn-gdscript/#conditions


```GDScript
func 

```


运行处理函数

func _process(delta)

此函数如果在代码里，Godot 会自动识别，每个 frame 都运行一次。

游戏中几乎所有的东西都有 _process 函数

Godot 通过运行游戏中的此函数，更新游戏世界，结束一次运行后，屏幕上会显示出一张游戏世界的图像，为一 **帧**


参数 delta 是时间差，可以用来保证游戏在各种电脑上以相同的速度运行。

与时间相关的值如速度需要乘以 delta，这样行为是基于时间(time-dependent)，而不是 基于帧(frame-dependent)

随着时间推移可靠的运行，否则每帧时间会因为计算机不同而不同。


向量，Vector(1,1)

位置 position = Vector(0,0)

if a > b:
    pass
else:
    pass




```
for number in range(3):
    cell += Vector(1,1)

```

range() 函数，创建一个从 0 到 n-1 的数字列表

range(3) 输出 [0,1,2]

数组，可以混合各种值

```
[1, 2, 6, 7]
[Vector2(0, 0), Vector2(4, 3), 5, -1.0]

```


返回值，常用的函数

round() 返回四舍五入的整数

lerp() 线性插值 linear interpolate

```
func _process(delta):
    position = lerp(
        position, get_local_mouse_position(), 2*delta
    )
```

三个参数，开始值，结束值，混合量。混合量 = 0.0 得到开始值，混合量 = 1.0，得到结束值。


数组操作，随时可向数组添加或移除元素。数组可实现队列或栈

属于数组的函数 append() 和 pop_front()，可以构造队列。

append() 和 pop_back() 可构造栈

数组 array[0] 第一个 array[-1] 倒数第一个

array.size() - 1 是能访问的最大的索引


字典
var dictionary = {
    key1 : value_1,
    key2 : value_2,
}



var inventory = {
    "gems": 5,
    "sword": 1,
}


## 关键概念


任何游戏引擎都围绕着用于构建应用程序的抽象概念展开。

Godot

游戏就是一棵由**节点**构成的**树**，节点可以分组形成**场景**。然后你还可以将这些节点连起来，让它们通过**信号**进行通信。


节点是游戏最小的构建块。你把它们组合起来创建场景，再把它们组合起来并嵌套到场景树中。最后，你可以使用信号来使节点对其他节点或不同的场景树分支中的事件做出响应。



