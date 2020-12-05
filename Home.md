# 在线日程管理 API 文档

> 2020 年 12 月 5 日，移除清单表 id，清单项直接通过记事 id 连接到记事，单独清单方法废弃，所有清单相关操作通过记事 API 进行。
>
> 2020 年 12 月 3 日，修正管理员 api 拼写错误，变更修改用户信息提交值。
>
> 2020 年 12 月 2 日，修正清单项完成状态类型为布尔值，添加管理员相关 api。
>
> 2020 年 11 月 30 日 ，增加属性数量限制，移除清单标题属性，变更清单字段（todo_new_list -> todo_list）。
>
> 2020 年 11 月 26 日 ，修改“用户修改密码”接口，添加“管理员修改用户密码”接口。
>
> 2020 年 11 月 25 日 ，完成第一版 API 文档。

# 功能

## 总状态

```json
{
    "code": "OK|ERROR", 
    "message": "", 
    "data": []
}
```

### 属性数量限制

- 标签默认最多设置10个，升级后最多20个；
  - 单个标签最多10个中文字符或20个英文字符。
- 单个清单中清单项最多10个，升级后最多20个；
  - 单个清单项名称最多20中文字符或40英文字符。

- 单个用户最多10个日程，升级后最多20个；
  - 日程名最多20个中文字符或40个英文字符。
- 单个用户最多10个记事，升级后最多20个；
  - 记事标题最多20个中文字符或40个英文字符；
  - 记事备注最多200个中文字符或400个英文字符。

## 登录/注册

### 登录

API：`api/user/login`

方法：`POST`

参数：

- account：账户（邮箱地址），字符串
- key：密码，字符串

返回数据：

```json
{
    "code": "OK|ERROR",
    "message": "登录成功|登录失败",
    "data": 1
}
```

注：成功则 data 直接返回 user id。

### 注册

API：`api/user/register`

方法：`POST`

参数：

- account：账户（邮箱地址），字符串（唯一）
- key：密码，字符串

返回数据：

```json
{
    "code": "OK|ERROR",
    "message": "注册成功|注册失败",
    "data": 1
}
```

注：成功则 data 直接返回 user id。

### 用户修改密码

API：`api/user`

方法：`PUT`

参数：

- user_id：用户 id，数字
- old_key：原密码，字符串
- new_key：新密码，字符串

返回数据：

```json
{
    "code": "OK|ERROR",
    "message": "修改密码成功|修改密码失败",
    "data": []
}
```

## 日程

### 新建日程

API：`api/schedule`

方法：`POST`

参数：

- user_id：用户 id，数字
- schedule_name：日程名称，字符串
- start_point：开始字段，时间或数字
- cur_point：当前字段，时间或数字
- end_point：结束字段，时间或数字
- point_unit：字段单位，字符串
- bar_color：进度条颜色，字符串（"#000000"）
- pin_flag：固定标记，布尔值（true/false）

返回数据：

```json
{
    "code": "OK|ERROR",
    "message": "新建日程成功|新建日程失败",
    "data": 1
}
```

注：成功则 data 直接返回 schedule_id。

### 获取日程

API：`api/schedule`

方法：`GET`

参数：

- user_id：用户 id，数字
- schedule_id：日程 id，数字

返回数据：

```json
{
    "code": "OK|ERROR",
    "message": "获取日程成功|获取日程失败", 
    "data": {
        "schedule_id": 1, 
        "schedule_name": "name", 
        "start_point": "1", 
        "cur_point": "2", 
        "end_point": "3", 
        "point_unit": "unit", 
        "bar_color": "#000000", 
      	"pin_flag": false,
      	"delete_flag": false,
        "modify_time": "2020/11/25 18:02:00"
    }
}
```

### 获取日程列表

API：`api/schedule/list`

方法：`GET`

参数：

