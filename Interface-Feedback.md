# 效果呈現

![Interface Feedback](https://github.com/assistantor/icg2020_mid/blob/master/gif/InterfaceFeedback.gif)

***

# 物件反饋
各物件平時顯示在畫面左下角，惟鏡頭拉近時不顯示。

* 方向盤

 <img src="https://github.com/assistantor/icg2020_mid/blob/master/Assets/Images/steeringwheel%201.png" width = "300" alt="Steering Wheel" />

> 以一個方向轉到底540度全時對應前輪轉角。

* 油門

<img src="https://github.com/assistantor/icg2020_mid/blob/master/Assets/Images/gaspedal.png" width = "300" alt="Gas Padel" />

> 前進(Speed Up)及後退(Back)時觸發。

* 煞車

<img src="https://github.com/assistantor/icg2020_mid/blob/master/Assets/Images/break.png" width = "300" alt="Breaker" />

> 煞車(Break)及甩尾/飄移(Drifting)時觸發。

***

# 控制邏輯

### 固定位置
* 設為鏡頭之子物件。
* 依照鏡頭縮放調整座標(畫面右下角)。

#### TracingCamera LateUpdate
```
        m_Deformation = m_Camera.orthographicSize / m_OrthographicSize;
        m_DeformationA = Mathf.Max(0, m_Deformation-1);

        WheelSteering.transform.localScale = new Vector3 (1+m_DeformationA, 1+m_DeformationA, 0);
        WheelSteering.transform.position = 
            new Vector2(this.transform.position.x, this.transform.position.y) + new Vector2 (fixWheelSteering.x, fixWheelSteering.y)*m_Deformation;
        
        Breaker.transform.localScale = new Vector3 (1+m_DeformationA, 1+m_DeformationA, 0);
        Breaker.transform.position = 
            new Vector2(this.transform.position.x, this.transform.position.y) + new Vector2 (fixBreaker.x, fixBreaker.y)*m_Deformation;

        GasPedal.transform.localScale = new Vector3 (1+m_DeformationA, 1+m_DeformationA, 0);
        GasPedal.transform.position = 
            new Vector2(this.transform.position.x, this.transform.position.y) + new Vector2 (fixGasPedal.x, fixGasPedal.y)*m_Deformation;
```
### 方向盤 - 轉角對應
* 車輛前輪轉角對應方向盤左右轉角各540度(一圈半)。
* 在CarEntity中以float值紀錄前輪轉角。
* 在CarControl中將鏡頭對應之CarEntity其即時前輪轉角傳入OperatorEntity。
* 在OperatorEntity中調整。

#### OperatorEntity
```
    public void Rotation(CarEntity targetCar)
    {
        m_WheelSteeringAngle = targetCar.FrontWheelAngle / targetCar.AngleLimit * 540;
        UpdateRotation();
    }
```
### 觸發反饋、顯示/隱藏
* 藉由改變顏色達成。

#### OperatorEntity
```
    public void Press()
    {
        m_TargerRenderer.color = new Vector4 (1,1,1,GetColor.w);
    }
    public void ResetColor()
    {
        m_TargerRenderer.color = new Vector4(0.5f, 0.5f, 0.5f, GetColor.w);
    }
    public void Invisible()
    {
        m_TargerRenderer.color = new Vector4(GetColor.x, GetColor.y, GetColor.z, 0f);
    }
    public void Visible()
    {
        m_TargerRenderer.color = new Vector4(GetColor.x, GetColor.y, GetColor.z, 1f);
    }
```

> [Back To Top](https://github.com/assistantor/icg2020_mid/wiki/Interface-Feedback#效果呈現)
> > 介面設計：杜書瑋  
> > 撰寫人：陳皇佐