# 基本说明

由于在项目中新增模块Model引起的循环依赖问题未想到良好的解决方案，所以Gpu管理系统对接模块全部放置在externalApi.extra包下。

该模块完全单向依赖于主系统，可直接移除externalApi.extra包以卸载该模块。


**技术选型方面**，虽然会新增原有项目的依赖，但出于易用性和项目成员熟悉程度的考虑，请求发送模块采用的是okHttp框架，而没有使用spring原生工具进行开发；

对Json的解析使用的则是spring原生的解析器Jackson
## 主要增加内容：

- 一个项目依赖：  _okHttp3_
- 一个接口： _**POST**_ :  _/gpu/api/message_   
- 一个审批逻辑：  type = "system", text = "GPU_SYSTEM", name = "Gpu资源调度管理系统"
- 一个**ExternalApi**的实现类：