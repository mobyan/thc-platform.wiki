## 简介
物联网设备、数据管理平台。
## 项目词典
设备：device  
站点：station  
云端：server  
终端：terminal  
客户端：client  
用户：user  
管理平台：platform  
数据接收服务：  collector  
报警：alert  
报警配置：alert config
## 需求
### 一期
设备上传传感数据十分钟一次，图像数据一天6次；   
设备可连接多个多种类型传感器，上传多个多种类型值，用户可自定义数据字段名称；  
用户可通过云端进行设备的配置；  
用户可下载自定义时间段设备数据；  
用户可编辑数据报警，如某个数据超过阈值进行报警邮件发送
## 概要设计
设备数据接收服务与管理平台分离，避免互相影响；  
设备数据接收后第一时间文本存储，随后入库，避免数据丢失；  
## 技术选型
使用mongodb或者mysql 5.7进行数据存储，mongodb更灵活，mysql更成熟稳定。  

## 参考
Laravel，现代化的PHP框架：http://www.golaravel.com/  
vagrant，虚拟机管理软件，快速部署开发、测试环境：http://www.golaravel.com/laravel/docs/5.1/homestead/
