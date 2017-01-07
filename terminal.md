#功能
##采集数据，并根据Config，解析数据处理成上传的json格式
1. 打开dsp,AD电源
2. uart读取数据
3. 读取脉冲量，并计算出雨量
4. 处理数据->json格式（待定义）
5. 写入local数据库mysql或者sqlite

##采集图片
1. 打开摄像机电源
2. 打开alarm触发摄像机拍摄

##采集脉冲量
采集每个脉冲量的上升沿，每一个上升沿计数1

##数据上传
1. 读取数据库中采集数据，每次最多读10条
2. 组成上传json包
3. tcp client 链接云端，并上传数据
4. 数据上传成功清除数据库中数据，否则不清除
5. 请求config文件，并比较md5值，不一致，更换config文件，否则忽略
6. 请求标准时间，并更新系统时间

##图像上传
1. 读取数据库中采集图像条目，每次最多读10条
2. 上传图像
3. 上传成功清除图像

##local配置
提供tcp server，接收离线config下载

#开发技术
1. python swig
2. C wiznet library, tcp socket
3. C ftp server

#系统组成
1. 数据定时采集，crontab启动
2. 图像定时采集，crontab启动
3. 数据定时上传，crontab启动
4. 图像定时上传，crontab启动
5. 脉冲量监测，supervisor管理启动
6. ftp server，接收摄像机采集后的图像，并将图片路径，时间存放到数据库中
7. tcp server，保证上位机通讯，用户config的离线下载

#排期
* 年前完成功能测试demo
* 2月中旬前完成beta版，并与硬件就行适配测试
* 2月底，完成所有功能与测试