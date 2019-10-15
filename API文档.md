本文介绍Android 推拉流SDK 控制器内所有API方法，及错误码或枚举

# **1. 控制器API及监听回调说明**
- 控制器是控制推流或播放器的所有功能，具体功能及使用方式请查看demo或开发指南。
- 监听回调是指功能操作、状态、错误等SDK发起的异步监听回调。

## **1. 1推流控制器API及回调说明**
### **1.1.1控制器API**

| API方法  | API说明  |
| :------------ | :------------ |
| void initPushLive(StreamLiveCameraView liveCameraView)  | 初始化  |
| void setStreamingListener(PushStreamingListener streamingListener)  | 设置推流监听  |
|  void setPushUrl(String url)  | 初始化传入url  |
| void startStreaming()  | 开始推流  |
| void stopStreaming()  | 停止推流  |
| void startRecord()  | 开始录制视频  |
| void stopRecord()  | 停止录制 |
| void cutFilter()  | 切换滤镜  |
| void swapCamera()  | 切换摄像头  |
| void screenShct()  | 截帧  |
| int getAVSpeed()  | AVSpeed 推流速度 和网络相关  |
| float getSendBufferFreePercent()  | 获取BufferFreePercent  |
| void setMirror(boolean isEnableMirror,boolean isEnablePreviewMirror,boolean isEnableStreamMirror)  | 镜像：isEnableMirror   是否启用镜像功能 总开关 isEnablePreviewMirror  是否开启预览镜像 isEnableStreamMirror   是否开启推流镜像|
| void reSetVideoBitrate(int bitrate)  | 推流过程中，重新设置码率  |
| void reSetVideoFPS(int fps)  | 推流过程中，重新设置帧率  |
| void toggleFlashLight()  | 摄像头开关闪光灯  |
| void setZoomByPercent(float targetPercent)  | 摄像头焦距 [0.0f,1.0f]  |
| boolean isRecord()  | 是否在录制  |
| boolean isStreaming()  | 是否推流  |
| void destroy()  | 销毁推流  |
### **1.1.2回调说明**
- PushStreamingListener 推流回调

| 方法  | 说明  |
| :------------ | :------------ |
| void onScreenShotResult(Bitmap bitmap)  | 截帧回调  |
| void onOpenConnectionResult(int result)  | 开始连接回调 result 0成功  1 失败  |
| void onWriteError(int errno)  | 写入错误回调 查看错误列表 |
| void onCloseConnectionResult(int result)  | 关闭推流连接 result 0成功  1 失败  |

## **1. 2播放控制器API及回调说明**
### **1.2.1控制器API**
| API方法  | API说明  |
| :------------ | :------------ |
| MZPlayerManager init(MZPlayerView view);  | 初始化  |
| void onResume();  | Activity.onResume() 里调用  |
| void onPause();  | Activity.onPause() 里调用  |
| int onDestroy();  | Activity.onDestroy() 里调用  |
| boolean handleVolumeKey(int keyCode);  | 处理音量键，避免外部按音量键后导航栏和状态栏显示出来退不回去的状态  |
| boolean onBackPressed();  | 回退，全屏时退回竖屏  |
| MZPlayerManager setBroadcastType(int type, boolean isSound);  | 设置播放类型  TYPE_LIVE=直播 TYPE_VIDEO=点播视频 TYPE_LITTLE=无视频  |
| MZPlayerManager switchVideoPath(String url);  | 切换视频  |
| MZPlayerManager switchVideoPath(Uri uri);  | 切换视频  |
| MZPlayerManager setVideoPath(String url);  | 设置播放资源  |
| MZPlayerManager setVideoPath(Uri uri);  | 设置播放资源  |
| MZPlayerManager setVideoPath(Uri uri);  | 设置播放资源  |
| MZPlayerManager setVideoPathList(List<String> uris);  | 设置播放资源List  |
| MZPlayerManager setTitle(String title);  | 设置标题，全屏的时候可见  |
| MZPlayerManager alwaysFullScreen();  | 设置只显示全屏状态  |
| void start();  | 开始播放  |
| void startOrStopRipple(boolean isStart);  | 开始停止播放 isStart true=播放 false=停止  |
| void reload();  | 重新开始  |
| boolean isPlaying();  | 是否正在播放  |
| void pause();  |  暂停 |
| boolean isPause();  | 是否暂停  |
| void seekTo(long position);  | 设置播放进度  position 位置 |
| void stop();  | 停止  |
| void reset();  | 重置状态  |
| void configurationChanged(Configuration newConfig);  | 屏幕翻转后的处理  |
| MZPlayerManager setMediaQuality(@MZPlayerView.MediaQuality int quality);  | 选择视频源  |
| void setEventListener(PlayerEventListener listener);  | 设置播放器监听  |

### **1.2.2 回调说明**

| 方法  | 说明  |
| :------------ | :------------ |
| void hideAllEvent();  | 隐藏上下工具栏  |
| void showAllEvent();  | 显示上下工具栏  |
| void onBackClick(boolean isBack);  | 返回按钮点击事件 isBack true 返回  false=退出全屏  |
| void onPausePlayer();  | 暂停播放回调  |
| void onStartPlayer();  | 开始播放回调  |
| void onForbid(boolean isForbid);  | 锁屏点击回调 isForbid true=锁屏 false=解锁  |



