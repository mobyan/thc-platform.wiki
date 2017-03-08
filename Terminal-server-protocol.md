##基本需求
1. 数据上传
2. 设置图片上传周期、设置图片采集周期、设置数据上传周期、设置数据采集周期
3. 图片上传

##基本格式与交互逻辑
###采集数据上传格式
* 采集器发送
```
{
	device_id: 'xxxxxx',
	device_config_id: 'xxxxxx',
	method: 'push_data_size',
	size: 2048
}
```
* 服务器回复
```
{
	device_id: 'xxxxxx',
	method: 'push_data_ready'
	ts: 1479798416
}
```
* 采集器发送数据，超过1024分为多包发送
```
{
	device_id: 'xxxxxx',
	device_config_id: 'xxxxxx',
	method: 'push_data',
	package: {
		'$acquisition_time': {
			'$user_define_key_name': {
				value: 'x'
			},
			'$user_define_key_name': {
				value: 'x'
			},
			...
		},
		'$acquisition_time': {
			'$user_define_key_name': {
				value: 'x'
			},
			'$user_define_key_name': {
				value: 'x'
			},
			...
		},
		...
	}
}
```
* 服务器回复
```
{
	device_id: 'xxxxxx',
	method: 'data_uploaded'
	ts: 1479798416
}
```
###控制数据请求格式
* 采集器发送
```
{
	device_id: 'xxxxxx',
	method: 'pull_param'
}
```
* 服务器回复
```
{
	device_id: 'xxxxxx',
	device_config_id: 'xxxxxx',
	method: 'push_param',
	config: {
		'$user_define_key_name': {
			port: 'AD1',
			unit: 'x',
			type: 'temperature',
			desc: '30dep temperature',
			max_v: 100,
			min_v: 0
		},
		'$user_define_key_name': {
			port: 'AD2',
			unit: 'x',
			type: 'temperature',
			desc: '30dep temperature',
			max_v: 100,
			min_v: 0
		},
		...
	},
	control: {
		'img_capture_invl': '* * * * *'// 与crontab的配置格式相同,
		'img_upload_invl': '* * * * *',
		'data_capture_invl': '* * * * *',
		'data_upload_invl': '* * * * *'
	},
	ts: 1479798416
}
```
* 采集器回复
```
{
	device_id: 'xxxxxx',
	method: 'param_updated'
}
```
###图片数据上传格式
* 采集器发送
```
{
	device_id: 'xxxxxx',
	device_config_id: 'xxxxxx',
	method: 'push_image',
	key: 'xxxxxx',
	size: 2048,
	acquisition_time: 1479798416
}
```
size代表字节数
* 服务器回复
```
{
	device_id: 'xxxxxx',
	method: 'push_image_ready'
	ts: 1479798416
}
```
* 采集器发送图片内容，一包512字节，直到发送size==采集器通知的size,完毕后回复
```
{
	device_id: 'xxxxxx',
	method: 'image_uploaded',
	ts: 1479798416
}
```
*采集器发送完毕了，需要告诉服务器关闭链接
```
{
	device_id: 'xxxxxx',
	method: 'close_connection',
}
```
图片文件保存路径为device_id/acquisition_time.jpg

### 采集器发送失败服务器统一回复格式
* 服务器回复
```
{
	method: 'failed',
	ts: 1479798416
}
```
