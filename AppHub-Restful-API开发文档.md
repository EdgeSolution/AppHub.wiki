# AppHub Restful API开发文档

# 登录
## 用户登录

# 设备管理
## 修改设备名称
### 修改设备所在的设备组<br>
`PUT`<br>
`/api/devicemgr/bygroupname`<br>
**Header**<br>
|字段|类型|描述|
|------ |------ |------ |
|accesstoken|String|用户授权token|

**Body Content**
|字段|	类型|	描述|
|------ |------ |------ |
|endpoint|	String|	设备ID|
|groupnames|	String	|设备组名称的数组|

**Success 200**
|字段|	类型|	描述|
|------ |------ |------ |
|status|String|	return CHANGED.|

**Success-Response:**<br>
`{ status: "CHANGED"}`

# 设备组管理
