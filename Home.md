### Welcome to the employee-address-practice wiki!

###API接口调用说明

### 通过名称查询企业接口

接口调用示例   http://localhost:3000/homes/index.json?name=ceshi

### 接口参数
| 参数名 | 是否必须 | 参数类型 | 参数说明 |
|name|Y|string|企业名称|

### 接口返回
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
              }
          ]
 }