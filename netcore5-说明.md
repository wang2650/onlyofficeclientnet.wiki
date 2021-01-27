##### 说明
此项目面向的是对onlyoffice document server有一定了解的用户。如果你使用的是官方的集成版本，或不需要二次开发。可以忽略。本程序使用netcore5开发。使用了postgresql记录文件操作信息。 去除了原来netframework的示例中，保存文件修改历史和记录的功能  
流程： app -> 调用本项目 ->document server  
验证方式有三个  
1 app调用本项目，使用token认证 （OnlyOfficeDocumentClientNetCore.Op.Authorize）。 如果你的项目和本项目合并为一个网站，则可以去掉验证部分  
2 document server调用本项目接口获取文件 ，防止文件被任意下载而做的功能，如果是内网，或文件不怕下载，可以去掉此部分。 （OnlyOfficeDocumentClientNetCore.Op.AuthorizeDocumentServer）  
3 document server 调用本项目的callback保存文件 。详见CallbackUrl 方法。 里面的验证代码尽量不要改，秘钥要和document server 的配置一致。
##### 使用  
一 先创建好docker的documentserver。  
二 运行本项目  
三 调用上传接口，返回文件id。文件的存储有本项目控制  
四 调用获取配置文件接口，并引用js文件，设置好token和 fileid 等参数  
五 ajax调用即可。  
注意：token获取请查看代码的test接口方法。
##### 功能  
1  上传文件 2 编辑修改查看文件 3 删除文件 4文件是否存在 5 下载文件 6 根据模板编号创建文件  


只有自己用，懒得写那么详细了。