- user_id：用户 id，数字
- status_flag: 标记字段，字符串（枚举）
  - ""，留空表示默认获取所有
  - "pin"，固定的日程，`pin_flag=true & delete_flag=false`
  - "nopin"，未固定的日程，`pin_flag=false & delete_flag=false`
  - "delete"，已回收的日程，`delete_flag=true` 

返回数据：

```json
{
    "code": "OK|ERROR", 
    "message": "获取日程列表成功|获取日程列表失败", 
    "data": [
        {
            "schedule_id": 1, 
            "schedule_name": "name1", 
            "start_point": "1", 
            "cur_point": "2", 
            "end_point": "3", 
            "point_unit": "unit", 
            "bar_color": "#000000", 
            "pin_flag": false, 
          	"delete_flag": false,
            "modify_time": "2020/11/25 18:02:00"
        }, 
        {
            "schedule_id": 2, 
            "schedule_name": "name2", 
            "start_point": "1", 
            "cur_point": "2", 
            "end_point": "3", 
            "point_unit": "unit", 
            "bar_color": "#000000", 
            "pin_flag": true, 
          	"delete_flag": false,
            "modify_time": "2020/11/25 17:02:00"
        }
    ]
}
```

### 修改日程

API：`api/schedule`

方法：`PUT`

参数：

- user_id：用户 id，数字
- schedule_id：日程 id，数字
- schedule_name：日程名称，字符串
- start_point：开始字段，时间或数字
- cur_point：当前字段，时间或数字
- end_point：结束字段，时间或数字
- point_unit：字段单位，字符串
- bar_color：进度条颜色，字符串（#000000）
- pin_flag：固定标记，布尔值（true/false）
- delete_flag：回收标记，布尔值（true/false）

返回数据：

```json
{
    "code": "OK|ERROR",
    "message": "修改日程成功|修改日程失败",
    "data": []
}
```

### 删除日程

API：`api/schedule`

方法：`DELETE`

参数：

- user_id：用户 id，数字
- schedule_id：日程 id，数字
- recycle_bin：是否入回收站标记，布尔值（true/false）

返回数据：

```json
{
    "code": "OK｜ERROR", 
    "message": "移入回收站成功｜删除日程成功｜删除日程失败", 
    "data": []
}
```

注：`recycle_bin` 为 true 时放入回收站，为 false 时彻底删除。

## 记事

### 新建记事

API：`api/note`

方法：`POST`

参数：

- user_id：用户 id，数字
- note_title：记事标题，字符串
- remarks：备注字段，字符串
- pin_flag：固定标记，布尔值（true/false）
- tag_id：标签 id，数字
- todo_list：所有清单项内容，字符串
  - 以 `#` 对清单项进行分割，如 `购买牛奶,1#购买蔬菜,0` 为两个清单项
  - `,1`表示该清单项已完成
  - `,0`表示该清单项未完成

返回数据：

```json
{
    "code": "OK|ERROR",
    "message": "新建记事成功|新建记事失败",
    "data": 1
}
```

注：成功则 data 直接返回 note_id。

### 获取记事

API：`api/note`

方法：`GET`

参数：

- user_id：用户 id，数字
- note_id：记事 id，数字

返回数据：

```json
{
    "code": "OK|ERROR",
    "message": "获取记事成功|获取记事失败", 
    "data": {
        "note_id": 1, 
        "note_title": "title", 
        "remarks": "remarks", 
      	"tag_id": 1,
        "pin_flag": false, 
        "delete_flag": false, 
        "modify_time": "2020/11/25 18:02:00",
        "todo_list": [
            {
                "todo_item_id": 1, 
                "todo_item_name": "name", 
                "todo_item_status": true, 
                "todo_item_init_time": "2020/11/25 18:02:00", 
                "todo_item_modify_time": "2020/11/25 18:02:00"
            }, 
            {
                "todo_item_id": 1, 
                "todo_item_name": "name", 
                "todo_item_status": true, 
                "todo_item_init_time": "2020/11/25 18:02:00", 
                "todo_item_modify_time": "2020/11/25 18:02:00"
            }
        ]
    }
}
```

