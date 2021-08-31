# 工单接口

## 查询工单分页数据

### 接口说明

返回指定用户已提交的工单列表，支持根据工单标题模糊查询

### 提交地址

post http://localhost:8080/workOrder/list

### 请求参数

变量定义：

| 字段名  | 类型   | 必输 | 默认值 | 说明                         |
| ------- | ------ | ---- | ------ | ---------------------------- |
| size    | int    | 否   | 10     | 页记录数                     |
| current | int    | 否   | 1      | 页数                         |
| title   | string | 否   | NULL   | 工单标题（可以是标题一部分） |

请求参数示例：

```json
{
    "size":5,
    "current":1,
    "title":"测试工单"
}
```

### 成功返回

```json
{
    "code": 200,
    "message": "成功",
    "data": {
        "total": 1,
        "current": 1,
        "size": 10,
        "records": [
            {
                "id": 4,
                "isExamined": 0,
                "initiatorId": null,
                "flowId": 1,
                "title": "测试工单4",
                "createTime": "2021-08-16 14:11:33",
                "updateTime": "2021-08-16 14:11:33",
                "attachment": null,
                "attachmentName": "info.docx",
                "status": 0,
                "content": "申请GPU",
                "deleted": null,
                "studentId": "2019010433",
                "jobId": null,
                "initiatorName": "文超",
                "flowName": "test flow",
                "attachmentUrl": "http://127.0.0.1:8080/attachment/info.docx",
                "size": 10,
                "current": 1
            }
        ]
    }
}
```

## 上传工单附件接口

### 接口说明

上传工单附件的接口

### 提交地址

post http://localhost:8080/workOrder/attachment/工单id

### 请求参数

参数说明：附件放在HTTP请求体中，只能是单个最大16M文件，HTTP的MIME类型是：`multipart/form-data`

| 字段名     | 类型 | 必输 | 默认值 | 说明 |
| ---------- | ---- | ---- | ------ | ---- |
| attachment | 文件 | 是   |        | 附件 |


Http请求报文参考：

```http
POST /workOrder/attachment/4 HTTP/1.1
token: eyJhbGciOiJIUzUxMiIsInppcCI6IkdaSVAifQ.H4sIAAAAAAAAAKtWKi4pTUnNK_FMUbLKK83J0VHKyk8CcYwsjA0sTcyNLC10lDKBfEMdpdSKAiBtZmxgbGBgZmJcCwAQ1GLIPQAAAA.aRGjRBSjqVOnjMQfuBHe4kYaC7MzmLIXaWTiv8v0KoOhieTbRGc-wcikhPDgpsqYDKsB69-_f18_8FFXHBsEmg
User-Agent: PostmanRuntime/7.28.3
Accept: */*
Postman-Token: 23606f71-3823-4cf5-ae08-381759ed9035
Host: localhost:8080
Accept-Encoding: gzip, deflate, br
Connection: keep-alive
Content-Type: multipart/form-data; boundary=--------------------------690936182950273531198291
Content-Length: 3689648
 
----------------------------690936182950273531198291
Content-Disposition: form-data; name="attachment"; filename="试着忘记.mp3"; filename*="UTF-8''%E8%AF%95%E7%9D%80%E5%BF%98%E8%AE%B0.mp3"
<试着忘记.mp3>
----------------------------690936182950273531198291--
```

### 成功返回

```json
{
    "code": 200,
    "message": "成功",
    "data": null
}
```

## 下载工单附件接口

### 接口说明

使用工单的id下载工单附件

### 提交地址

get http://localhost:8080/workOrder/attachment/工单id

### 请求参数

无

### 成功返回

下载附件

## 提交工单接口

### 接口说明

用户提交工单入口

### 提交地址

post http://localhost:8080/workOrder/submission

### 请求参数

变量定义：

| 字段名      | 类型   | 必输 | 默认值 | 说明                 |
| ----------- | ------ | ---- | ------ | -------------------- |
| initiatorId | int    | 是   |        | 工单发起者Id         |
| flowId      | int    | 是   |        | 工单对应的流程Id     |
| content     | string | 是   |        | 对工单需求的详细说明 |
| title       | string | 是   |        | 工单标题             |

请求参数示例：

