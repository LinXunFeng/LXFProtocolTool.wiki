## 一、配置

> - 若项目支持横屏(Landscape)则跳过此配置步骤
> - 若项目只支持竖屏(Portrait)的话需要在`AppDelegate`中实现如下方法

```swift
func application(_ application: UIApplication, supportedInterfaceOrientationsFor window: UIWindow?) -> UIInterfaceOrientationMask {
    return UIApplication.shared.lxf.currentVcOrientationMask
}
```

## 二、使用案例

> 方法与属性的调用都需要命名空间加上 `lxf`，如`isFullScreen` -> `lxf.isFullScreen`

```swift
isFullScreen : 获取当前遵守协议者是否为全屏状态
```

```swift
func switchFullScreen(
    isEnter: Bool? = nil,
    specifiedView: UIView? = nil,
    superView: UIView? = nil,
    config: FullScreenableConfig? = nil,
    completed: ((_ isFullScreen: Bool)->Void)? = nil
)
```
|Name | Type | Desc |
| - | - | - |
|isEnter | `Bool?` | 是否进入全屏 |
|specifiedView | `UIView?` | 指定即将全屏的视图 |
|superView | `UIView?` | 作为退出全屏后specifiedView的父视图|
|config | `FullScreenableConfig?` | 配置|
|completed | `((_ isFullScreen: Bool)->Void)?` | 进入/退出 全屏后的回调|

> 当`switchFullScreen`的调用者为`UIView`时，如果`specifiedView`为`nil`会自动填写，`superView`也是如此

> `switchFullScreen`方法不推荐直接使用，不过当遵守协议者为`UIViewController`时，可以通过使用默认参数来切换屏幕方向`lxf.switchFullScreen()`

![lxf_FullScreenable_1](https://github.com/LinXunFeng/LXFProtocolTool/raw/master/Screenshots/lxf_FullScreenable_1.gif)

以下分两种情况说明

### UIViewController

```swift
func enterFullScreen(
    specifiedView: UIView? = nil,
    config: FullScreenableConfig? = nil,
    completed: FullScreenableCompleteType? = nil
)
```

```swift
func exitFullScreen(
    superView: UIView? = nil,
    config: FullScreenableConfig? = nil,
    completed: FullScreenableCompleteType? = nil
)
```

> 以上两个方法是对`switchFullScreen`的抽离，使调用时对参数的传递更加清晰

1、遵守协议 `FullScreenable`

```swift
class LXFFullScreenableController: UIViewController, FullScreenable { }
```

2、指定视图进入全屏
```swift
lxf.enterFullScreen(specifiedView: cyanView)
```

3、指定视图退出全屏，并添加到当前控制器的`view`上
```swift
lxf.exitFullScreen(superView: self.view)
```

#### 🔥自动进入 | 退出全屏

```swift
func autoFullScreen(
    specifiedView: UIView? = nil,
    superView: UIView? = nil,
    config: FullScreenableConfig? = nil
) 
```
- 控制器可以调用该方法来注册自动进入或退出全屏
- `view`手动进入全屏会屏蔽当前控制器的自动全屏功能，退出方可恢复

**注: 在当前控制器下添加了子控制器时，旋转控制权就会变得很混乱，这时候需要声明谁拥有全屏旋转控制权**

步骤:

1、在当前控制器的viewWillAppear指定哪个控制器(简称: vcA)拥有控制权
```swift
override func viewWillAppear(_ animated: Bool) {
    super.viewWillAppear(animated)
    // 指定当前控制器拥有控制权
    lxf.becomeFullScreenMaster()
}
```

2、且在viewWillDisappear中注销vcA的控制权
```swift
override func viewWillDisappear(_ animated: Bool) {
    super.viewWillDisappear(animated)
    // 注销当前控制器的控制权
    lxf.resignFullScreenMaster()
}
```

详细用法见: [LXFFullScreenableMultiVcController.swift](https://github.com/LinXunFeng/LXFProtocolTool/blob/master/Example/LXFProtocolTool/Demo/LXFFullScreenable/LXFFullScreenableMultiVcController.swift)

### UIView

```swift
func enterFullScreen(
    specifiedView: UIView? = nil,
    config: FullScreenableConfig? = nil,
    completed: FullScreenableCompleteType? = nil
)
```

```swift
func exitFullScreen(
    superView: UIView? = nil,
    config: FullScreenableConfig? = nil,
    completed: FullScreenableCompleteType? = nil
)
```
> 以上两个方法是对`switchFullScreen`的抽离，使调用时对参数的传递更加清晰

1、遵守协议 `FullScreenable`

```swift
class LXFFullScreenView: UIButton, FullScreenable { }
```

```swift
let cyanView = LXFFullScreenView()
```

2、进入全屏

```swift
cyanView.lxf.enterFullScreen()
```

3、退出全屏
```swift
cyanView.lxf.exitFullScreen()
```

> 这里是对遵守了`FullScreenable`协议的视图进入全屏切换，由于代码内部已经经过自动视图填写，所以直接调用相应的方法即可，当然也可以自己指定`specifiedView`和`superView`

![lxf_FullScreenable_2](https://github.com/LinXunFeng/LXFProtocolTool/raw/master/Screenshots/lxf_FullScreenable_2.gif)

## 三、FullScreenableConfig说明
> 上述的方法都有一个`config`参数，默认为nil，即为默认配置

相关属性说明
|Name | Type | Desc | Default |
| - | - | - | - |
|animateDuration | `Double` | 进入/退出 全屏时的旋转动画时间 | 0.25 |
|enterFullScreenOrientation | `UIInterfaceOrientation` | 进入全屏时的初始方向 | landscapeRight |

这里我们把动画时间设置为`1s`，初始方向为`左`后来看看效果
```swift
FullScreenableConfig(
    animateDuration: 1,
    enterFullScreenOrientation : .landscapeLeft
)
```
```swift
cyanView.lxf.enterFullScreen(config: diyConfig)
cyanView.lxf.exitFullScreen(config: diyConfig)
```

![lxf_FullScreenable_3](https://github.com/LinXunFeng/LXFProtocolTool/raw/master/Screenshots/lxf_FullScreenable_3.gif)