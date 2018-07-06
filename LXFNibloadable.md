## LXFNibloadable的使用说明

当导入当前库时，`UIView` 和 `UIViewController` 则已经遵守了协议`LXFNibloadable`

仅需要`xib`的名字与当前类相同即可正常使用

### 通过静态方法`loadFromNib()`创建`View`或者`Controller`

```swift
let view = LXFXibTestView.loadFromNib()

let controller = LXFXibTestViewController.loadFromNib()
```

### UITableView

```swift
// 注册 cell
tableView.registerCell(LXFCustomCell.self)

// 注册 headerFooterView
tableView.registerHeaderFooterView(LXFCustomHeaderView.self)

// 复用 cell
tableView.dequeueReusableCell(LXFCustomCell.self, forIndexPath: indexPath)

// 复用 headerFooterView.dequeueResuableHeaderFooterView(LXFCustomHeaderView.self)
tableView.
```

## UICollectionView

```swift
// 注册 cell
collectionView.registerCell(LXFCustomCell.self)

// 复用 cell
collectionView.dequeueReusableCell(LXFCustomCell.self, forIndexPath: indexPath)
```