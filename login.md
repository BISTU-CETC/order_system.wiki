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

put http://localhost:8080/auth/userInfoCompletion/{roleCase}

roleCase可选值：teacher | student

### 请求参数

变量定义：

| 字段名            | 类型   | 必输     | 默认值 | 说明                       |
| ----------------- | ------ | -------- | ------ | -------------------------- |
| id                | int    | 是       |        | 用户id                     |
| name              | string | 是       |        | 真实姓名                   |
| roleId            | int    | 是       |        | 用户角色id(具体查看字典表) |
| collegeName       | string | 是       |        | 学院名称                   |
|                   |        |          |        |                            |
| majorName         | string | 学生必输 |        | 专业名称                   |
| className         | string | 学生必输 |        | 班级名称                   |
| grade             | int    | 学生必输 |        | 年纪号                     |
| studentId         | string | 学生必输 |        | 学号                       |
|                   |        |          |        |                            |
| jobId             | string | 教师必输 |        | 工号                       |
| secondaryDeptName | string | 教师必输 |        | 二级部门名称               |


请求参数示例：

```json
//完善教师类信息
{
    "name":"张三"
    ,"id":1
    ,"collegeName":"计算机学院"
    ,"roleId":3
    ,"secondaryDeptName":"计算机系"
    ,"jobId":"2830947298"
}

//完善学生类信息
{
    "name":"张三"
    ,"id":1
    ,"collegeName":"计算机学院"
    ,"roleId":6
    ,"majorName":"软件工程"
    ,"className":"软工1902"
    ,"grade":1
    ,"studentId":"2019010433"
}
```

### 成功返回

```json
{
    "code": 200,
    "message": "成功",
    "data": null
}
```

