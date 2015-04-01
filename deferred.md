用以解决回调地狱，参照Promise/A规范
***
   * @name    deferred
   * @return  {Object}  Promise对象

```
wx.deferred().then(function(next){
  next();//执行下一个
}).then(function(next){
});
```