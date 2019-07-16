你需要为你的页面组件设置页面属性，例如页面标题；

+ 如果你的页面组件是class组件这些值设置在defaultProps下
+ 如果你的页面组件是函数组件，那么你需要为函数组件设置一个子属性hookPage，例如
 ```js
   function Index(){
     return(<div><div className='innerContainer'></div></div>)
   }
   Hook.hookPage = {
    // 其作用与defaultProps下设置PageTitle一样
     PageTitle: 'hook'
   }
 ```

defaultProps接受这些页面属性
+ PageTitle, 必须,设置页面标题
+ PreLoad, 预加载页面, 接受页面引用列表的key值或者它们组成的数组; 
  1. 在设置这个选项前请先确定你的页面引用列表是一个异步引用列表，例如Dynamic Imports方式的;
  2. 在按需加载模式下，当渲染完当前页面时，为了获得更快的浏览体验，你可以设置这个选项，将用户可能浏览的页面提前加载进来；
+ PageSwipeBack, 当前页面是否支持手势滑动返回, 默认false。
+ RestoreState, 当前页面组件是否支持state恢复, 默认false(函数页面组件不支持这个设置)。