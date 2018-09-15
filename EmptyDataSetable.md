## EmptyDataSetable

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