```json
{
    "initiatorId":5,
    "flowId":1,
    "content":"具体内容神略",
    "title":"申请xxx工单"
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

## 查看工单详情

### 接口说明

用户点击工单列表中的某一个工单，调用此接口获取工单详细信息，接口返回工单发起用户的详细信息，工单流程详细信息，及工单本身信息。注意，不会返回工单附件二进制文件，如果工单没有附件，那么attachmentName字段为null。

### 提交地址

post http://localhost:8080/workOrder/detail

### 请求参数

变量定义：

| 字段名      | 类型 | 必输 | 默认值 | 说明           |
| ----------- | ---- | ---- | ------ | -------------- |
| workOrderId | int  | 是   |        | 要查询的工单Id |


请求参数示例：

```json
{
    "workOrderId":9
}
```

### 成功返回

```json
{
    "code": 200,
    "message": "成功",
    "data": {
        "flowNodeId": 3,
        "initiator": {
            "studentId": 2019012617,
            "collegeName": "计算机学院",
            "role": "UNDERGRADUATE",
            "createTime": "2021-08-16 22:11:33",
            "grade": 1,
            "name": "文超",
            "className": "软工1902",
            "updateTime": "2021-08-17 16:11:24",
            "majorName": "软件工程",
            "id": 1
        },
        "initiatorId": 1,
        "updateTime": "2021-08-30 15:30:55",
        "title": "申请GPU2",
        "isFinished": 1,
        "content": "申请xxx型号GPU使用2周",
        "deleted": 0,
        "createTime": "2021-08-26 16:04:19",
        "attachmentName": "测试文件",
        "id": 9,
        "isExamined": 1,
        "flowId": 1,
        "flow": {
            "deleted": 0,
            "createTime": "2021-08-16 22:11:33",
            "name": "申请GPU",
            "description": "test flow",
            "updateTime": "2021-08-16 22:11:33",
            "id": 1,
            "flowNodeList": [
                {
                    "id": 1,
                    "createTime": "2021-08-16 22:11:33",
                    "updateTime": "2021-08-16 22:11:33",
                    "deleted": 0,
                    "flowId": 1,
                    "approverId": 2,
                    "nodeOrder": 0,
                    "nextId": 2
                },
                {
                    "id": 2,
                    "createTime": "2021-08-16 22:11:33",
                    "updateTime": "2021-08-16 22:11:33",
                    "deleted": 0,
                    "flowId": 1,
                    "approverId": 3,
                    "nodeOrder": 1,
                    "nextId": 3
                },
                {
                    "id": 3,
                    "createTime": "2021-08-16 22:11:33",
                    "updateTime": "2021-08-16 22:11:33",
                    "deleted": 0,
                    "flowId": 1,
                    "approverId": 4,
                    "nodeOrder": 2,
                    "nextId": null
                }
            ],
            "currentFlowNode": {
                "id": 3,
                "createTime": "2021-08-16 22:11:33",
                "updateTime": "2021-08-16 22:11:33",
                "deleted": 0,
                "flowId": 1,
                "approverId": 4,
                "nodeOrder": 2,
                "nextId": null
            }
        },
        "status": 2
    }
}
```


## 查看历史工单详情

### 接口说明

与查看工单详情接口相似,不再赘述.

### 提交地址

post http://localhost:8080/workOrder/history/detail

### 请求参数

变量定义：

| 字段名             | 类型 | 必输 | 默认值 | 说明               |
| ------------------ | ---- | ---- | ------ | ------------------ |
| workOrderHistoryId | int  | 是   |        | 要查询的历史工单Id |


请求参数示例：

```json
{
    "workOrderHistoryId":9
}
```

### 成功返回

```json
{
    "code": 200,
    "message": "成功",
    "data": {
        "deleted": 0,
        "createTime": "2021-08-27 16:07:40",
        "initiator": {
            "studentId": 2019012617,
            "collegeName": "计算机学院",
            "role": "UNDERGRADUATE",
            "createTime": "2021-08-16 22:11:33",
            "grade": 1,
            "name": "文超",
            "className": "软工1902",
            "updateTime": "2021-08-17 16:11:24",
            "majorName": "软件工程",
            "id": 1
        },
        "initiatorId": 1,
        "updateTime": "2021-08-27 16:07:40",
        "attachmentName": null,
        "id": 1,
        "title": "申请GPU2",
        "flowId": 1,
        "content": "申请xxx型号GPU使用2周",
        "flow": {
            "deleted": 0,
            "createTime": "2021-08-16 22:11:33",
            "name": "申请GPU",
            "description": "test flow",
            "updateTime": "2021-08-16 22:11:33",
            "id": 1,
            "flowNodeList": [
                {
                    "id": 1,
                    "createTime": "2021-08-16 22:11:33",
                    "updateTime": "2021-08-16 22:11:33",
                    "deleted": 0,
                    "flowId": 1,
                    "approverId": 2,
                    "nodeOrder": 0,
                    "nextId": 2
                },
                {
                    "id": 2,
                    "createTime": "2021-08-16 22:11:33",
                    "updateTime": "2021-08-16 22:11:33",
                    "deleted": 0,
                    "flowId": 1,
                    "approverId": 3,
                    "nodeOrder": 1,
                    "nextId": 3
                },
                {
                    "id": 3,
                    "createTime": "2021-08-16 22:11:33",
                    "updateTime": "2021-08-16 22:11:33",
                    "deleted": 0,
                    "flowId": 1,
                    "approverId": 4,
                    "nodeOrder": 2,
                    "nextId": null
                }
            ],
            "currentFlowNode": null
        },
        "status": 2
    }
}
```