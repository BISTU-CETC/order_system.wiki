# 审批接口

## 审批通过

### 接口说明

审批者调用该接口可将特定工单审批通过

### 提交地址

put http://localhost:8080/approval/pass

### 请求参数

变量定义：

| 字段名      | 类型   | 必输 | 默认值 | 说明         |
| ----------- | ------ | ---- | ------ | ------------ |
| workOrderId | int    | 是   |        | 待审批工单id |
| comment     | string | 否   | ""     | 留言         |

请求参数示例：

```json
{
    "workOrderId":1,
    "comment":"测试留言"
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

## 审批不通过

### 接口说明

审批者调用该接口可将特定工单审批不通过

### 提交地址

put http://localhost:8080/approval/reject

### 请求参数

变量定义：

| 字段名      | 类型   | 必输 | 默认值 | 说明         |
| ----------- | ------ | ---- | ------ | ------------ |
| workOrderId | int    | 是   |        | 待审批工单id |
| comment     | string | 否   | ""     | 留言         |

请求参数示例：

```json
{
    "workOrderId":1,
    "comment":"测试留言"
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

## 展示待审批工单

### 接口说明

审批者调用该接口可查看自己待审的工单

### 提交地址

get http://localhost:8080/approval/workOrders

### 请求参数

变量定义：

| 字段名  | 类型   | 必输 | 默认值 | 说明                         |
| ------- | ------ | ---- | ------ | ---------------------------- |
| size    | int    | 否   | 10     | 页记录数                     |
| current | int    | 否   | 1      | 页数                         |
| title   | string | 否   | ""     | 工单标题（可以是标题一部分） |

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
        "records": [
            {
                "result": {
                    "id": 2,
                    "createTime": "2021-08-16 22:11:33",
                    "updateTime": "2021-08-16 22:11:33",
                    "deleted": 0,
                    "isExamined": 0,
                    "initiatorId": 1,
                    "flowId": 1,
                    "title": "测试工单2",
                    "attachment": null,
                    "attachmentName": null,
                    "status": 0,
                    "content": "申请GPU",
                    "flowNodeId": 1,
                    "isFinished": 0
                },
                "detailInfo": {
                    "initiator": {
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
                            }
                        }
                    },
                    "flow": {
                        "result": {
                            "id": 1,
                            "createTime": "2021-08-16 22:11:33",
                            "updateTime": "2021-08-16 22:11:33",
                            "deleted": 0,
                            "description": "test flow",
                            "name": "申请GPU"
                        },
                        "detailInfo": {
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
                                    "approverId": 2,
                                    "nodeOrder": 1,
                                    "nextId": 3
                                },
                                {
                                    "id": 3,
                                    "createTime": "2021-08-16 22:11:33",
                                    "updateTime": "2021-08-16 22:11:33",
                                    "deleted": 0,
                                    "flowId": 1,
                                    "approverId": 3,
                                    "nodeOrder": 2,
                                    "nextId": null
                                }
                            ]
                        }
                    },
                    "currentFlowNode": {
                        "id": 1,
                        "createTime": "2021-08-16 22:11:33",
                        "updateTime": "2021-08-16 22:11:33",
                        "deleted": 0,
                        "flowId": 1,
                        "approverId": 2,
                        "nodeOrder": 0,
                        "nextId": 2
                    }
                }
            },
            {
                "result": {
                    "id": 3,
                    "createTime": "2021-08-16 22:11:33",
                    "updateTime": "2021-09-12 12:19:47",
                    "deleted": 0,
                    "isExamined": 0,
                    "initiatorId": 1,
                    "flowId": 1,
                    "title": "测试工单3",
                    "attachment": null,
                    "attachmentName": "工单系统初步设计.docx",
                    "status": 0,
                    "content": "申请GPU",
                    "flowNodeId": 1,
                    "isFinished": 0
                },
                "detailInfo": {
                    "initiator": {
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
                            }
                        }
                    },
                    "flow": {
                        "result": {
                            "id": 1,
                            "createTime": "2021-08-16 22:11:33",
                            "updateTime": "2021-08-16 22:11:33",
                            "deleted": 0,
                            "description": "test flow",
                            "name": "申请GPU"
                        },
                        "detailInfo": {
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
                                    "approverId": 2,
                                    "nodeOrder": 1,
                                    "nextId": 3
                                },
                                {
                                    "id": 3,
                                    "createTime": "2021-08-16 22:11:33",
                                    "updateTime": "2021-08-16 22:11:33",
                                    "deleted": 0,
                                    "flowId": 1,
                                    "approverId": 3,
                                    "nodeOrder": 2,
                                    "nextId": null
                                }
                            ]
                        }
                    },
                    "currentFlowNode": {
                        "id": 1,
                        "createTime": "2021-08-16 22:11:33",
                        "updateTime": "2021-08-16 22:11:33",
                        "deleted": 0,
                        "flowId": 1,
                        "approverId": 2,
                        "nodeOrder": 0,
                        "nextId": 2
                    }
                }
            }
        ],
        "total": 2,
        "size": 2,
        "current": 1,
        "orders": [],
        "hitCount": false,
        "searchCount": true,
        "pages": 1
    }
}
```

