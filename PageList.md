The pageList parameter is an object, just like the object export below。
Each value in the object has its corresponding page component
PageGo will render the corresponding page component according to the key at runtime.

```js
import Index from '../pages/Index'
import Second from '../pages/Second'

export default {
  "index": Index,
  "detail": Second
}
```

You can also load page components on demand using the Dynamic Imports method.
```js
export default {
  "index": function(){
    // Through dynamic import, webpack will be packaged as a chunk package for asynchronous loading.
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