## **1.3业务功能控制器API及回调说明**

### **1.3.1 MZApiRequest管理器**

方法 | 说明
---|---
 public void createRequest(Context context, String apiType) | 创建连接apiType=业务类型
public void startData(String apiType,Object... obj ) | 启动数据获取apiType=业务类型 obj业务传参
public void setResultListener(MZApiDataListener listener) | 注册监听 listener=回调监听
#### **常量介绍**

常量 | 说明
---|---
API_TYPE_PLAY_INFO | 播放详情
API_TYPE_GOODS_LIST | 商品列表
API_TYPE_ONLINE_USER_LIST | 在线观众
API_TYPE_ANCHOR_INFO | 主播信息
#### **商品列表数据介绍**
- MZGoodsListExternalDto商品列表外层model

变量 | 说明
---|---
list | 商品数据列表
total | 商品总数

- MZGoodsListDto商品列表

变量 | header 2
---|---
id | 商品id
name | 商品名称
type | 1:自营 2:代销 3:淘宝 4:微店 5:其它
uid | 用户id
price | 价格
pic |图片
buy_url | 商品地址

#### **视频详情**
- PlayInfoDto介绍

变量 | 说明
---|---
channel_id | 频道id
cover | 封面
status | 直播状态 1:直播 2:回放 3:断流
live_type | 直播类型 0:视频 1:语音
popular | 人气值
msg_config | 获取消息相关配置
chat_config | 发送聊天消息相关配置
video | 视频流相关信息
view_mode | 观看权限 1:免费 2:vip 3:付费 4:密码  5:白名单观看 6:F码观看
ticket_id | 活动ticket id
user_status | 用户状态 1:正常 2:被踢出 3:禁言
like_num | 用户点赞数量
uv | 活动总UV值
chat_uid | 聊天uid
live_style | 直播样式 0:横屏 1:竖屏

- MsgConfDto介绍

变量 | 说明
---|---
msg_online_srv | 长连接地址
msg_token | 消息token

- ChatConfDto介绍

变量 | 说明
---|---
pub_url | 发消息地址
receive_url | 收消息地址
room | 房间id
chat_uid | 自己在直播间内的id

- VideoDto介绍

变量 | 说明
---|---
url | 播放url
http_url | http地址

### **1.3.2 MZChatManager 消息管理器介绍**


方法 | 说明
---|---
static MZChatManager getInstance(Context context) | 单例方法
void registerListener(String key, MZChatMessagerListener listener) | 监听消息
void startHistory(PlayInfoDto dto) | 获取历史消息且启动消息
void nextHistory(String last_id) | 下一页历史消息
void connectChatServer(PlayInfoDto dto) | 单独启动消息
void destroyChat() | 销毁消息
void sendMessageExecute(Object... obj) | 发送消息
 void registerAtPushListener(IBasePresenterLinstener listener) | 监听发送消息结果

- ChatMessageDto介绍

变量 | 说明
---|---
id | 消息id
text | 消息内容















# **2.枚举、状态常亮、错误码描述**
### **2.1播放器枚举介绍**
- Configuration

| 值  | 说明  |
| :------------ | :------------ |
| SYSTEM_UI_FLAG_LAYOUT_STABLE  | 维持一个稳定的布局  |
| SYSTEM_UI_FLAG_FULLSCREEN  | Activity全屏显示，且状态栏被隐藏覆盖掉  |
| SYSTEM_UI_FLAG_LAYOUT_FULLSCREEN  | Activity全屏显示，但状态栏不会被隐藏覆盖，状态栏依然可见，Activity顶端布局部分会被状态遮住  |
| SYSTEM_UI_FLAG_HIDE_NAVIGATION  | 隐藏虚拟按键(导航栏)  |
| SYSTEM_UI_FLAG_LAYOUT_HIDE_NAVIGATION  | 效果同View.SYSTEM_UI_FLAG_LAYOUT_FULLSCREEN  |
| SYSTEM_UI_FLAG_IMMERSIVE  | 沉浸式，从顶部下滑出现状态栏和导航栏会固定住  |
| SYSTEM_UI_FLAG_IMMERSIVE_STICKY  | 黏性沉浸式，从顶部下滑出现状态栏和导航栏过几秒后会缩回去  |

- MZPlayerView.MediaQualit

| 值  | 说明  |
| :------------ | :------------ |
| MEDIA_QUALITY_SMOOTH  | 流畅  |
| MEDIA_QUALITY_MEDIUM  | 清晰  |
| MEDIA_QUALITY_HIGH  | 高清  |
| MEDIA_QUALITY_SUPER  | 超清  |
| MEDIA_QUALITY_BD  | 1080P  |

- BroadcastType

| 值  | 说明  |
| :------------ | :------------ |
| TYPE_LIVE  |  直播 |
| TYPE_VIDEO  | 点播  |