### 获取记事列表

API：`api/note/list`

方法：`GET`

参数：

- user_id：用户 id，数字
- tag_id：标签 id，数字（0 表示任意标签）
- status_flag: 标记字段，字符串（枚举）
  - ""，留空表示默认获取所有
  - "pin"，固定的记事，`pin_flag=true & delete_flag=false`
  - "nopin"，未固定的记事，`pin_flag=false & delete_flag=false`
  - "delete"，已回收的记事，`delete_flag=true` 

返回数据：

```json
{
	"code": "OK|ERROR",
	"message": "获取记事列表成功|获取记事列表失败",
	"data": [
        {
			"note_id": 1,
			"note_title": "title",
			"remarks": "remarks",
			"tag_id": 1,
			"pin_flag": false,
			"delete_flag": false,
			"modify_time": "2020/11/25 18:02:00",
			"todo_list": [{
					"todo_item_id": 1,
					"todo_item_name": "name",
					"todo_item_status": true,
					"todo_item_init_time": "2020/11/25 18:02:00",
					"todo_item_modify_time": "2020/11/25 18:02:00"
				},
				{
					"todo_item_id": 1,
					"todo_item_name": "name",
					"todo_item_status": true,
					"todo_item_init_time": "2020/11/25 18:02:00",
					"todo_item_modify_time": "2020/11/25 18:02:00"
				}
			]
		},
		{
			"note_id": 1,
			"note_title": "title",
			"remarks": "remarks",
			"tag_id": 1,
			"pin_flag": false,
			"delete_flag": false,
			"modify_time": "2020/11/25 18:02:00",
			"todo_list": [{
					"todo_item_id": 1,
					"todo_item_name": "name",
					"todo_item_status": true,
					"todo_item_init_time": "2020/11/25 18:02:00",
					"todo_item_modify_time": "2020/11/25 18:02:00"
				},
				{
					"todo_item_id": 1,
					"todo_item_name": "name",
					"todo_item_status": true,
					"todo_item_init_time": "2020/11/25 18:02:00",
					"todo_item_modify_time": "2020/11/25 18:02:00"
				}
			]
		}
	]
}
```

### 修改记事

API：`api/note`

方法：`PUT`

参数：

- user_id：用户 id，数字
- note_id：记事 id，数字
- note_title：记事标题，字符串
- remarks：备注字段，字符串
- tag_id：标签 id，数字
- pin_flag：固定标记，布尔值（true/false）
- delete_flag：回收标记，布尔值（true/false）
- todo_list：所有清单项内容，字符串
  - 以 `#` 对清单项进行分割，如 `购买牛奶,1#购买蔬菜,0` 为两个清单项
  - `,1`表示该清单项已完成
  - `,0`表示该清单项未完成

返回数据：

```json
{
    "code": "OK|ERROR",
    "message": "修改记事成功|修改记事失败",
    "data": []
}
```

### 删除记事

API：`api/note`

方法：`DELETE`

参数：

- user_id：用户 id，数字
- note_id：日程 id，数字
- recycle_bin：是否入回收站标记，布尔值（true/false）

返回数据：

```json
{
    "code": "OK｜ERROR", 
    "message": "移入回收站成功｜删除记事成功｜删除记事失败", 
    "data": []
}
```

注：`recycle_bin` 为 true 时放入回收站，为 false 时彻底删除。

## 清单

### 新建清单

~~API：`api/todo`~~

方法：`POST`

参数：

- user_id：用户 id，数字
- note_id：记事 id，数字
- todo_list：所有清单项内容，字符串
  - 以 `#` 对清单项进行分割，如 `购买牛奶,1#购买蔬菜,0` 为两个清单项
  - `,1`表示该清单项已完成
  - `,0`表示该清单项未完成

返回数据：

