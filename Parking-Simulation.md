# 物件介紹
## 停車格

![ParkingPos](https://github.com/assistantor/icg2020_mid/blob/master/gif/ParkingPos.png)  

#### 外框
> * Script: ParkingPos
> * Box Collider 2D: is Trigger
> 
> 外框藉由ParkingPos整合內部中心及四個邊界的情況，判定車輛是否停在格內。
> #### 中心
> > * Script: CheckLine
> > * Box Collider 2D: is Trigger
> > 
> > 輔助ParkingPos判定。
> #### 上邊界
> > * Script: CheckLine
> > * Edge Collider 2D: is Trigger
> > 
> > 輔助ParkingPos判定。
> #### 下邊界
> > * Script: CheckLine
> > * Edge Collider 2D: is Trigger
> > 
> > 輔助ParkingPos判定。
> #### 左邊界
> > * Script: CheckLine
> > * Edge Collider 2D: is Trigger
> > 
> > 輔助ParkingPos判定。
> #### 右邊界
> > * Script: CheckLine
> > * Edge Collider 2D: is Trigger
> > 
> > 輔助ParkingPos判定。

***

# 效果呈現

[[https://github.com/assistantor/icg2020_mid/blob/master/gif/ParkingSimulation.gif]]

***

# 判斷邏輯

* 當車輛與內部物件互動時，根據其與車輛之互動關係以bool值紀錄在CheckLine中的isPassing。
* 將內部五個物件之isPassing值傳至ParkingPos做判斷。
* 當中心值為true且四個邊界值為false時，即代表停在格內(車輛有接觸到中心，且沒有接觸到四個邊界)。
 
### CheckLine
```
    void OnTriggerExit2D(Collider2D other)
    {
        m_car = other.gameObject.GetComponent<CarEntity>();
        if (m_car != null)
        {
            PassedLine();
        }
    }
    void OnTriggerStay2D(Collider2D other)
    {
        m_car = other.gameObject.GetComponent<CarEntity>();
        if (m_car != null)
        {
            PassingLine();
        }
    }
    public void PassingLine()
    {
        isPassing = true;
    }

    public void PassedLine()
    {
        isPassing = false;
```
### ParkingPos
```
    void OnTriggerStay2D(Collider2D other)
    {
        m_car = other.gameObject.GetComponent<CarEntity>();
        if (m_car != null)
        {
            Vector4 carColor = m_car.OriginalCarColor;
            Vector4 wheelColor = m_car.OriginalWheelColor;
            if (center.GetComponent<CheckLine>().IsPassing &&
            !(line1.GetComponent<CheckLine>().IsPassing) &&
            !(line2.GetComponent<CheckLine>().IsPassing) &&
            !(line3.GetComponent<CheckLine>().IsPassing) &&
            !(line4.GetComponent<CheckLine>().IsPassing))
            {
                Debug.Log("nice job.");
                m_car.CarChangeColor(new Color(0,1,0,m_car.CarColor.w), 
                    new Color(0, 1, 0, m_car.WheelColor.w));
            }
            else
            {
                Debug.Log("you're out");

                m_car.CarChangeColor(new Color(carColor.x, carColor.y, carColor.z, m_car.CarColor.w), 
                    new Color(wheelColor.x, wheelColor.y, wheelColor.z, m_car.WheelColor.w));
            }
        }
    }
```

  
***
> [Back To Top](https://github.com/assistantor/icg2020_mid/wiki/Parking-Simulation#物件介紹)
> > 撰寫人：陳皇佐