## 總覽
  
> ### 基礎特性  
  
![Car1](https://github.com/assistantor/icg2020_mid/blob/master/gif/car1.png)
![Car2](https://github.com/assistantor/icg2020_mid/blob/master/gif/car2.png)

#### 共同參數
> 左右輪距(車寬)Car Width： 1
> 
> 轉角上限Wheel Angle Limit： 30
> 
> 煞車加速度Deceleration： 10
> 
> 摩擦加速度Decay： 0.4

#### Car 1(黃) 參數
> 前後輪距(車長)Car Length： 1
> 
> 油門加速度Acceleration： 4
> 
> 速度上限Max Velocity： 30
> 
> 轉角速度Turn Angular Velocity： 30

#### Car 2(橘) 參數
> 前後輪距(車長)Car Length： 0.9
> 
> 油門加速度Acceleration： 2.5
> 
> 速度上限Max Velocity： 20
> 
> 轉角速度Turn Angular Velocity： 40


* 車輛控制與移動特性[Car Motion Behavior and Keyboard](https://github.com/assistantor/icg2020_mid/wiki/Car-Motion-Behavior-and-Keyboard-Control)     
* Collider ： 車體 - Polygon Collider 2D、車輪 - Box Collider 2D

  ![Car1 Collider](https://github.com/assistantor/icg2020_mid/blob/master/gif/car1_2.png)

* [碰撞](https://github.com/assistantor/icg2020_mid/wiki/Collision-Detection-and-Trigger-Interaction#%E7%A2%B0%E6%92%9E%E4%BA%8B%E4%BB%B6) ： 邊界、障礙物、他車　→　變色(<font color=#FF0000>Red</font>)
* [觸發](https://github.com/assistantor/icg2020_mid/wiki/Collision-Detection-and-Trigger-Interaction#%E8%A7%B8%E7%99%BC%E4%BA%8B%E4%BB%B6) ： 角錐、停車格　→　變色(<font color=#00FF00>Green</font>)
  
  ![](https://github.com/assistantor/icg2020_mid/blob/master/gif/home-vedio.gif)
* 車輛切換 ： [Space]  
  
  ![](https://github.com/assistantor/icg2020_mid/blob/master/gif/ShiftCamera.gif)

***

> [Back to Top](https://github.com/assistantor/icg2020_mid/wiki/Car-Model#總覽)
> > 撰寫人：許苡蕾、陳皇佐