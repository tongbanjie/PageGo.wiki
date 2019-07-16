
## Redux
PageGo支持Redux模式，在使用Redux模式前你需要知道以下几点:
1. PageGo会通过用户提供的连接器(Connector)来连接每个页面(Page), 因此你可以在每个页面中通过this.props来访问action和state
2. 续第一点, 由于PageGo是自动connect每个page，因此你无需手动链接，但是每个页面得到的action和state是一样的，所以建议只将公用的action和state传入连接器(Connector)。
3. PageGo内部不会引用任何redux相关的方法，因此非react打包时不会将redux打包进去
4. 续第三点, 所以在redux模式下，需要在初始化方法中传入Connector, Provider, store三个必要参数

```js
import { connect, Provider } from 'react-redux';
import { bindActionCreators } from 'redux';
// 你的action
import * as Action from './action'
// 你编写的store
// 即由createStore方法创建的store
import store from './store';

// 你需要通过connect方法映射state和action来创建连接器
// 但请注意，请不要使用connect的第二个方法去绑定组件
// 因为在PageGo中会自动帮你绑定每个页面
const Connector = connect(state => ({
  ...state
}), dispatch => ({
  ...bindActionCreators(Action, dispatch)
}))

PageGo.init({
  pageList: pageList,
  Connector: Connector,
  // Provider即react-redux提供的Provider
  Provider: Provider,
  // 需要通过redux提供的createStore来创建store
  store: store
}).then(function() {
  // your code
})

```
在页面(page)中，你就可以这样使用了
```js
  // 使用action
  this.props.yourAction()
  //  获取state
  this.props.yourState
```

你可以安装[demo](https://github.com/tongbanjie/PageGo/tree/master/demo/redux)体验。