###API接口调用说明

### 通过名称查询企业接口

### 接口地址
/homes/index

### 接口调用方式
* 请求方式        GET
* 调用方式        同步
* 客户端验证      无 

### 接口调用示例   
http://localhost:3000/homes/index.json?name=ceshi

### 接口参数
| 参数名 | 是否必须 | 参数类型 | 参数说明 |  

| name |Y|string|企业名称|

### 接口返回
```
{
    "status": 
     { 
         "code":"20000",
         "message":"查询企业数据成功"
     },
    "data":
     {
         "businesses":[
              {
                  "name":"ceshi",
                  "category":"电商"
              },
              .....
          ]
     }
}
````
### 接口响应状态码说明
| 参数名 | 是否都有 | 参数类型 | 参数说明 |  

|20000| Y|string|接口调用成功|  

|50000| Y|string|接口调用失败|

### 接口版本及作者信息
| 版本 | 时间 | 作者 | 说明 |  

|v1.0|2015-06-28|Lucky|demo|

