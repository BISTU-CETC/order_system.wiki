# 登录接口

## 登录与注册

### 接口说明

传入微信login()接口获取的临时code，服务器返回一个有时限的登录token，需要客户端保存好，每次访问接口时都要将token通过http请求头发送到后端，作为登录的凭证。token中包含用户id，学号和工号（如果是学生就携带学号，教师就携带工号）。

### 提交地址

post http://localhost:8080/auth/login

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
        "collegeName": "计算机学院",
        "jobId": 2830947298,
        "role": "OPERATOR",
        "secondaryDeptName": "计算机系",
        "createTime": "2021-08-16 22:11:33",
        "infoComplete": 1,
        "name": "张三",
        "updateTime": "2021-08-17 16:11:24",
        "id": 1,
        "token": "eyJhbGciOiJIUzUxMiIsInppcCI6IkdaSVAifQ.H4sIAAAAAAAAAKtWKi4pTUnNK_FMUbLKK83J0VHKyk8CcYwsjA0sTcyNLC10lDKBfEMdpdSKAiBtZmRpZGlpZGpaCwCTucSUPQAAAA.vjsI1fRmEe6q6tr_JHl84jfyIcw88-G89P9QK_53Iq4tpd5M3FhohJuaY4G5MJ5Kt840-05YXH5aceZgfSNBKQ"
    }
}
```

###  可能出现错误

| 错误码 | 错误信息            | 说明                                                         |
| ------ | ------------------- | ------------------------------------------------------------ |
| 101    | 用户信息未完善      | 必要的用户信息还没完善，所以不返回登录token，只有完善信息后才能获取登录token |
| 104    | 无效的 oauth_code   | 微信的临时登录code凭证已经过了时效或格式错误                 |
| 105    | oauth_code 已被使用 | 该微信的临时登录code凭证已经登录过一次，不能被再次使用       |

## 用户信息完善接口
### 接口说明

用户信息未完善的情况不能获取登录凭证，用此接口完善用户信息

### 提交地址

post http://localhost:8080/auth/userInfoCompletion

### 请求参数

变量定义：

| 字段名            | 类型   | 必输     | 默认值 | 说明         |
| ----------------- | ------ | -------- | ------ | ------------ |
| id                | int    | 是       |        | 用户id       |
| name              | string | 是       |        | 真实姓名     |
| role              | string | 是       |        | 用户角色     |
| collegeName       | string | 是       |        | 学院名称     |
|                   |        |          |        |              |
| majorName         | string | 学生必输 |        | 专业名称     |
| className         | string | 学生必输 |        | 班级名称     |
| grade             | int    | 学生必输 |        | 年纪号       |
| studentId         | int    | 学生必输 |        | 学号         |
|                   |        |          |        |              |
| jobId             | int    | 教师必输 |        | 工号         |
| secondaryDeptName | string | 教师必输 |        | 二级部门名称 |


请求参数示例：

```json
//完善教师类信息
{
    "name":"张三"
    ,"id":"1"
    ,"collegeName":"计算机学院"
    ,"role":"1"
    ,"secondaryDeptName":"计算机系"
    ,"jobId":"2830947298"
}

//完善学生类信息
{
    "name":"张三"
    ,"id":"1"
    ,"collegeName":"计算机学院"
    ,"role":"5"
    ,"majorName":"软件工程"
    ,"className":"软工1902"
    ,"grade":"1"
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

###  可能出现错误

| 错误码 | 错误信息         | 说明                         |
| ------ | ---------------- | ---------------------------- |
| 103    | 此id用户未注册   | 用户在小程序中还没有注册过   |
| 102    | 前端数据缺失     | 前端缺少了必要的参数         |
| 106    | 用户信息无需完善 | 用户信息已经完善了，无需完善 |