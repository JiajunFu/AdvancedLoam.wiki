This is the wiki of Advanced LOAM

[参考论文](https://github.com/JiajunFu/AdvancedLoam/wiki/%E5%8F%82%E8%80%83%E8%AE%BA%E6%96%87)

思路：设计出一种模块化的结构，最大程度实现代码复用和多方案切换

亮点：
1. 使用R-CNN而非mask-RCNN，仅用bounding box来进行移动物体剔除。优势是计算速度快，而且可以避免不精确的分割的影响。如果是用于localization，仅使用bounding box来剔除已经够用了。

2. 在语义分割的基础上使用移动性检测：在语义分割的基础上使用移动性检测本身是一个比较新的领域（从ds-slam开始）而且做的比较粗糙。本方法拟使用一种语义信息与移动性检测的深度融合方法。（对于每个目标，仅需在目标内任意取任意数量的点来进行检测，加快检验速度，同时通过先验来对一些类别的物体来进行可移动的权重的假设。

3. 将imu，视觉，激光雷达来进行融合来实现移动物体检测，点云畸变修正，单目视觉的深度估计。


创新点：动态物体检测融合了语义信息
# 程序框架
- Frame
  - 包含ID，时间戳，位姿，相机，图像，点云这几个量
  - KeyFrame
- Image
  - ImageFeatureExtract
  - Camera
- [PointCloud](https://github.com/JiajunFu/AdvancedLoam/wiki/PointCLoud)
  - PointCloudHandler
  - IsGround
  - PointSeg
  - PointsFeatureExtract
- ImagePointsProj
  - 标定
- Config
- MotionSeg
  - ImageBased
  - PointBased
- IMU
- 后端优化
- 主逻辑
## 文件夹
1. bin用来存放可执行的二进制文件
2. include存放头文件
3. src存放源代码
4. test存放测试用代码
5. config存放配置
6. lib存放编译好的库文件
7. cmake_modules第三方库的cmake文件，在使用g2o时用到



# 三种方案
## 激光雷达与IMU融合
![lidarimu](https://github.com/JiajunFu/AdvancedLoam/blob/master/doc/img/lidarimu.png)


区分地面

- 传统方法
  - 基于直线拟合的方法
  - 基于平面拟合的方法
  - 栅格高度图的方法

- 深度学习方法
  - SqueezeSeg

分割

- 传统方法
  - 基于边缘
  - 基于区域
  - 基于属性
  - 基于图优化
- 深度学习

移动性检测：

- 传统方法
  - RANSAC
  - Motion-Based
  - 几何约束
- [深度学习](https://github.com/JiajunFu/AdvancedLoam/wiki/%E7%A7%BB%E5%8A%A8%E6%80%A7%E6%A3%80%E6%B5%8B%E7%9A%84%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E6%96%B9%E6%B3%95)

## 基于PointYOLO/PointR-CNN的方法
![pointrcnn](https://github.com/JiajunFu/AdvancedLoam/blob/master/doc/img/pointrcnn.png)

## 视觉与激光雷达的融合
![pointimage](https://imgsa.baidu.com/forum/pic/item/05d1cf1b9d16fdfa0da1cfddbb8f8c5495ee7bf6.jpg)
