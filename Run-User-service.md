# ขั้นตอนการรัน User-service

เริ่มจากการเตรียม Database ก่อน ถ้ามี Database แล้วข้ามขั้นตอนเหล่านี้ไปได้เลย

 1. เข้าเว็บ https://dev.mysql.com/downloads/ เพื่อโหลด MySQL Workbench และติดตั้ง MySQL กำหนด port user password
 2. กดปุ่ม windows แล้วพิมพ์ว่า service จากนั้นหา MySQL กดคลิกขวาแล้ว start
 3. เปิด MySQL Workbench กดที่ Local Instance ใส่ password จากนั้นกด new schema ตั้งชื่อว่า demo แล้วกด apply

 ![Imgur](http://i.imgur.com/Km1hRU5.png)

#การรัน service ผ่าน IntelliJ IDEA 

 1. Clone User-service from GitHub

    ```bash
    $git clone git@github.com:up1/soa_group7.git
    ```
 2. กด import project เลือกที่อยู่โปรเจค จากนั้นเลือก import project from external model 
 ![Imgur](http://i.imgur.com/YSk1mhK.png)
 ![Imgur](http://i.imgur.com/2nV2fBA.png)
 3. เลือก maven จากนั้นกด next ไปเรื่อยๆ แล้วกด finish
 ![Imgur](http://i.imgur.com/aB5rFMP.png)
 4. Edit your datasource driver, url, username, and password
 ![Imgur](http://i.imgur.com/rY98rfb.png)
 5. Run service by click Run > Run 'UserServiceApplication' or press ^R (macOS), Shift + F10 (Windows)
 ![Imgur](http://i.imgur.com/Jr0mSVB.png)
 6. เข้า browser แล้วเข้า http://localhost:9001/user (Query first 10 users)
 ![Imgur](http://i.imgur.com/Qs3jN2y.png)
 7. You can customize paginate by add parameter `page` and `item_per_page` (e.g. [http://127.0.0.1:9001/users?page=5&item_per_page=2](http://127.0.0.1:9001/users?page=5&item_per_page=2))
 ![Imgur](http://i.imgur.com/qOF0LKz.png)