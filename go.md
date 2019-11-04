# go
```js
  PageGo.go(pagepath[,type][,param]);
```

go方法定义应用需要前往或跳转的页面。

### pagepath
* pagepath为需要跳转页面的页面路径，其值(去除url参数后)应该与页面引用列表的key值对应
* 允许携带url参数，即?符号及之后的参数；这些参数将显式的展现在地址栏中，但PageGo只匹配"?"之前的路径
* 这个值是必须的

### type
* type是定义页面跳转的方向，其只能为next, top(pop), next-hover及current四个值，分别对应的跳转方向是前进，向上新弹出页面（覆盖），向左新弹出页面(覆盖)及当前页渲染(无跳转动效)。
* 为了避免填写type类型, PageGo提供了快捷方法, next, hover及jump(代表current)，这样你可以省略type参数
  ```js
    // type为"next"时
    PageGo.next(page[,param]);
    // type为"next-hover"
    PageGo.hover(page[,param]);
    // type为"current"
    PageGo.jump(page[,param]);
  ```
* type没有提供back类型，当你要返回上一个页面时，请使用PageGo.back()方法

### param
* param定义当前页面到下个页面的传参，其格式应为一个对象，如{name:"Tom"}。在下个页面使用上个页面传参时可以直接从页面组件中的props中取得，如this.props.name。
* param数据将会被浏览器临时缓存，当你在页面上进行刷新，或者从下一个页面返回时，param依旧存在，你不需要为此重新获取数据。param数据请不要大于600KB。
* 第三个param参数除了可以向下一个页面传值外，还接受几个特殊属性：
  1. param.PageSwipeBack 指定下个页面是否支持手势返回
  2. param.PageTitle 设置下一个页面的页面title，优先级比defaultProps中的高
  3. param.PushUrlParam 接受一个对象，这个对象将会被转化成下一个页面url"?"后的参数
  4. param.CleanUrl 如果打开页面第一个页面时，页面地址带有url参数的，后续使用go方法跳转页面时，这些参数仍将存在。因此可以设置CleanUrl为true来清除下一个页面的这些参数。
* 注意，请不要再param中带入任何函数，因为这些函数可能在传递后无法生效。


# replace
类似于window.location.replace方法, 参数与go方法一致
