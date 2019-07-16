## 小试牛刀
假设在准备环节你已经准备好了三个页面组件：
1. index(首页)
2. second(第二个页面)
3. second/detail(嵌套在second文件夹下的detail页面)

在PageGo的init方法中你应该使用了go方法渲染了首页
```js
   PageGo.init({
    pageList: pagelist
  }).then(function() {
    // 渲染首页
    PageGo.go('index')
  });
```
+ 由于PageGo默认使用的是hash路由此时你的页面地址应该是这样的: xxx.com/index.html#index
+ 如果使用正常路由的话，在init方法中设置noHashRouter: true, 这时页面地址应该是: xxx.com/index.html

### Index
在首页中如果需要跳转到第二个页面second
```js
import PageGo from 'pagego';
import React from 'react'

class Index extends React.Component {
  static defaultProps = {
    PageTitle: '首页'
  }
  goNext = () => {
    // 使用next方法跳转
    PageGo.go('second', 'next', {word: 'index'})
  }
  render() {
    return (
      <div>
        <div className='innerContainer'>
          <h2>This is Index</h2>
          <button onClick={this.goNext}>Next</button>
        </div>
      </div>
      );
  }
}

export default Index;
```
这里点击next按钮，调用了PageGo.go方法, 此时PageGo将会渲染并跳转至second页面
+ go方法的第二个参数定义了跳转的方式，这里使用了next方式，PageGo在跳转的时候会做350ms的过渡动效；为了方便，你可以直接使用PageGo.next方法来替代go方法: PageGo.next('second', {word: 'index'})
+ go方法的第三个参数是页面间传值，可以将所需要的值传递给下一个页面，在下一个页面通过this.props.word获取到这个值

### Second

```js
class Second extends React.Component {
  static defaultProps = {
    PageTitle: 'second'
  }
  goNext = () => {
    // 使用jump方法跳转
    PageGo.jump('second/detail')
  }
  render() {
    return (
      <div>
        <div className='innerContainer'>
          <h2>This Page from {this.props.word}</h2>
          <button onClick={this.goNext}>Next</button>
        </div>
      </div>
      );
  }
}

export default Second;
```
+ 当PageGo渲染并跳转到second页面时，页面地址应为xxx.com/index.html#second，如果是正常路由的话：xxx.com/second.html
+ 在second页面中，可以从this.props中获取到上个页面传递过来的值，这里的this.props.word就是上一个页面传递过来的值
+ 再次点击second页面中的next按钮，这次使用了jump方法，jump方法是PageGo('xxx', 'current')的快捷方式，它跳转时是直接跳转，不会做过渡动效
+ 这次跳转的是second/detail页面，跳转后页面地址应为xxx.com/index.html#second/detail，如果是正常路由: xxx.com/second/detail.html

注: 在hash路由方式中，刷新任意一个页面，页面视图仍将是之前的页面，而不会重置为首页; 如果使用正常路由，你需要为这些页面创建html文件，就像[demo](https://github.com/tongbanjie/PageGo/tree/master/demo/normal)中做的那样
