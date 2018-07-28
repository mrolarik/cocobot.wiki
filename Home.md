# CocoBot -- Hybrid 3 wheels robotics
CocoBot เป็นหุ่นยนต์ที่ออกแบบให้สามารถทำงานได้แบบ Hybrid สามารถสั่งการควบคุมได้จาก Raspberry Pi และ NodeMCU โดยเป็นการควบคุมล้อจำนวน 2 ล้อ ให้เดินหน้าถอยหลัง และเลี้ยวซ้ายขวา ในอนาคตอันใกล้จะติดตั้ง ROS (Robot Operating System) (อ่านเพิ่มเติม: http://wiki.ros.org/) ลงไปใน Raspberry Pi และติดตั้ง Lidar Sensor เพื่อให้สามารถสร้างแผนที่ (Map) และทำการ Navigation ได้อัตโนมัติ

## CocoBot Specification
- NodeMCU/ESP8266  
- Raspberry Pi 3 Model B  
- x2 control wheels + 1 universal wheel  
- x2 Rechargeable LiPo battery  
- x1 Power switch
- x1 Toggle switch

![CocoBot](https://github.com/mrolarik/cocobot/blob/master/cocobot-image/cocobot-05.jpg "CocoBot")  
  
## Program - Raspberry Pi (RPi)
* [Installing ROS Kinetic on the Raspberry Pi](https://github.com/mrolarik/cocobot/wiki/Installing-ROS-Kinetic-on-the-Raspberry-Pi)
* [ทดสอบการทำงานของ Turtlesim](https://github.com/mrolarik/cocobot/wiki/%E0%B8%97%E0%B8%94%E0%B8%AA%E0%B8%AD%E0%B8%9A%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%97%E0%B8%B3%E0%B8%87%E0%B8%B2%E0%B8%99%E0%B8%82%E0%B8%AD%E0%B8%87-turtlesim)

![ROS Kinetic Kame](https://raw.githubusercontent.com/ros-infrastructure/artwork/master/distributions/kinetic.png)  
  
## Program - NodeMCU/ESP8266
* [using Blynk application to control NodeMCU ESP8266](https://github.com/mrolarik/cocobot/wiki/using-Blynk-application-to-control-NodeMCU-ESP8266)  
  
![NodeMCU-Arduino](https://4.bp.blogspot.com/-bT13NQ211xs/WHOflVdjzsI/AAAAAAAAASo/rSm0YJPKGmkc2-ovMFI_v3WdygbmOI4CwCLcB/s400/nodeMCU-logo-300x300.png)  
![Blynk](https://www.geekstips.com/wp-content/uploads/2017/02/IOT-project-with-Blynk-and-ESP8266-Geekstips.com-39.jpg "Blynk")  
  
![CocoBot](https://github.com/mrolarik/cocobot/blob/master/cocobot-image/cocobot-04.jpg "CocoBot")