## 1.数据上传

### 采集器发送
`
device_id:xxxxxx,device_config_id:xxxxxx,method:push_data,count:n;
`

### 服务器回复
`
method:push_data_ready,ts:1479798416 + b'\0x03'
`

### 采集器发送
package:1

`
user_define_key_name_1:xxx,ts:xxx;
`

package:2

`
user_define_key_name_2:xxx,ts:xxx;
`

package:3

`
user_define_key_name_3:xxx,ts:xxx;
`

...

package:n

`
user_define_key_name_n:xxx,ts:xxx;
`

数据发送完毕之后发送 表明所有数据发送完毕

`
method:push_data_finish;
`
### 服务器回复
`
method:data_uploaded,ts:1479798416 + b'\0x03'
`
## 2.图片上传
### 采集器发送
`
device_id:xxxxxx,device_config_id:xxxxxx,method:push_image,key:xxx,size:xxx,ts:xxx;
`
### 服务器回复
`
method:push_image_ready,ts:1479798416 + b'\0x03'
`
### 采集器发送
直接分包发送图片数据,每包1Kb
### 服务器回复
`
method:image_uploaded,ts:1479798416 + b'\0x03'
`
### 采集器发送(主动断开)
`
method:close_connection;
`
## 3.更新配置(暂定)
### 采集器发送
`
device_id:xxxxxx,device_config_id:xxxxxx,method:pull_param;
`
### 服务器回复
```
[common]
device_id=xxx;
device_config_id=xxx;
ts=xxx;
[control]
img_capture_invl=xxx;
img_upload_invl-xxx;
data_capture_invl=xxx;
data_upload_invl=xxx;
[user_define_key_name_1]
port=xxx;
unit=xxx;
type=xxx;
desc=xxx;
max_v=xxx;
min_v=xxx;
...
[user_define_key_name_n]
port=xxx;
unit=xxx;
type=xxx;
desc=xxx;
max_v=xxx;
min_v=xxx;
 + b'\0x03'
```
### 采集器发送
`
method:param_updated;
`
## 4.采集器发送失败服务器统一回复格式
`
method:failed,ts:1479798416;
`