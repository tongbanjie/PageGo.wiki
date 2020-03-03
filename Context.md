
## Context
PageGo支持React的Context，这能让你轻量的管理全局状态, 在大部分情形下这种模式能满足你的需求, 你可以安装[demo](https://github.com/tongbanjie/PageGo/tree/master/demo/context)体验。

#### 设置及初始化Context模式
使用Context首先要在PageGo.init中设置initContext, initContext是你的全局状态的初始值。
```js
  PageGo.init({
    pageList: pagelist,
    initContext: {
      number: 1
    }
  })
```
通过设置initContext, PageGo创建一个Context并使用Context.Provider包裹整个React应用，然后将每个页面组件包裹进Context.Consumer, 并将initContext值, setContext方法传递给页面props，这样你可以在页面中使用和设置全局状态了。

#### setContext方法设置状态

```js
  render() {
    return (
      <div>
        <div className='innerContainer'>
          <h3>number: {this.props.number}</h3>
          <button onClick={()=>{
            // 设置context状态值
            this.props.setContext({
              number: this.props.number + 1
            })
          }}></button>
        </div>
      </div>
      );
  }
```
以上示例代码在页面组件中展现了如下功能:
* 通过this.props.number获取到这个全局状态, 如果字段与页面间传值的props发生冲突, Context的全局状态优先级更高。
* 通过this.props.setContext设置number值加一, 这个设置将会更新这个全局状态的值

#### 子组件的Context
在页面组件中你不需要做额外的操作就能获取到全局状态，但是在页面组件的子组件中需要做一些额外的操作
```js
// index.jsx
import ShowNumber from './ShowNumber'

class Index extends React.Component {

  static defaultProps = {
    PageTitle: '首页'
  }

  render() {
    return (
      <div>
        <div className='innerContainer'>
          <ShowNumber></ShowNumber>
        </div>
      </div>
      );
  }
}
export default Index;


//  ShowNumber.jsx

import {Context} from 'pagego'
class ShowNumber extends React.Component {
  render() {
    return (
      <Context.Consumer>
      {({state, setContext}) => (
        <div>
          <h3>number: {state.number}</h3>
          <button onClick={()=>{
            setContext({
              number: state.number + 1
            })
          }}></button>
        </div>
      )}
      </Context.Consumer>
      );
  }
}
export default ShowNumber;
```
你需要在子组件中额外引用Context，并将其包裹你的子组件，并通过暴露出的state, setContext来获取和设置状态。或者使用[contextType](https://zh-hans.reactjs.org/docs/context.html#classcontexttype)

如果你的子组件是基于React Hook的，那你可以这样写：
```js
  const {state, setContext} = useContext(Context);
```

### useReducer

在init参数中添加initContext的同时，添加reducer参数会被认为是useReducer子模式。

reducer参数即useReducer接受的第一个参数，initContext在这里会被认为是第二个参数。

这样你可以在页面组件中使用this.props.dispatch来派发reducer了。
