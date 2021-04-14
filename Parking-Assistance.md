# 效果呈現

藉由標示前後輪前後輪方向，示意該角度下迴轉中心，輔助判別車輛行進方向。

![Drive Assist 2](https://github.com/assistantor/icg2020_mid/blob/master/gif/DriveAssist_2.gif)

***

# 輔助模式功能

### 輔助線
> 開啟輔助線段，並使車輛半透明化。

### 取消[轉向自動轉正](https://github.com/assistantor/icg2020_mid/wiki/Car-Motion-Behavior-and-Keyboard-Control#%E8%BD%89%E5%90%91%E8%87%AA%E5%8B%95%E5%9B%9E%E6%AD%A3)
> 便於維持行進方向。

### 拉近鏡頭
> 便於操作。
> 
> 當車速過快時取消拉近。
> 
> 拉近時將鏡頭重新定位。

![Drive Assist 3](https://github.com/assistantor/icg2020_mid/blob/master/gif/DriveAssist_3.gif)

![Drive Assist 4](https://github.com/assistantor/icg2020_mid/blob/master/gif/DriveAssist_4.gif)

***

# 控制邏輯

### 輔助線
* 透過[修正前輪角度](https://github.com/assistantor/icg2020_mid/wiki/Car-Motion-Behavior-and-Keyboard-Control#%E5%89%8D%E8%BC%AA%E8%A7%92%E5%BA%A6%E4%BF%AE%E6%AD%A3)使前輪角度對準迴轉中心。
* 將輔助線掛在前後輪之下(作為其子物件)，控制線段位置即可使其交會於迴轉中心。
* 配合鍵盤控制輔助模式開啟與否，決定是否顯示。

#### DriveAssist
```
    public void On(CarEntity m_car)
    {
        m_car.frontLineLeft.GetComponent<SpriteRenderer>().color = new Color(1, 1, 1, 1);
        m_car.frontLineRight.GetComponent<SpriteRenderer>().color = new Color(1, 1, 1, 1);
        m_car.backLine.GetComponent<SpriteRenderer>().color = new Color(1, 1, 1, 1);
        m_car.CarTranslucent();
    }
    public void Off(CarEntity m_car)
    {
        m_car.frontLineLeft.GetComponent<SpriteRenderer>().color = new Color(1, 1, 1, 0);
        m_car.frontLineRight.GetComponent<SpriteRenderer>().color = new Color(1, 1, 1, 0);
        m_car.backLine.GetComponent<SpriteRenderer>().color = new Color(1, 1, 1, 0);
        m_car.ResetTranslucent();
    }
    public void Turn(CarEntity m_car)
    {
        angle = m_car.FrontWheelAngle;
        float f = -angle / m_car.AngleLimit;
        if(angle > 0)
        {
            m_car.frontLineRight.transform.localPosition = new Vector3(2 * f , 0, m_car.frontLineRight.transform.localPosition.z);
            m_car.frontLineLeft.transform.localPosition  = new Vector3(f , 0, m_car.frontLineLeft.transform.localPosition.z);
        }
        else
        {
            m_car.frontLineRight.transform.localPosition = new Vector3(f , 0, m_car.frontLineRight.transform.localPosition.z);
            m_car.frontLineLeft.transform.localPosition  = new Vector3(2 * f, 0, m_car.frontLineLeft.transform.localPosition.z);
        }
        m_car.backLine.transform.localPosition = new Vector3(f , -0.5f, m_car.frontLineLeft.transform.localPosition.z);
    }
```

### 鏡頭控制

* 在CarControl中根據輸入指令將對應bool值傳入CarEntity及DriveAssist。
* 在DriveAssist中以bool值紀錄是否開啟輔助模式。
* 在CarEntity中以bool值紀錄是否要開啟輔助模式(與DriveAssist同步)以及是否要將鏡頭拉近。
* 在TracingCameraEntity中根據CarEntity之速度與上述紀錄值作出最終判斷。

#### TracingCameraEntity LateUpdate
```
        if (!(m_TargetObject.IsDriveAssistOn))
        {
            // Turn off the function when Select another car.
            DriveAssistanceOff();
        }

        Debug.Log(m_TargetObject.IsCameraZoomIn);

        if (m_TargetObject.IsCameraZoomIn || driveAssistance)
        {
            if (m_TargetObject.Velocity < 5)
            {
                ZoomInMode();
                return;
            }
        }

        Invoke("CameraSize", 0.3f);
```
***

> [Back To Top](https://github.com/assistantor/icg2020_mid/wiki/Parking-Assistance#效果呈現)
> > 撰寫人：陳皇佐