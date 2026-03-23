# 库介绍
本库是调试轮腿的工作库，文件夹命名规则如下
1. 开头是助手软件
2. 开头是资料
3. 开头是驱动
99. 99里面装的是备份

其余的是会持续变动的文件夹

# 日志
2026-03-23 21:31:16 
整理本地文件架构
之前完成轮腿1的接线，现在在进行轮腿2的接线；轮腿1使用达妙的开发板控制底盘，轮腿2采用DJI C型开发板控制。
云台均使用DJI C型开发板，使用can通信

# 代码资料
## 深圳北理莫斯科-平衡步兵电控代码
[电控代码](https://gitee.com/SMBU-POLARBEAR/StandardRobotpp)

# 理论资料
## 五连杆算法流程
[哈工大开源](https://zhuanlan.zhihu.com/p/563048952)

[matlab仿真](https://www.bilibili.com/video/BV1AS42197jb/)

[mujoco仿真](https://www.bilibili.com/video/BV17GFCzPEk2/)

[上交开源解读](https://www.bilibili.com/video/BV1cw4m1i7fj?spm_id_from=333.788.videopod.sections&vd_source=a61233bf2bcd88af9cb7538da95fa883)

[五连杆运动学解算与VMC](https://zhuanlan.zhihu.com/p/613007726)

[轮腿倒立摆机器人运动速度估计](https://zhuanlan.zhihu.com/p/689921165)

[LQR推导](https://blog.csdn.net/weixin_51772802/article/details/128767706)

[整体工程性思考](https://www.robook.org/blog/dkgzzj)



# 电机资料
## 达妙8009p
[上位机软件链接](https://gitee.com/kit-miao/dm-tools)

[上位机调试教程](https://www.bilibili.com/video/BV1TDg7zBEci?vd_source=a61233bf2bcd88af9cb7538da95fa883&spm_id_from=333.788.videopod.sections)

[电机参数手册](https://gitee.com/kit-miao/DM-J8009-2EC/raw/master/%E8%AF%B4%E6%98%8E%E4%B9%A6/DM-J8009-2EC%E5%87%8F%E9%80%9F%E7%94%B5%E6%9C%BA%E8%AF%B4%E6%98%8E%E4%B9%A6V1.0.pdf)

## 瓴控MF9025
[电机参数手册](https://www.scribd.com/document/826568712/%E7%93%B4%E6%8E%A7MF9025)

[上位机软件链接](https://wiki.fablab.sorbonne-universite.fr/BookStack/attachments/1258)

[上位机软件使用](https://manuals.plus/m/dd70161e09760607cf1a2254c1d36b70587298ffc2b503120c29e109e3686d45_optim.pdf)

# 开发板资料
## DM-MC-Board02 电机开发板
[板子资料](https://gitee.com/kit-miao/dm-mc02)
[rm论坛辽科开源](https://bbs.robomaster.com/article/434199)
[SystemView工具使用](https://zhuanlan.zhihu.com/p/540619363)

## DJI C型开发板
参考本地文件夹