返回数据：

```json
{
    "code": "OK|ERROR",
    "message": "新建清单成功|新建清单失败",
    "data": 1
}
```

注：成功则 data 直接返回 todo_id。~~

### 获取清单

~~API：`api/todo`~~

方法：`GET`

参数：

- user_id：用户 id，数字
- note_id：记事 id，数字

返回数据：

```json
{
    "code": "OK|ERROR", 
    "message": "获取清单成功|获取清单失败", 
    "data": {
        "note_id": 1,  
        "init_time": "2020/11/25 18:02:00",  
        "todo_list": [
            {
                "todo_item_id": 1, 
                "todo_item_name": "name", 
                "todo_item_status": true, 
                "todo_item_init_time": "2020/11/25 18:02:00", 
                "todo_item_modify_time": "2020/11/25 18:02:00"
            }, 
            {
                "todo_item_id": 1, 
                "todo_item_name": "name", 
                "todo_item_status": true, 
                "todo_item_init_time": "2020/11/25 18:02:00", 
                "todo_item_modify_time": "2020/11/25 18:02:00"
            }
        ]
    }
}
```

### 修改清单

~~API：`api/todo~`~~

方法：`PUT`

参数：

- user_id：用户 id，数字
- note_id：记事 id，数字
- todo_list：所有清单项内容，字符串
  - 以 `#` 对清单项进行分割，如 `购买牛奶,1#购买蔬菜,0` 为两个清单项
  - `,1`表示该清单项已完成
  - `,0`表示该清单项未完成

返回数据：

```json
{
    "code": "OK|ERROR", 
    "message": "修改清单成功|修改清单失败", 
    "data": []
}
```

注：对于清单项的修改，在点击保存按钮后进行统一提交，而非单独操作。

### 删除清单

~~API：`api/todo~`~~

方法：`DELETE`

参数：

- user_id：用户 id，数字
- note_id：记事 id，数字

返回数据：

```json
{
    "code": "OK|ERROR", 
    "message": "删除清单成功|删除清单失败", 
    "data": []
}
```

### 修改清单项

~~API：`api/todo/item~~`

方法：`PUT`

参数：

- user_id：用户 id，数字
- note_id：清单 id，数字
- todo_item_id：清单项 id，数字
- todo_item_name：清单项名称，字符串
- todo_item_status：清单项完成状态，布尔值（true/false）

返回数据：

```json
{
    "code": "OK|ERROR",
    "message": "修改清单项成功|修改清单项失败",
    "data": []
}
```

### 删除清单项

~~API：`api/todo/item~`~~

方法：`DELETE`

参数：

- user_id：用户 id，数字
- note_id：记事 id，数字
- todo_item_id：清单项 id，数字

返回数据：

```json
{
    "code": "OK|ERROR", 
    "message": "删除清单项成功|删除清单项失败", 
    "data": []
}
```

## 标签

### 新建标签

API：`api/tag`

方法：`POST`

参数：

- user_id：用户 id，数字
- tag_title：标签名，字符串

返回数据：

```json
{
    "code": "OK|ERROR",
    "message": "新建标签成功|新建标签失败",
    "data": 1
}
```

注：成功则 data 直接返回 tag_id。

### 获取标签列表

API：`api/tag/list`

方法：`GET`

参数：

- user_id：用户 id，数字

返回数据：

```json
{
    "code": "OK|ERROR", 
    "message": "获取标签列表成功|获取标签列表失败", 
    "data": [
        {
            "tag_id": 1, 
            "tag_title": "title", 
            "modify_time": "2020/11/25 18:02:00"
        }, 
        {
            "tag_id": 2, 
            "tag_title": "title", 
            "modify_time": "2020/11/25 18:02:00"
        }
    ]
}
```

### 修改标签

API：`api/tag`

方法：`PUT`

参数：

- user_id：用户 id，数字
- tag_id：记事 id，数字
- tag_title：标签名，字符串

