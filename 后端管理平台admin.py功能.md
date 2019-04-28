目前后端管理通过配置django自带的admin module 实现如下功能：
* 针对 Lawyer, Class, Course, School 的增删改，其中由于 Lawyer 关联 User 字段，需要更高的权限才能更改账户信息(User Model）；
* 查询操作：主要针对 Class 进行设计，支持根据“是否有律师认领”、“是否确定了第二次课的具体时间”、和学校信息进行筛选；
* 导出操作：针对 Class 进行设计，支持导出指定项（或全部）的 班级信息，导出的表格如下图所示：
