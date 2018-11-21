## 文章

[iOS 面向协议方式封装空白页功能](https://juejin.im/post/5ac8a2f4f265da23870f1578)

[![linxunfeng](https://github.com/favicon.ico)](http://linxunfeng.top/2018/04/07/iOS-%E9%9D%A2%E5%90%91%E5%8D%8F%E8%AE%AE%E6%96%B9%E5%BC%8F%E5%B0%81%E8%A3%85%E7%A9%BA%E7%99%BD%E9%A1%B5%E5%8A%9F%E8%83%BD/) 
[![juejin](https://juejin.im/favicon.ico)](https://juejin.im/post/5ac8a2f4f265da23870f1578) 
[![jianshu](https://www.jianshu.com/favicon.ico)](https://www.jianshu.com/p/a0f69d282669)

## 使用

1、UIViewControllor或UIView遵守协议 EmptyDataSetable

```swift
extension LXFEmptyDemoController: EmptyDataSetable {
}
```

2、调用方法 updateEmptyDataSet

```swift
// 定制方式
// config 不传值时使用默认配置
self.lxf.updateEmptyDataSet(tableView, config: EmptyConfig.noData)
```

![lxf_EmptyDataSet](https://github.com/LinXunFeng/LXFProtocolTool/raw/master/Screenshots/lxf_EmptyDataSet.png)

3、 更新定制

```swift
// 更新空白页数据
var config = EmptyConfig.normal
config.tipStr = tipStrArr[randomInt]
config.tipImage = UIImage(named: "tipImg\(randomInt)")

self.lxf.updateEmptyDataSet(tableView, config: config)
```
![lxf_EmptyDataSet_update](https://github.com/LinXunFeng/LXFProtocolTool/raw/master/Screenshots/lxf_EmptyDataSet.gif)

4、 监听

```swift
// normal
self.lxf.tapEmptyView(tableView) { view in
    print("点击了空白视图")
}

// rx
self.rx.tapEmptyView(tableView)
    .subscribe(onNext: { _ in
        print("点击了空白视图")
    }).disposed(by: disposeBag)
```

可监听事件：
```
// MARK: 点击回调
tapEmptyView
tapEmptyButton

// MARK: 生命周期回调
emptyViewWillAppear
emptyViewDidAppear
emptyViewWillDisappear
emptyViewDidDisappear
```