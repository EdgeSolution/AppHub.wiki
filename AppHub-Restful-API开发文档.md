# AppHub Restful API开发文档

# 登录
## 用户登录

# 设备管理
## 修改设备名称
修改设备所在的设备组
<table><tr><td bgcolor=#FF00FF>背景色的设置是按照十六进制颜色值：#7FFFD4</td></tr></table>
<table><tr><td bgcolor=#FF83FA>背景色的设置是按照十六进制颜色值：#FF83FA</td></tr></table>
<table><tr><td bgcolor=#D1EEEE>背景色的设置是按照十六进制颜色值：#D1EEEE</td></tr></table>
<table><tr><td bgcolor=#C0FF3E>背景色的设置是按照十六进制颜色值：#C0FF3E</td></tr></table>
<table><tr><td bgcolor=#54FF9F>背景色的设置是按照十六进制颜色值：#54FF9F</td></tr></table>
<font color=red>我是红色</font>
<font color=#008000>我是绿色</font>
<font color=Blue>我是蓝色</font>

PUT<br>
/api/devicemgr/bygroupname
Header
字段	类型	描述
accesstoken	String	
用户授权token

Body Content
字段	类型	描述
endpoint	String	
设备ID

groupnames	String	
设备组名称的数组

Success 200
字段	类型	描述
status	String	
return CHANGED.

Success-Response:
{ status: "CHANGED"}

# 设备组管理
