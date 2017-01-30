### ขั้นตอนการรัน User-service

เริ่มจากการเตรียม Database ก่อน ถ้ามี Database แล้วข้ามขั้นตอนเหล่านี้ไปได้เลย

  1. เข้าเว็บ https://dev.mysql.com/downloads/ เพื่อโหลด MySQL Workbench และติดตั้ง MySQL กำหนด port user password
  2. กดปุ่ม windows แล้วพิมพ์ว่า service จากนั้นหา MySQL กดคลิกขวาแล้ว start
  3. เปิด MySQL Workbench กดที่ Local Instance ใส่ password จากนั้นกด new schema ตั้งชื่อว่า demo แล้วกด apply
  4. แถบ schema ด้านล่างซ้าย ดับเบิ้ลคลิกที่ demo คลิกขวาที่ table กด create table ตั้งชื่อว่า users แล้วกำหนด column id, firstname, lastname แล้วกด apply
  5. กดคลิกขวาที่ table users แล้วเลือก select rows - limit 1000 แล้วกรอกข้อมูลลง datebase แล้วกด apply

การรัน service ผ่าน IntelliJ IDEA 

  1. กด import project เลือกที่อยู่โปรเจค จากนั้นเลือก import project from external model 
  2. เลือก maven จากนั้นกด next ไปเรื่อยๆ แล้วกด finish
  3. กด shift+F10 
  4. เข้า browser แล้วเข้า http://localhost:9001/user