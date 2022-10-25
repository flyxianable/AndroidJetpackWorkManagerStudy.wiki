Welcome to the AndroidJetpackWorkManagerStudy wiki!

# 开始学习Jetpack的调度任务组件WorkManager 

## 【android官方介绍】

https://developer.android.com/topic/libraries/architecture/workmanager?hl=zh-cn

## 持久性工作的类型
## WorkManager 可处理三种类型的持久性工作：

立即执行：必须立即开始且很快就完成的任务，可以加急。

长时间运行：运行时间可能较长（有可能超过 10 分钟）的任务。


可延期执行：延期开始并且可以定期运行的预定任务。

![workManager说明](https://github.com/flyxianable/AndroidJetpackWorkManagerStudy/blob/main/workmanager_main.svg)

