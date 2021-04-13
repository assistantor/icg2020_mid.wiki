## 總覽
> ### 基礎操作：
* ↑(UpArrow)   ： 前進/加速
* ↓(DownArrow) ： 煞車

![SpeedUpAndBreak](https://github.com/assistantor/icg2020_mid/blob/master/gif/SpeedUpAndBreak.gif)
* ←(LeftArrow) ： 向左轉

![TurnLeft](https://github.com/assistantor/icg2020_mid/blob/master/gif/TurnLeft.gif)
* →(RightArrow)： 向右轉

![TurnRight](https://github.com/assistantor/icg2020_mid/blob/master/gif/TurnRight.gif)
***
> ### 延伸操作：
* B  　  ： 倒車

![Back](https://github.com/assistantor/icg2020_mid/blob/master/gif/Back.gif)
* Space　： 切換車輛

![SelectCar](https://github.com/assistantor/icg2020_mid/blob/master/gif/SelectCar.gif)
* Z  　  ： [切換輔助模式](https://github.com/assistantor/icg2020_mid/wiki/Parking-Assistance)

![DriveAssist](https://github.com/assistantor/icg2020_mid/blob/master/gif/DriveAssist.gif)
* X + ← or →  ： 方向轉正

![TurnReset](https://github.com/assistantor/icg2020_mid/blob/master/gif/TurnReset.gif)
***
> ### 嘗試性功能
* ↑ + ←　or → + LeftShift ： 甩尾/飄移

![Drifting](https://github.com/assistantor/icg2020_mid/blob/master/gif/Drifting.gif)

***
## 控制邏輯
由Script - CarGame接受所有輸入。

### 控制優先度
1. 　↓　＞　B　＞　↑　＞　↑ + ←　or → + LeftShift
> 先判定是否踩剎車，再判定是否踩油門（前進檔或後退檔），最後判定是否甩尾。

2. 　X + ← or →　＞　←　or　→
> 先判定是否將方向回正，再判定轉向。

3. 　Space　＞　Z
> 切換車輛將強制解除輔助模式。
> ※切換車輛會使原車輛依照最後的速度、轉向繼續運行（速度會衰減）。

### 事件優先度
1. 　Collision　＞　DriveAssist
> 碰撞事件有最高優先度，若事件發生當下在輔助模式，將強制解除輔助模式。
2. 　DriveAssist　＞　Trigger
> 觸發事件不會強制解除輔助模式。


***

> [Back to Top](https://github.com/assistantor/icg2020_mid/wiki/Car-Motion-Behavior-and-Keyboard-Control#總覽)
> > 撰寫人：陳皇佐