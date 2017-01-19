สำหรับใส่คำอธิบาย

==========
### ขั้นตอนการติดตั้ง Apache Maven
* Windows
1. ทำการดาวน์โหลด [Apache Maven](https://maven.apache.org/download.cgi) (เลือก Binary zip archive)

2. Extract file ไปยังไดรฟ์ C: (หรือไปยังพื้นที่ที่ต้องการจัดเก็บ)

3. เพิ่ม Environment Path ไปยัง Apache Maven เพื่อให้สามารถรันคำสั่ง mvn ได้
    1. เปิด CMD
    2. ทำการรัน 2 คำสั่งนี้
        ```winbatch
        setx MAVEN_HOME "<Path to Apache Maven>"
        setx PATH "%PATH;%%MAVEN_HOME%\bin;"
        ```
        ตัวอย่าง

        [[images/Setup-Apache-Maven/setx_maven_home.png]]

        [[images/Setup-Apache-Maven/setx_maven_path.png]]

4. ทำการรันคำสั่ง `mvn -version` ใน CMD เพื่อทดสอบการทำงาน

    [[images/Setup-Apache-Maven/mvn_version.png]]

* macOS
    ```sh
    $brew install maven
    ```

    ![win](http://m.memegen.com/trs0z6.jpg)