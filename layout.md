页面组件有其约定的页面布局
```js
 render() {
    return (
      <div>
        <div className='innerContainer'>
          <h2>In this page, there is a Head and Footer</h2>
          <button onClick={this.goNext}>Next</button>
        </div>
      </div>
      );
  }
```
+ 首先页面组件最外围是一个div, 在这个div下需要在写一个class为innerContainer的div, 这样你的页面主要内容可以放在innerContainer中了
+ innerContainer是absolute布局，默认是撑满整个屏幕的，你可以设置top或bottom来控制这块区域的位置大小

当你页面有固定header或者footer时(不随页面滚动而滑动)，你可以这么设置
```js
  render() {
    return (
      <div>
        <header style={{height: '44px'}}>
        </header>
        <div className='innerContainer' style={{top: '44px', bottom: '52px'}}>
          <h2>In this page, there is a Head and Footer</h2>
          <button onClick={this.goNext}>Next</button>
        </div>
        <footer className='footerContainer' style={{height: '52px'}}>Footer</footer>
      </div>
      );
  }
```
+ 需要设置header时，在innerContainer前放入header，并设定innerContainer的top为header的高度
+ 需要设置footer时，首先将class设置为footerContainer，并设定innerContainer的bottom为footer的高度
