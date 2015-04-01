框架主文件

基础文件，提供一些小而实用方法。

***

### 管道节流
wx.throttle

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

###随机数
wx.random

如果只传一个参数，则该参为最大数
   * @param   {Integer}  最小数
   * @param   {Integer}  最大数
   * @return  {Integer}  随机数
```
wx.random(0,5);//获得0-5的随机数
```

###图片加载
wx.imgLoad

***
   * @param   {String}    图片地址
   * @param   {Function}  加载完后的回调方法

```
wx.imgLoad("http://imgurl",function(width,height){
   alert("加载成功")
});
```

###String和Json相互转换

wx.stringToJson

wx.jsonToString

***
   * @param   {String}  要转化的字符串
   * @param   {Boolean} 是否要进行转码
   * @return  {String}  转化后的Json对象

`wx.stringToJson("a=1&b=2");//{a:1,b:2}`

###去掉空格
wx.trim
***
   * @param   {String}  要去掉空格的字符串
   * @param   {Boolean} 是否去掉字符串中间的空格
   * @return  {String}  处理过的字符串

`wx.trim("  text  ");//text`


###获得URL中以GET方式传输的参数
wx.getParamByName
***
   * @param   {String} 要获得的参数名
   * @return  {String} 指定参数名的值

`wx.getParamByName("name");`