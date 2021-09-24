# 登录接口

## 登录与注册

### 接口说明

传入微信login()接口获取的临时code，服务器返回一个有时限的登录token，需要客户端保存好，每次访问接口时都要将token通过http请求头发送到后端，作为登录的凭证。token中包含用户id，学号和工号（如果是学生就携带学号，教师就携带工号）。

### 提交地址

get http://localhost:8080/auth/login

### 请求参数

变量定义：

| 字段名 | 类型   | 必输 | 默认值 | 说明               |
| ------ | ------ | ---- | ------ | ------------------ |
| code   | string | 是   |        | 微信的临时登录凭证 |

请求参数示例：

```json
{
    "code":"013rdM0w3IQdSW27Xd4w3YCes30rdM0r"
}
```

### 成功返回

```json
{
    "code": 200,
    "message": "成功",
    "data": {
        "result": {
            "id": 1,
            "createTime": "2021-08-16 22:11:33",
            "updateTime": "2021-08-17 16:11:24",
            "deleted": 0,
            "openId": null,
            "sessionKey": null,
            "name": "文超",
            "infoComplete": 1,
            "gender": null,
            "avatarUrl": null,
            "nickName": null,
            "collegeId": 1,
            "majorId": 1,
            "classId": 1,
            "grade": 1,
            "studentId": "2019012617",
            "secondaryDeptId": null,
            "jobId": null
        },
        "detailInfo": {
            "college": {
                "id": 1,
                "name": "计算机学院"
            },
            "role": {
                "id": 6,
                "createTime": null,
                "updateTime": null,
                "deleted": 0,
                "name": "UNDERGRADUATE"
            },
            "major": {
                "id": 1,
                "name": "软件工程",
                "collegeId": 1
            },
            "class": {
                "id": 1,
                "name": "软工1902",
                "majorId": 1
            },
            "token": "eyJhbGciOiJIUzUxMiIsInppcCI6IkdaSVAifQ.H4sIAAAAAAAAAKtWykxRsjLUUUqtKADSZsZGBkYmZsYmtQAfoCJDGQAAAA.551tmG_v8DpA3b4bO7wzgiN6_uvD9bOqJRztWrZhyUretZZK08Tx77EyUyBmmIFvQMJXC8MKIiOplpAXn2ZpQQ"
        }
    }
}
```



## 用户信息完善接口
### 接口说明

用户信息未完善的情况不能获取登录凭证，用此接口完善用户信息

### 提交地址

put http://localhost:8080/auth/userInfoCompletion

### 请求参数

变量定义：

| 字段名          | 类型   | 必输 | 默认值 | 说明       |
| --------------- | ------ | ---- | ------ | ---------- |
| id              | int    | 是   |        | 用户id     |
| name            | string | 是   |        | 用户姓名   |
|                 |        |      |        |            |
| roleId          | int    | 是   |        | 用户角色id |
|                 |        |      |        |            |
| collegeId       | int    | 是   |        | 学院id     |
|                 |        |      |        |            |
| majorId         | int    | 是   |        | 专业id     |
| clazzName       | string | 是   |        | 班级名称   |
| grade           | int    | 是   |        | 学生年级   |
| studentId       | string | 是   |        | 学号       |
|                 |        |      |        |            |
| secondaryDeptId | string | 是   |        | 二级部门id |
| jobId           | string | 是   |        | 工号       |


请求参数示例：

```json
//完善学生类信息
{
    "name":"文超"
    ,"id":1
    ,"roleId":6
    ,"collegeId":2
   
    ,"majorId":1
    ,"clazzName":"软工1902"
    ,"grade":1
    ,"studentId":"2019012617"
}
```

* 特别说明：

	* 公共必填参数：id、name、roleId、collegeId
		* 如果一个用户有多重角色：一个用户不可能既是老师又是学生，用户角色重叠的情况只可能有以下几种：
			* 一个用户同时是**教师**又是**领导**
			* 一个用户同时是**教师**（还可以是领导）又是**管理员**（或业务员）
			* 一个用户同时是**本科生**（或研究生）又是**管理员**（或业务员）
		* 前端应该选择用户的**非管理员**角色的id上传到后端接口，比如，如果用户A的角色是上述情况2，那么前端可以选择上传的角色idz只能是：
			* 教师角色对应的id
			* 领导角色对应的id

	* 如果roleId属于student类别，以下参数必填：majorId、clazzName、grade、studentId

	* 如果roleId属于teacher类别，以下参数必填：secondaryDeptId、jobId

### 成功返回

```json
{
    "code": 200,
    "message": "成功",
    "data": {
        "result": {
            "id": 1,
            "createTime": "2021-08-16 22:11:33",
            "updateTime": "2021-09-24 16:26:00",
            "deleted": 0,
            "openId": "ofVnE4tSuvWvRiI2OnSra1kdh-5E",
            "sessionKey": "3zwZbNdXM44bvKiv62jB7w==",
            "name": "文超",
            "infoComplete": 0,
            "gender": null,
            "avatarUrl": null,
            "nickName": null,
            "collegeId": 2,
            "majorId": 1,
            "clazzName": "软工1903",
            "grade": 1,
            "studentId": "2019012617",
            "secondaryDeptId": null,
            "jobId": null,
            "isLock": 0
        },
        "detailInfo": {
            "college": {
                "id": 2,
                "name": "理学院"
            },
            "major": {
                "id": 1,
                "name": "软件工程",
                "collegeId": 1
            },
            "roleList": [
                {
                    "id": 6,
                    "createTime": null,
                    "updateTime": null,
                    "deleted": 0,
                    "name": "UNDERGRADUATE",
                    "text": "本科生"
                },
                {
                    "id": 6,
                    "createTime": null,
                    "updateTime": null,
                    "deleted": 0,
                    "name": "UNDERGRADUATE",
                    "text": "本科生"
                },
                {
                    "id": 6,
                    "createTime": null,
                    "updateTime": null,
                    "deleted": 0,
                    "name": "UNDERGRADUATE",
                    "text": "本科生"
                },
                {
                    "id": 6,
                    "createTime": null,
                    "updateTime": null,
                    "deleted": 0,
                    "name": "UNDERGRADUATE",
                    "text": "本科生"
                },
                {
                    "id": 6,
                    "createTime": null,
                    "updateTime": null,
                    "deleted": 0,
                    "name": "UNDERGRADUATE",
                    "text": "本科生"
                }
            ]
        }
    }
}
```

