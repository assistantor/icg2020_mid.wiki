# 總覽

* [操作](https://github.com/assistantor/icg2020_mid/wiki/Car-Motion-Behavior-and-Keyboard-Control#操作)
> * 基礎操作
> * 延伸操作
> * 嘗試性功能
* [控制邏輯](https://github.com/assistantor/icg2020_mid/wiki/Car-Motion-Behavior-and-Keyboard-Control#控制邏輯)
> * 控制優先度
> * 事件優先度
* [補充](https://github.com/assistantor/icg2020_mid/wiki/Car-Motion-Behavior-and-Keyboard-Control#補充)
> * 加速減速
> * 轉向自動回正
> * 前輪角度修正
> * 移動、轉向與甩尾/飄移

***
# 操作

> ### 基礎操作：
* ↑ (UpArrow)   ： 前進/加速
* ↓ (DownArrow) ： 煞車

![SpeedUpAndBreak](https://github.com/assistantor/icg2020_mid/blob/master/gif/SpeedUpAndBreak.gif)
* ← (LeftArrow) ： 向左轉

![TurnLeft](https://github.com/assistantor/icg2020_mid/blob/master/gif/TurnLeft.gif)
* → (RightArrow)： 向右轉

![TurnRight](https://github.com/assistantor/icg2020_mid/blob/master/gif/TurnRight.gif)
***
> ### 延伸操作：
* B  　  ： 倒車

![Back](https://github.com/assistantor/icg2020_mid/blob/master/gif/Back.gif)
* Space　： 切換車輛

![SelectCar](https://github.com/assistantor/icg2020_mid/blob/master/gif/SelectCar.gif)
* Z  　  ： 切換輔助模式[Parking Assistance](https://github.com/assistantor/icg2020_mid/wiki/Parking-Assistance)

![DriveAssist](https://github.com/assistantor/icg2020_mid/blob/master/gif/DriveAssist.gif)
* X or (← + →)  ： 方向轉正

![TurnReset](https://github.com/assistantor/icg2020_mid/blob/master/gif/TurnReset.gif)
***
> ### 嘗試性功能
* ↑ + (← or →) + LeftShift ： 甩尾/飄移

![Drifting](https://github.com/assistantor/icg2020_mid/blob/master/gif/Drifting.gif)

***

# 控制邏輯
由Script - CarGame接受所有輸入。

### 控制優先度
1. 　↓　＞　B　＞　↑ + (← or →) + LeftShift　＞　↑
> 先判定是否踩剎車，再判定是否踩油門後退，其後判定是否甩尾，最後判定是否純粹踩油門向前。

2. 　X　or (← + →)　＞　(← or →)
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
# 補充
本段落補充描述模擬車輛運作之模型。

### 加速減速
踩油門(SpeedUp and Back)給予車輛固定之加速度，剎車(Break)亦是如此。此外，模擬摩擦力之作用，給予一固定之加速度以模擬速度衰減(Decay)。

```
    public void SpeedUp()
    {
        m_Velocity = Mathf.Min(maxVelocity, m_Velocity + Time.deltaTime * acceleration);
    }
    public void Break()
    {
        m_Velocity = Mathf.Max(0f, m_Velocity - Time.deltaTime * deceleration);
    }
    public void Back()
    {
        if(!(Velocity > 0f))
        {
            m_Velocity = Mathf.Max(-5f, m_Velocity - Time.deltaTime * acceleration);
        }
        else
        {
            m_Velocity = Mathf.Max(-5f, m_Velocity - Time.deltaTime * deceleration);
        }
    }
    public void Decay()
    {
        if(m_Velocity > 0f)
        {
            m_Velocity = Mathf.Max(0f, m_Velocity - decayVelocity * Time.deltaTime);
        }
        else
        {
            m_Velocity = Mathf.Min(0f, m_Velocity + decayVelocity * Time.deltaTime);
        }
        if (m_SideVelocity > 0f)
        {
            m_SideVelocity = Mathf.Max(0, m_SideVelocity - (50f * decayVelocity + 2f * m_SideVelocity) * Time.deltaTime);
        }
        else
        {
            m_SideVelocity = Mathf.Min(0, m_SideVelocity + (50f * decayVelocity - 2f * m_SideVelocity) * Time.deltaTime);
        }
        m_SideDeltaMovement = m_SideVelocity * Time.fixedDeltaTime;
        m_DeltaMovement = m_Velocity * Time.fixedDeltaTime;
    }
```

### 轉向自動回正
不打方向盤只踩油門會使方向盤自動回正。輔助模式下不會觸發此功能。

```
    public void AutoTurnReset()
    {
        if (FrontWheelAngle > 0f)
        {
            m_FrontWheelAngle = Mathf.Max(
                m_FrontWheelAngle - Time.fixedDeltaTime * 0.3f * turnAngularVelocity, 0f);
        }
        else
        {
            m_FrontWheelAngle = Mathf.Min(
                m_FrontWheelAngle + Time.fixedDeltaTime * 0.3f * turnAngularVelocity, 0f);
        }
        UpdateWheels();
    }
```

### 前輪角度修正
原轉角&theta;<sub>w</sub>為車之中心軸之轉角，並非左右前輪之實際轉角。

![model](https://i.imgur.com/6cajsCI.png)

修正左右前輪角度，使其與迴轉中心相切，優化轉彎之視覺效果，並將其運算結果套用至輔助模式。

```
    public float[] WheelAngleCorrecter()
    {
        float[] correctAngle = new float[2];
        float radius = m_CarLength / Mathf.Tan(Mathf.Deg2Rad * m_FrontWheelAngle);
        correctAngle[0] = Mathf.Atan(m_CarLength / (radius - m_CarWidth/2)) * Mathf.Rad2Deg;
        correctAngle[1] = Mathf.Atan(m_CarLength / (radius + m_CarWidth/2)) * Mathf.Rad2Deg;
        return correctAngle;
    }
```

### 移動、轉向與甩尾/飄移
計算出角加速度，求得該幀旋轉角&theta;<sub>c</sub><sup>'</sup>；計算出加速度，求得該幀位移量d。

先旋轉車體後，再使車體沿轉向後方向行進d。

若先前有進行甩尾，則計算側向位移量s，並同樣在旋轉車體後沿車體側向行進s。
```
    public void Turn(string direction)
    {
        switch (direction)
        {
            case "left":
                m_FrontWheelAngle = Mathf.Clamp(
                m_FrontWheelAngle + Time.fixedDeltaTime * turnAngularVelocity,
                -WHEEL_ANGLE_LIMIT,
                WHEEL_ANGLE_LIMIT);
                UpdateWheels();
                break;
            case "right":
                m_FrontWheelAngle = Mathf.Clamp(
                m_FrontWheelAngle - Time.fixedDeltaTime * turnAngularVelocity,
                -WHEEL_ANGLE_LIMIT,
                WHEEL_ANGLE_LIMIT);
                UpdateWheels();
                break;
            default:
                Debug.Log("direction error!");
                break;
        }
    }
    public void Drifting(string direction)
    {
        switch (direction)
        {
            case "left":
                m_SideVelocity += 0.025f * m_Velocity;
                break;
            case "right":
                m_SideVelocity += -0.025f * m_Velocity;
                break;
            default:
                Debug.Log("direction error!");
                break;
        }
        m_Velocity = Mathf.Max(0f, m_Velocity - Time.deltaTime * 0.5f * deceleration);
        m_DeltaMovement = m_Velocity * Time.fixedDeltaTime;
        m_SideDeltaMovement = m_SideVelocity * Time.fixedDeltaTime;
    }
    public void UpdatePosition()
    {
        m_TurnAngle = 1f / CarLength *
                Mathf.Tan(Mathf.Deg2Rad * FrontWheelAngle) *
                DeltaMovement *
                Mathf.Rad2Deg;

        this.transform.Rotate(0f, 0f, m_TurnAngle);

        this.transform.Translate(Vector3.up * DeltaMovement + 
            Vector3.right * m_SideDeltaMovement);
        Debug.Log(m_SideVelocity);
        Decay();
    }
```
***

> [Back to Top](https://github.com/assistantor/icg2020_mid/wiki/Car-Motion-Behavior-and-Keyboard-Control#總覽)
> > 撰寫人：陳皇佐