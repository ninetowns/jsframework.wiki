获取cookie和设置cookie
***
   * @param   {String}  名字
   * @param   {String}  值
   * @param   {Object}  配置选项
   * @return  {String}  当只有名字时返回名字对应值

```wx.cookie("aa",1);//设置cookie值aa为1
wx.cookie("aa");//获得cookie aa值
wx.cookie("aa",1,{expires:1});//设置cookie值aa为1并且有效期为1天
wx.removeCookie("aa");