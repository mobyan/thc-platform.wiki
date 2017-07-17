## 1.数据上传

### 采集器发送
`
device_id:xxxxxx,device_config_id:xxxxxx,method:push_data_size,count:n
`

### 服务器回复
`
method:push_data_ready,ts:1479798416
`

### 采集器发送
package:1

`
ts:xxx,user_define_key_name_1:xxx
`

package:2

`
ts:xxx,user_define_key_name_2:xxx
`

package:3

`
ts:xxx,user_define_key_name_3:xxx
`

...

package:n

`
ts:xxx,user_define_key_name_n:xxx
`

数据发送完毕之后发送 表明所有数据发送完毕

`
method:push_data_finish
`
### 服务器回复
`
method:data_uploaded
`