# Core Animation
Render, compose, and animate visual elements.

将可视化元素进行渲染、布局、动态展示。

***
### Overview
Core Animation provides high frame rates and smooth animations without burdening the CPU and slowing down your app. Most of the work required to draw each frame of an animation is done for you. You configure a few animation parameters (such as the start and end points) and tell Core Animation to start. Core Animation does the rest, handing most of the work off to dedicated graphics hardware to accelerate rendering. For more details, see [Core Animation Programming Guide](https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/CoreAnimation_guide/Introduction/Introduction.html#//apple_ref/doc/uid/TP40004514).

### 概览
Core Animation在不需要重负荷使用CPU、不降低APP性能的情况下，可以为用户提供高帧频率、平滑的动画效果。动画的每一帧绘画工作大部分已经由此框架自动完成，开发者只需要配置一些动画参数（比如动画的开始和结束点），然后告诉Core Animation开始执行动画即可，其他的Core Animation都会自己完成，将所有的动画实现提交给专业的图形处理硬件（显卡）进行渲染。更加详细的信息，请查阅相关开发文档[Core Animation Programming Guide](https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/CoreAnimation_guide/Introduction/Introduction.html#//apple_ref/doc/uid/TP40004514).