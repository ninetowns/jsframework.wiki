框架主文件

基础文件，提供一些小而实用方法。



### 管道节流
用于mouseover等调用频繁的优化处理
***
   * @param   {Function}  真正用于执行的方法
   * @param   {Integer}   延时
   * @return  {Function}  节流方法


```
var t = wx.throttle(function(){getUrl="";},3000);
t();//3秒后将getUrl设置为空
```