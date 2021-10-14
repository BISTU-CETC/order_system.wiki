# 工具类接口

## 返回通用信息（系部、学院、专业）

### 接口说明

用户后台管理系统获取所有**系部**、**学院**、**专业**、**角色**、**工单状态表**的信息。前端可能需要系统中一些数据量较少的信息，一般将拉取的数据放在下拉框中供用户选择，或者用于前端页面的数据映射（比如说id、name、value、text）。

### 提交地址

get /utils/commonInfo

### 请求参数

无

### 成功返回

```json
{
    "code": 200,
    "message": "成功",
    "data": {
        "secondaryDeptList": [
            {
                "id": 1,
                "name": "计算机系",
                "collegeId": 1
            }
        ],
        "collegeList": [
            {
                "id": 1,
                "name": "计算机学院"
            }
        ],
        "majorList": [
            {
                "id": 1,
                "name": "软件工程",
                "collegeId": 1
            }
        ]
    }
}
```