返回数据：

```json
{
    "code": "OK|ERROR", 
    "message": "修改清单成功|修改清单失败", 
    "data": []
}
```

### 删除标签

API：`api/tag`

方法：`DELETE`

参数：

- user_id：用户 id，数字
- tag_id：记事 id，数字

返回数据：

```json
{
    "code": "OK|ERROR",
    "message": "删除标签成功|删除标签失败", 
    "data": []
}
```

## 搜索

### 搜索日程与记事

API：`api/search/`

方法：`GET`

参数：

- key：关键词，字符串

返回数据：

```json
{
    "code": "OK|ERROR",
    "message": "获取搜索结果成功|获取搜索结果失败", 
    "data": {
        "schedule_data": [
            {
                "schedule_id": 1, 
                "schedule_name": "name1", 
                "start_point": "1", 
                "cur_point": "2", 
                "end_point": "3", 
                "point_unit": "unit", 
                "bar_color": "#000000", 
                "pin_flag": false, 
                "delete_flag": false, 
                "modify_time": "2020/11/25 18:02:00"
            }, 
            {
                "schedule_id": 2, 
                "schedule_name": "name2", 
                "start_point": "1", 
                "cur_point": "2", 
                "end_point": "3", 
                "point_unit": "unit", 
                "bar_color": "#000000", 
                "pin_flag": true, 
                "delete_flag": false, 
                "modify_time": "2020/11/25 17:02:00"
            }
        ], 
        "note_data": [
            {
                "note_id": 1, 
                "note_title": "title", 
                "todo_id": 1, 
                "remarks": "remarks", 
                "tag_id": 1, 
                "pin_flag": false, 
                "delete_flag": false, 
                "modify_time": "2020/11/25 18:02:00"
            }, 
            {
                "note_id": 2, 
                "note_title": "title", 
                "todo_id": 2, 
                "remarks": "remarks", 
                "tag_id": 2, 
                "pin_flag": false, 
                "delete_flag": false, 
                "modify_time": "2020/11/25 18:02:00"
            }
        ]
    }
}
```

注：默认不搜索回收站中信息。

## 管理员

### 获取用户

API：`api/admin/user/`

方法：`GET`

参数：

- user_name，即搜索邮箱，字符串

返回数据：

```json
{
    "code":"OK|ERROR",
    "message":"获取用户信息成功|获取用户信息失败",
    "data":{
        "user_id":1,
        "account":"title",
        "key":"password",
        "schedule_num":10,
        "note_num":10
    }
}
```

备注：此方法用于管理员搜索某一特定用户。

### 获取用户列表

API：`api/admin/user/list`

方法：`GET`

参数：

- start_num：开始数，数字
- end_num：结束数，数字

备注：将用户以 id 从小到大进行排列，开始数与结束数来界定需要获取的用户区间，如开始数和结束数设为1和10，则获取 id 从小到大的前十个用户信息。

返回数据：

```json
{
    "code":"OK|ERROR",
    "message":"获取用户列表成功|获取用户列表失败",
    "data":{
        "start_num":1,
        "end_num":10,
        "user_list":[
            {
                "user_id":1,
                "account":"title",
                "key":"password",
                "schedule_num":10,
                "note_num":10
            },
            {
                "user_id":2,
                "account":"title2",
                "key":"password2",
                "schedule_num":10,
                "note_num":10
            }
        ]
    }
}
```

### 修改用户信息

API：`api/admin/user`

方法：`PUT`

参数：

- user_id：用户 id，数字
- key：密码，字符串（允许为空，`""`则不修改）
- schedule_num：日程上限，数字（`-1`则不修改）
- note_num：记事上限，数字（`-1`则不修改）

返回数据：

```json
{
    "code": "OK|ERROR",
    "message": "修改用户信息成功|修改用户信息失败",
    "data": []
}
```

注：可通过此 api 更新密码，调整日程和记事上限。