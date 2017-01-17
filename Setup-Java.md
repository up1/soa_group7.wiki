1. ทำการดาวน์โหลดและติตตั้ง JDK (Java Development Kit)<br />
<http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html>

2. เพิ่ม Environment Path ไปยัง Java เพื่อให้สามารถรันคำสั่ง java และ javac ได้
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

3. ทำการรันคำสั่ง `java -version` และ `javac -version` ใน CMD เพื่อตรวจสอบการทำงาน

    [[images/Setup-Java/java_version.png]]

    [[images/Setup-Java/javac_version.png]]