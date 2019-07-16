
**在使用PageGo进行页面开发时，你需要做一些准备工作，只需三步就可以了**

### 步骤一

创建单页面的入口文件，并使用pagego进行初始化

main.js:
```js
  import PageGo from 'pagego'
  import pagelist from './pagelist'
  // 初始化
  PageGo.init({
    // pageList是页面组件的引用列表
    // 步奏二会具体阐明
    pageList: pagelist
  }).then(function() {
    // go方法的第一个参数对应要去前往的页面
    // 它需要与pagelist中的key相对应
    PageGo.go('detail')
  });
```
+ pagelist是各页面组件的引用列表，步骤二会进行说明
+ 完成初始化后, 使用PageGo.go方法进入到你的第一个页面

### 步骤二

+ 为了使PageGo.go可以通过页面名称来转换页面视图，需要定义一个页面组件引用列表
+ 你可以使用直接引用的方式来注册引用列表

```js
import Index from '../pages/Index'
import Second from '../pages/Second'
import Detail from '../pages/Second/Detail'

export default {
  "index": Index,
  "second": Second,
  "second/detail": Detail
}
```
1. 使用PageGo.go方法时将key作为第一个参数，PageGo将直接渲染这个页面;
2. 在实际开发过程中可能页面较多，维护这个列表是一个麻烦的工作，因此你可以通过自动构建工具去产生这个列表，就像[demo](https://github.com/tongbanjie/PageGo/tree/master/demo/normal)中做的那样。

**按需加载**

对于这个引用列表，**建议使用Dynamic Imports方式**进行引用，这样PageGo会对这些页面进行按需加载，而不是一次性全部加载完。
```js
export default {
  "index": function(){
    // 通过动态import，webpack打包时会将此页面单独打成chunk包进行异步加载
    return import(/* webpackChunkName: "indexPage" */"../pages/Index").then(_ => {
      return _.default;
    })
  },
  "detail": function(){
    return import(/* webpackChunkName: "detailPage" */"../pages/Detail").then(_ => {
      return _.default;
    })
  }
}
```

### 步奏三

定义页面组件:
```js
class Index extends React.Component {

  static defaultProps = {
    PageTitle: '首页'
  }

  render() {
    return (
      <div>
        {/* <div>页头</div> */}
        <div className='innerContainer'>
          Hello World!
        </div>
        {/* <div>页尾</div> */}
      </div>
      );
  }
}
export default Index;
```
+ 页面组件中需要在defaultProps中定义PageTitle(必须)， PageTitle将设置为页面标题
+ PageGo中的页面组件支持页头，页内容，页尾布局；页内容需要包裹在一个className为innerContainer的div中;
+ 如果你需要定义页头，首页设置innerContainer的style的top值为页头高度，并将页头内容放在innerContainer前
+ 如果你需要定义页尾，首页设置innerContainer的style的bottom值为页尾高度，并将页尾内容放在innerContainer后, 页尾可以使用footerContainer作为class。


另外页面组件支持React Hook写法:
```js
function Index(props){
  return (
    <div>
      {/* <div>页头</div> */}
      <div className='innerContainer'>
        Hello World!
      </div>
      {/* <div>页尾</div> */}
    </div>
    );
}
// 定义页面属性，同class组件的defaultProps
Index.hookPage = {
  PageTitle: '首页'
}
export default Index;
```