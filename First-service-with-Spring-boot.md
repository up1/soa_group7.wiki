หลังจากเราได้ทำการติดตั้ง [[Java|Setup-Java]] และ [[Apache Maven|Setup-Apache-Maven]] แล้ว เราจะลองทำการทดสอบรัน Demo Service โดยใช้ [Spring Boot](https://projects.spring.io/spring-boot/)

=========
### ขั้นตอนการทดสอบรัน Demo

1. ทำการ Clone Demo จาก <https://github.com/up1/demo-service.git>

2. เปิด CMD ทำการเปลี่ยน Directory ไปยังโฟลเดอร์ที่ได้จากการ Clone

    ```winbatch
    cd "<path to demo-service>/user-service"
    ```
    ตัวอย่าง
    
    [[images/First-service-with-Spring-boot/change_to_clone_folder.png]]

3. ทำการ Build Package โดยใช้ Apache Maven

    ```winbatch
    mvn clean
    mvn package

    # Or combine

    mvn clean package
    ```

    สำหรับคำสั่ง `mvn clean` จะทำการลบล้างส่วนที่ได้ทำการ compile (หรือ build) ไว้แล้ว ส่วน `mvn package` จะทำการ build package ให้ได้ .jar ออกมาเพื่อนำไปใช้สำหรับในการรันโปรแกรม (.jar คือ Executable program สำหรับ java ซึ่งเป็นการรวมไฟล์ทีได้ Compile ไว้เหมือน .zip)

    ในการรัน `mvn package` Apache Maven จะทำการตรวจสอบและดาวน์โหลด **Library** ที่จำเป็นต่อการรันโปรแกรม (ซึ่งก็คือ Spring Boot) ก่อนทำการ Build (ซึ่งถ้าได้ทำการดาวน์โหลดไว้แล้ว หรือ ไม่มีการอัพเดทใดๆก็จะทำการข้ามขั้นตอนนี้ไป และเริ่มการ Build)

4. ทดสอบรัน Demo

    ```winbatch
    java -jar target/user-service.jar
    ```

    [[images/First-service-with-Spring-boot/test-run-demo.png]]

5. ทำการทดสอบ Service โดยการทดสอบผ่าน Web Browser เข้าไปยัง url: <http://localhost:9001/user> เพื่อดูว่าสามารถรัน Demo ได้สมบูรณ์

    [[images/First-service-with-Spring-boot/test-demo-web.png]]