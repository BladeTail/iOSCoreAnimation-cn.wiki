# Core Animation
Render, compose, and animate visual elements.

将可视化元素进行渲染、布局、动态展示（对于具体类的定义和方法说明，就不进行描述了，但是可能在关键代码说明的地方会进行说明）。

***
### Overview
Core Animation provides high frame rates and smooth animations without burdening the CPU and slowing down your app. Most of the work required to draw each frame of an animation is done for you. You configure a few animation parameters (such as the start and end points) and tell Core Animation to start. Core Animation does the rest, handing most of the work off to dedicated graphics hardware to accelerate rendering. For more details, see [Core Animation Programming Guide](https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/CoreAnimation_guide/Introduction/Introduction.html#//apple_ref/doc/uid/TP40004514).

### 概览
Core Animation在不需要重负荷使用CPU、不降低APP性能的情况下，可以为用户提供高帧频率、平滑的动画效果。动画的每一帧绘画工作大部分已经由此框架自动完成，开发者只需要配置一些动画参数（比如动画的开始和结束点），然后告诉Core Animation开始执行动画即可，其他的Core Animation都会自己完成，将所有的动画实现提交给专业的图形处理硬件（显卡）进行渲染。更加详细的信息，请查阅相关开发文档[Core Animation Programming Guide](https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/CoreAnimation_guide/Introduction/Introduction.html#//apple_ref/doc/uid/TP40004514).

***

## Topics

### Layer Basics
图层相关的基本类说明
#### CALayer
An object that manages image-based content and allows you to perform animations on that content.

这是一个管理基于图片内容的对象，该对象使得用户可以对这些图片内容进行动画操作。
#### CALayerDelegate
Methods your app can implement to respond to layer related events.

用户APP对于图层操作事件的代理对象，对应事件的处理方法可以自行实现。
#### CAConstraint
A representation of a single layout constraint between two layers.

该类用于两个图层布局之间的约束关系的展示定义（约束：如相对位置、大小等）。
#### CALayoutManager
Methods that allow an object to manage the layout of a layer and its sublayers.

该类提供一系列的方法，来来管理某个图层及其子图层的布局。
#### CAConstraintLayoutManager
An object that provides a constraint-based layout manager.

该类相当于一个基于“约束”的布局管理器。
#### CAAction
An interface that allows objects to respond to actions triggered by a CALayer.
这是一个接口类，让一些对象对图层类所触发的一些动作进行响应。
### Text, Shapes, and Gradients
文本，形状，渐变 相关说明
***

#### CATextLayer
A layer that provides simple text layout and rendering of plain or attributed strings.
该图层类用于处理纯文本的布局，并对纯文本或者属性化字符串的渲染。
#### CAShapeLayer
A layer that draws a cubic Bezier spline in its coordinate space.

该图层类用于在自己的坐标空间内，绘画立体贝塞尔曲线。
#### CAGradientLayer
A layer that draws a color gradient over its background color, filling the shape of the layer (including rounded corners).

该图层类用于在其背景色上绘画一个梯度的渐变效果，来填充该图层的整个形状（包括圆角）。

### Animation
动画
***
#### CAAnimation
The abstract superclass for Core Animation animations.

Core Animation动画的抽象超类（即最基础的抽象类）。
#### CAAnimationDelegate
Methods your app can implement to respond when animations start and stop.

用于处理响应动画开始和结束的代理。
#### CAPropertyAnimation
An abstract subclass of CAAnimation for creating animations that manipulate the value of layer properties.

CAAnimation的抽象超类，用来创建动画效果，使得图层的属性更丰富多彩。
#### CABasicAnimation
An object that provides basic, single-keyframe animation capabilities for a layer property.

顾名思义，基础动画类，可以用来为图层创建基本的单一关键帧动画效果。
#### CAKeyframeAnimation
An object that provides keyframe animation capabilities for a layer object.

关键帧动画效果类。
#### CASpringAnimation
An animation that applies a spring-like force to a layer's properties.

弹跳动画效果类。
#### CATransition
An object that provides an animated transition between a layer's states.

该类用来处理某图层状态变化之间的动态转场动画效果。
#### CAValueFunction
An object that provides a flexible method of defining animated transformations.

该类提供了一个非常灵活的、用来定义动画装欢效果的方法。

### Animation Groups
动画分组
***
#### CAAnimationGroup
An object that allows multiple animations to be grouped and run concurrently.

该类可以用来将多个动画效果分组，并同步运行。
#### CATransaction
A mechanism for grouping multiple layer-tree operations into atomic updates to the render tree.

动画效果的事务类，该机制可以将多个图层树形操作组织成一个对渲染树的原子（原子性，即不可分割的单一性）更新操作。
## Animation Timing
动画计时
***
#### CACurrentMediaTime
Returns the current absolute time, in seconds.

返回当前的绝对时间值，单位：秒
#### CAMediaTimingFunction
A function that defines the pacing of an animation as a timing curve.

一个使用时间曲线来定义某个动画的节奏的方法。
#### CAMediaTiming
Methods that model a hierarchical timing system, allowing objects to map time between their parent and local time.

该类提供一系列的方法用来模拟分层的计时系统，使得实例对象可以确定它们的父类与本地时间的时间差。
#### CADisplayLink
A timer object that allows your application to synchronize its drawing to the refresh rate of the display.

计时器类，使应用程序同步其显示效果和刷新频率可以同步。
### Particle Systems
粒子系统 
***
#### CAEmitterLayer
A layer that emits, animates, and renders a particle system.

发射、动态化、渲染某个粒子系统的图层。
#### CAEmitterCell
The definition of a particle emitted by a CAEmitterLayer.

被一个CAEmitterLayer图层发射的粒子对象。

### Advanced Layer Options
高级图层选项 ***
#### CAScrollLayer
A layer that displays scrollable content larger than its own bounds.

一个可滑动的图层，可以用来容纳比自身边界更大的内容。
#### CATiledLayer
A layer that provides a way to asynchronously provide tiles of the
layer's content, potentially cached at multiple levels of detail.

该图层实体类对象可以用来为不同的图层内容异步的标上一个标题，该对象会被隐式的在多个细节层缓存进内存。
#### CATransformLayer
CATransformLayer objects are used to create true 3D layer hierarchies,
rather than the flattened hierarchy rendering model used by other
CALayer classes.

该类对象用于创建真实的3D图层，而不是由其他的CALayer图层类平滑层级渲染后的模型。
#### CAReplicatorLayer
A layer that creates a specified number of copies of its sublayers (the
source layer), each copy potentially having geometric, temporal, and
color transformations applied to it.


该图层类可以创建多个指定数量的子图层，每一个都会具有几何状的、带有颜色属性的临时变换特性。
