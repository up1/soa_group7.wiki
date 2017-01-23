1. ทำการดาวน์โหลดและติตตั้ง JDK (Java Development Kit)<br />
<http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html>

2. เพิ่ม Environment Path ไปยัง Java เพื่อให้สามารถรันคำสั่ง java และ javac ได้

    วิธีที่ 1

    1. เปิด CMD
    2. ทำการรัน 2 คำสั่งนี้
        ```winbatch
        setx JAVA_HOME "<Path to JDK>"
        setx PATH "%PATH;%%JAVA_HOME%\bin;"

        (from Pichai Sivawat)
        ```
        ตัวอย่าง

        [[images/Setup-Java/setx_java_home.png]]

        [[images/Setup-Java/setx_java_path.png]]

    วิธีที่ 2

    1. เข้า Control Panel->System and Security->System->Advanced system settings->Advance->Environment Variables
    2. คลิ้ก Path แล้วกด Edit ในช่อง Variable value 
    3. ใส่ JAVA_HOME="\<Path to JDK\>" แล้วกด OK
3. ทำการรันคำสั่ง `java -version` และ `javac -version` ใน CMD เพื่อตรวจสอบการทำงาน

    [[images/Setup-Java/java_version.png]]

    [[images/Setup-Java/javac_version.png]]