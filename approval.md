# 审批接口

## 审批通过

### 接口说明

审批者调用改接口可将特定工单审批通过

### 提交地址

post http://localhost:8080/approval/pass

### 请求参数

变量定义：

| 字段名      | 类型   | 必输 | 默认值 | 说明         |
| ----------- | ------ | ---- | ------ | ------------ |
| workOrderId | int    | 是   |        | 待审批工单id |
| comment     | string | 否   | NULL   | 留言         |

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

审批者调用改接口可将特定工单审批不通过

### 提交地址

post http://localhost:8080/approval/reject

### 请求参数

变量定义：

| 字段名      | 类型   | 必输 | 默认值 | 说明         |
| ----------- | ------ | ---- | ------ | ------------ |
| workOrderId | int    | 是   |        | 待审批工单id |
| comment     | string | 否   | NULL   | 留言         |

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

