ตัวอย่างนี้ ได้ทดสอบการติดตั้ง ROS (Robot Operating System) เวอร์ชัน Kinetic ลงไปบน Raspberry Pi (RPi) 

## เตรียมความพร้อมก่อนติดตั้ง ROS
* สิ่งที่ต้องเตรียมความพร้อมคือ การติดตั้ง Linux เวอร์ชันที่สามารถทำงานบน ARM processor เช่น Ubuntu Mate (https://ubuntu-mate.org/),  Raspbian (https://www.raspberrypi.org/downloads/raspbian/), Xubuntu และ Lubuntu (http://ubuntu-pi-flavour-maker.org/download/) ลงไปบน SD Card
* สำหรับวิธีการติดตั้ง Ubuntu ลงไปบน SD Card หากใช้ MacOs เป็น OS ที่ใช้สำหรับติดตั้ง สามารถโหลดโปรแกรม apple Pi Baker โดยอ่านขั้นตอนวิธีได้จากบทความ [apple Pi Baker](https://github.com/mrolarik/simple-iot/wiki/applePi-Baker)
* หากเลือกติดตั้ง Ubuntu Mate ลงไปบน SD Card สามารถอ่านขั้นตอนได้จากบทความ [Installing Ubuntu Mate on Raspberry Pi](https://github.com/mrolarik/simple-iot/wiki/Installing-Ubuntu-Mate-on-Raspberry-Pi)  
  
หากติดตั้ง Ubuntu ลงไปบน SD Card และ Setup เสร็จสิ้น จากนั้นสามารถควบคุม RPi ได้ด้วยวิธีดังต่อไปนี้

## SSH: Remote control your RPi
* [การควบคุม Raspberry Pi ผ่าน ssh](https://github.com/mrolarik/simple-iot/wiki/%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%84%E0%B8%A7%E0%B8%9A%E0%B8%84%E0%B8%B8%E0%B8%A1-Raspberry-Pi-%E0%B8%9C%E0%B9%88%E0%B8%B2%E0%B8%99-ssh)  
* [การควบคุม Raspberry Pi ผ่านโปรแกรม MobaXterm](https://github.com/mrolarik/simple-iot/wiki/%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%84%E0%B8%A7%E0%B8%9A%E0%B8%84%E0%B8%B8%E0%B8%A1-Raspberry-Pi-%E0%B8%9C%E0%B9%88%E0%B8%B2%E0%B8%99%E0%B9%82%E0%B8%9B%E0%B8%A3%E0%B9%81%E0%B8%81%E0%B8%A3%E0%B8%A1-MobaXterm-%E0%B8%9A%E0%B8%99-Windows)
* [การควบคุม Raspberry Pi ผ่าน puTTY](https://github.com/mrolarik/simple-iot/wiki/%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%84%E0%B8%A7%E0%B8%9A%E0%B8%84%E0%B8%B8%E0%B8%A1-Raspberry-Pi-%E0%B8%9C%E0%B9%88%E0%B8%B2%E0%B8%99-puTTY)

## การติดตั้ง ROS - ROS Kinetic Kame
* การติดตั้ง ROS นั้นต้องทำผ่านหน้าจอ Terminal โดยพิมพ์คำสั่งผ่าน command line 
* สามารถอ่านรายละเอียดต่าง ๆ เช่น Tutorial, Documentaion หรือ Installing and Configuring ROS Environment ได้จากเว็บไซต์ http://wiki.ros.org
* เริ่มต้นให้เข้าไปที่เว็บไซต์ http://wiki.ros.org/ROS/Installation เพื่อเลือกเวอร์ชันของ ROS ที่จะติดตั้ง ในขณะนี้มีอยู่ 2 เวอร์ชันให้เลือก
1. [ROS Kinetic Kame](http://wiki.ros.org/kinetic/Installation)
2. [ROS Melodic Morenia](http://wiki.ros.org/melodic/Installation)

* ในกรณีนี้ให้เลือกติดตั้ง ROS Kinetic Kame (http://wiki.ros.org/kinetic/Installation)
* จากนั้นให้เลือก Platform โดยคลิกเลือกที่ Ubuntu (http://wiki.ros.org/kinetic/Installation/Ubuntu)
* เมื่อคลิกเข้าไปตามลำดับจะเจอวิธีการติดตั้ง ROS อย่างละเอียด

## ขั้นตอนในการติดตั้ง ROS Kinetic Kame