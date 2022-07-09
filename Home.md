# 设计说明书

## 概述

“南大测试”在线业务系统是一个前后端分离的信息管理系统，用于建设“南大测试”在线业务WEB应用。该应用旨在为南大测试中心打造一个高效、稳定、实用的在线信息管理平台，也旨在借助本软件系统的开发过程提升团队成员的专业水平和实践能力。本软件产品是一项独立的软件，且全部内容自含，与其他系统无关。

根据项目需求，本系统既有数据存储的需求，又有良好用户交互的需求，同时应该能够通过网络来访问到应用数据。

该管理系统由前端和后端两部分组成，前端主要利用React框架提供用户看到的各种界面；后端负责处理与管理相关的各种类型的信息，并主要对其完成增删查改等操作，提供接口与前端对接。**本设计说明书主要涉及后端**

该系统使用者需要使用浏览器来使用该管理系统。

该系统技术栈如下:

+ 整体采用基于**Spring-cloud**的微服务架构
+ 数据存储采用**mongodb**，**mysql**，**minio**
+ 流程设计使用**activiti**流程控制引擎
+ 身份验证使用**jwt**技术
+ 采用**RESTful**风格的接口，借助openapi生成
+ 单元测试使用**mockito**框架
+ 压力测试使用**jmeter**
+ 团队协作使用**github**和**apifox**
+ 持续集成使用**Jenkins**
+ 利用模板引擎**velocity**生成**tex**文件
+ 文档编写使用**markdown**，**latex**

整体文件目录如下

```
.
├── api
│   ├── pom.xml
│   ├── src
│   └── target
├── common-server
│   ├── pom.xml
│   ├── src
│   └── target
├── config-server
│   ├── pom.xml
│   ├── src
│   └── target
├── contract-server
│   ├── pom.xml
│   ├── src
│   └── target
├── delegation-server
│   ├── pom.xml
│   ├── src
│   └── target
├── discovery-server
│   ├── pom.xml
│   ├── src
│   └── target
├── gateway-server
│   ├── pom.xml
│   ├── src
│   └── target
├── pom.xml
├── README.md
├── sample-server
│   ├── pom.xml
│   ├── src
│   └── target
├── spring-boot-security-jwt
│   ├── pom.xml
│   ├── src
│   └── target
└── test-server
    ├── pom.xml
    ├── src
    ├── target

```



## 具体设计

### 整体框架



![](https://s2.loli.net/2022/07/03/TDvRdC8sbkF2lpo.png)

大体流程：

用户发送http请求到网关，网关进行路由，对于需要token的请求发送给单点登录服务，并将其发送到对应server，对应server对其进行处理。

### 用户管理

+ `gateway` + `spring boot security jwt ` 

人员管理指对平台的各类使用者进行管理，用户按角色分为普通用户，系统管理员，质检部工作人员，市场部工作人员，以及测试部工作人员。按权限分为：用户权限，管理员权限，工作人员权限，测试人员权限，市场人员权限，质检人员权限。

用户注册：注册时，用户需要提供用户名、登陆密码，邮箱。系统管理员无须注册，系统为固定数额的系统管理员预留账户和密码，系统管理员可据此直接登陆。工作人员由管理员进行注册，在普通用户注册基础上，额外需要提供用户身份。

权限认证：用户通过注册登录等手段获得token后，对于登录注册以外的request，gateway在检查jwt的合法性，用户名，身份后，将request路由到相应server上，若不通过，返回401Error。



![](https://www.plantuml.com/plantuml/png/VL7DQXH14BxFKvGvhtZVWoGt4n1bNV6obtAwThP9R_NQLPrr3G638Y8HF2WIYGSl4Zp4WmSF8ZxD_knRs3CPT3Q4ENKNN_VtyzMsA0QDOvVbpX8htBmDGk600dJX_hq7_IxS2bHOKGe3Fem9OnnJ1yfRpxjqep5Qru49YanzC4SPUoLmDDH4iNn_ldZzS_7ZVFxg9Ak9cnBvYF9zeAT9m78nO10y87YOS50F1XKVer3M-5hxx48WZO7XBebWGOTRlTec6P2OvoGoZCxDRcmTPItXd2yiDvAr1rcU_fh__d1Ta9se8sArEIfTHpRWF532OEzH7qH3IWjbD0EU0K4emTeISs-gFPA9Pw7sFQZV9wwF_cnIFzar6oqKg3J5MKN_999eLJLChOugWvwhGC4-GxLfk4DeA6mKihhui_vuiJvxllfwlFvsilf-lFZyOdtwRldfvUBixVpDbwmMsT2h5vuqEWCkI2zNlSj33yW6iD4YM4rlIXi--IX70RoSTDOalrfLZwgQ_jUxy-_NDh69O_SN)



### 委托管理

### 合同管理

### 样品管理

### 测试管理

### 报告管理

