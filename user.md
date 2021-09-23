# 用户管理接口

## 用户查询接口

### 接口说明

用户后台管理系统查询用户，该接口只有**管理员**和**业务员**能访问。

### 提交地址

get http://localhost:8080/users

### 请求参数

变量定义：

| 字段名            | 类型   | 必输 | 默认值 | 说明                                            |
| ----------------- | ------ | ---- | ------ | ----------------------------------------------- |
| size              | int    | 否   | 10     | 如果要分页，传入分页大小                        |
| current           | int    | 否   | 1      | 如果要分页，传入目标页码                        |
|                   |        |      |        |                                                 |
| roleCategory      | string | 是   |        | 选择要查询的用户分类，"student"/"teacher"/"all" |
| name              | string | 否   | ""     | 用户姓名                                        |
| studentId         | string | 否   | ""     | 学号                                            |
| clazzName         | string | 否   | ""     | 班级名称                                        |
| majorName         | string | 否   | ""     | 专业名称                                        |
| jobId             | string | 否   | ""     | 工号                                            |
| secondaryDeptName | string | 否   | ""     | 二级部门名称                                    |

特别说明：

roleCategory告诉服务器要查询的用户种类，如果传入"all"， 表示查询范围包含所有用户；如果传入"student"，那么查询用户的范围是：本科生、研究生；如果传入"teacher"，那么查询用户的范围是：教师、二级部门领导、院级领导、业务员、管理员；

* 如果要查询学生类的用户，请选传以下参数：name、studentId、clazzName、majorName；

* 如果要查询教师类的用户，请选传以下参数：name、jobId、secondaryDeptName；

* 如果要查询所有类型的用户，请选传以下参数：name、jobId/student（二选一或传入两个参数，后者要求两个参数一致）；

请求参数示例：

```json
{
      size: 20,
      current: 1,

      roleCategory: "student",
      name: "wc",
      majorName: "软件",
      clazzName: "软工",
      studentId: "20190",
}

{
      size: 20,
      current: 1,

      roleCategory: "teacher",
      name: "wc",
      secondaryDeptName: "计算",
      jobId: "8943"
}

{
      size: 20,
      current: 1,

      roleCategory: "all",
      name: "wc",
      jobId: "323423",
}
```

### 成功返回

```json
{
    "code": 200,
    "message": "成功",
    "data": {
        "result": [
            {
                "result": {
                    "id": 11,
                    "createTime": "2021-08-16 22:11:33",
                    "updateTime": "2021-08-16 22:11:33",
                    "deleted": 0,
                    "openId": "a;sjdfla;sdjfl;asj",
                    "sessionKey": "ja;lsdjf;lasdjf",
                    "name": "test4",
                    "infoComplete": 1,
                    "gender": null,
                    "avatarUrl": null,
                    "nickName": null,
                    "collegeId": 1,
                    "majorId": 1,
                    "classId": 1,
                    "grade": 1,
                    "studentId": "2342342342",
                    "secondaryDeptId": null,
                    "jobId": null,
                    "isLock": 0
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
                        "name": "UNDERGRADUATE",
                        "text": "本科生"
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
                    }
                }
            }, {
                ...
            }, {
                ...
            }
        ],
        "detailInfo": {
            "current": 2,
            "total": 9,
            "hitCount": false,
            "pages": 3,
            "size": 3,
            "searchCount": true,
            "orders": []
        }
    }
}

```



## 锁定/解封用户账号

### 接口说明

用于锁定或解封用户账号

### 提交地址

put http://localhost:8080/lock/{id}/{status}

### 请求参数

变量定义：

| 字段名            | 类型   | 必输     | 默认值 | 说明                       |
| ----------------- | ------ | -------- | ------ | -------------------------- |
| id                | int    | 是       |        | 用户id                     |
| status            | int    | 是       |        | 1表示锁定，0表示解锁       |

### 成功返回

```json
{
    "code": 200,
    "message": "成功",
    "data": null
}
```

