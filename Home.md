# REST
REST（表示状态转移）体系结构及其创建，读取，更新和删除操作特别适用于数据管理。一些NoSQL数据库采用RESTful来设计API。
[Restful API实践](http://www.ruanyifeng.com/blog/2018/10/restful-api-best-practices.html)
* 通过 PUT 请求访问 URL/databasename/可以创建名为databasename的数据库。如果数据库创建成功的话，返回 HTTP 状态代码 201 ；如果已有一个同名数据库的话，返回 HTTP 状态代码 412 。
* 通过 GET 请求访问 URL/databasename/可以查询名为databasename的数据库的具体信息。该请求返回的是一个 JSON 对象。
* 通过 DELETE 请求访问 URL/databasename/可以删除名为databasename的数据库。如果数据库删除成功的话，返回 HTTP 状态代码 200 ；如果数据库不存在，返回 HTTP 状态代码 404 。
* 通过 PUT 请求访问 URL/databasename/doc_id可以更新已有的文档。在 PUT 请求内容的文档中需要包含_rev字段，表示文档的修订版本号。 CouchDB 使用该字段来做更新时的冲突检测。如果该字段的值与 CouchDB 中保存的该文档的修订版本号一致，则表明没有冲突，可以进行更新。当更新完成之后，返回 HTTP 状态代码 201 ；否则返回 HTTP 状态代码 409，表示有版本冲突。
# MapReduce
CouchDB中的视图运行的是MapReduce编程模型，每个视图的定义中至少定义需要提供Map方法。
1. Map 方法的参数只有一个，就是当前的文档对象。
2. 如果需要输出的话，可以通过emit来完成。emit方法有两个参数，分别是key和value，分别表示输出结果的键和值。键可以是简单数据类型，JSON对象，数组。
3. 通过 Map 方法输出的结果称为中间结果
中间结果可以通过 Reduce 方法来进一步做聚集操作。
1.  Reduce 方法的参数有三个：key、values和rereduce（上一次Reduce方法的结果），分别表示键、值和是否是 rereduce 。