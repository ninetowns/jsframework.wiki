框架主文件

基础文件，提供一些小而实用方法。

***
wx.throttle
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
***
wx.random
随机数

如果只传一个参数，则该参为最大数

@param {Integer} 最小数
@param {Integer} 最大数
@return {Integer} 随机数
wx.random(0,5);//获得0-5的随机数