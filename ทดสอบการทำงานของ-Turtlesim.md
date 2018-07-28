## Turtlesim
* เริ่มต้นด้วยการเปิด Terminal และสั่งให้ ros ทำงานด้วยคำสั่ง
```
$ roscore
```
![roscore](https://github.com/mrolarik/cocobot/blob/master/cocobot-image/turtlesim/turtlesim-01.png)  
* จากนั้นเปิด Terminal ใหม่ขึ้นมา และพิมพ์คำสั่ง rosrun เพื่อเปิดการทำงานของ turtlesim  
```
$ rosrun turtlesim turtlesim_node
```
![turtlesim](https://github.com/mrolarik/cocobot/blob/master/cocobot-image/turtlesim/turtlesim-02.png)  
* สุดท้ายแล้วเปิด Terminal ขึ้นมาใหม่ และพิมพ์คำสั่ง เพื่อให้สามารถควบคุมการทำงาน turtlesim โดยสั่งให้เต่า เดินหน้า ถอยหลัง เลี้ยวซ้ายขวา  
```
$ rosrun turtlesim turtle_teleop_key
```
![turtle_teleop_key](https://github.com/mrolarik/cocobot/blob/master/cocobot-image/turtlesim/turtlesim-03.png)
* สามารถดูตำแหน่ง x,y,z ของหุ่นเต่าจำลอง โดยพิมพ์คำสั่ง
```
$ rostopic echo /turtle1/cmd_vel
```
![cmd_vel](https://github.com/mrolarik/cocobot/blob/master/cocobot-image/turtlesim/turtlesim-04-cmd_vel.png)
* นอกจากดูตำแหน่ง x,y,z ยังสามารถดูตำแหน่ง theta, linear_velocity และ angular_velocity โดยใช้คำสั่ง
```
$ rostopic echo /turtle1/pose
```
![pose](https://github.com/mrolarik/cocobot/blob/master/cocobot-image/turtlesim/turtlesim-05-pose.png)

* สามารถเปิด GUI เพื่อแสดงกราฟแสดงการทำงานของ package (pkg) 

```
$ rosrun rqt_graph rqt_graph
```
![rqt_graph](https://github.com/mrolarik/cocobot/blob/master/cocobot-image/turtlesim/turtlesim-06-rqt_graph.png)
* หากต้องการให้แสดงค่าทางสถิติ ให้พิมพ์คำสั่งต่อไปนี้
```
$ rosparam set enable_statistics true
```
    
* ดูรายละเอียด Turtlesim เพิ่มเติมได้จากเว็บไซต์ http://wiki.ros.org/turtlesim
* ดูวิดีโอการทำงานของ Turtlesim ได้จาก youtube https://www.youtube.com/watch?v=PlS6YCu5CT4&t=84s
* ดูรายละเอียดการทำงานของ rqt_graph เพิ่มเติมได้จากเว็บไซต์ http://wiki.ros.org/rqt_graph