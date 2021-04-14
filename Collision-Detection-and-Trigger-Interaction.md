# 碰撞事件
車輛與任何物件碰撞皆會使自身轉為紅色，並將鏡頭拉近；離開後延遲1秒再將鏡頭拉回。

![Collision](https://github.com/assistantor/icg2020_mid/blob/master/gif/Collision.gif)

> ## 路障

![Obstacle](https://github.com/assistantor/icg2020_mid/blob/master/Assets/Images/roadblock.png)

#### Component 
* Box Collider 2D
* Rigidbody 2D
* ObstacleEntity

#### 效果呈現
> 不論與任何物件碰撞，碰撞事件發生時將自身轉為紅色。
  
![Obstacle](https://github.com/assistantor/icg2020_mid/blob/master/gif/Obstacle.gif)

> ## 地圖邊界

<img src="https://github.com/assistantor/icg2020_mid/blob/master/Assets/Images/界2.png" width="500">
<img src="https://github.com/assistantor/icg2020_mid/blob/master/Assets/Images/地2.png" width="500">

#### Component 
* Polygon Collider 2D

#### 效果呈現
> 僅被動使碰撞車輛變色。

***

# 觸發事件
車輛依據觸發對象而有不同行為。

> ## 油桶

![Barrel](https://github.com/assistantor/icg2020_mid/blob/master/Assets/Images/barrel.png)
   
#### Component 
* Box Collider 2D 
 - [x] is Trigger
* CheckPoint

#### 效果呈現
> 物件與車輛接觸觸發後執行Destory。
> 
> 使車輛轉為綠色0.2秒後恢復。
  
![CheckPoint](https://github.com/assistantor/icg2020_mid/blob/master/gif/CheckPoint.gif)

> ## 停車格
### [Parking Simulation](https://github.com/assistantor/icg2020_mid/wiki/Parking-Simulation)   

![Parking Pos](https://github.com/assistantor/icg2020_mid/raw/master/gif/ParkingPos.png)

#### 效果呈現
> 判定車輛停在車格內後使其轉為綠色。
> 
> 一旦離開車位便使其顏色恢復。
  
![ParkingSimulation](https://github.com/assistantor/icg2020_mid/blob/master/gif/ParkingSimulation.gif)

***
# 互動邏輯

### 碰撞
* 分別在ObstacleEntity及CarEntity運行

#### ObstacleEntity
```
    void OnCollisionEnter2D(Collision2D collision)
    {
        m_TargerRenderer.color = Color.red;
    }
    void OnCollisionExit2D(Collision2D collision)
    {
        m_TargerRenderer.color = Color.white;
    }
```
#### CarEntity
```
    void  OnCollisionEnter2D(Collision2D collision)
    {
        DriveAssist m_DriveAssist = new DriveAssist();
        ChangeColor(Color.red);
        m_DriveAssist.Off(this);
        CameraZoomInOn();
        DriveAssistOff();
        Stop();
        Debug.Log("crash!");
    }
    void OnCollisionStay2D(Collision2D collision)
    {
        CancelInvoke();
    }
    void OnCollisionExit2D(Collision2D collision)
    {
        Invoke("CameraZoomInOff", 1f);
        ResetColor();
        ResetTranslucent();
    }
```

### 觸發 - 油桶
* 分別在CheckPoint及CarEntity運行

#### CheckPoint
```
    void OnTriggerEnter2D(Collider2D other)
    {
        CarEntity car = other.gameObject.GetComponent<CarEntity>();
        if (car != null)
        {
            GameObject.Destroy(this.gameObject);
        }
    }
```
#### CarEntity
```
    void OnTriggerEnter2D(Collider2D other)
    {
        CheckPoint checkPoint = other.gameObject.GetComponent<CheckPoint>();
        if (checkPoint != null)
        {
            Debug.Log("nice");
            ChangeColor(new Color(0, 1, 0, CarColor.w));
            this.Invoke("ResetColor", 0.2f);
        }
    }
```
### [觸發 - 停車格](https://github.com/assistantor/icg2020_mid/wiki/Parking-Simulation#判斷邏輯)

***

> [Back to top](https://github.com/assistantor/icg2020_mid/wiki/Collision-Detection-and-Trigger-Interaction#Collision#碰撞事件)  
> > 撰寫人：陳皇佐、許苡蕾