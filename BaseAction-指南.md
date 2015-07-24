`mvc/BaseAction` / `mvc/BaseModel` / `mvc/BaseView` 中封装了对 `er/Action` / `ef/UIModel` / `ef/UIView` 的基本扩展。

## `BaseAction`

### 方法

#### `back`

* `back(isForce)`
* `back(defaultURL, isForce)`

用来增强返回的行为，默认行为是如果 `actionContext` 中记录了 `referrer` 则通过 `action.redirect` 跳转到 `referrer`；否则跳转到一个可选的默认路径 `defaultURL` 上。如果 `referrer` 和 `defaultURL` 都为空且 `isForce` 为真值，会直接调用浏览器的返回功能(`location.back()`，比如是从其他页面而非其他 Action 进入本页时)。