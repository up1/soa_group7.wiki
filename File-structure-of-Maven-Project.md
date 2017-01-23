|Directory                      |Description|
|-------------------------------|-----------|
|src/main/java                  |รหัสต้นฉบับของโปรแกรม|
|src/main/resources		|ทรัพยากรของโปรแกรม|
|src/main/resources-filtered    |ทรัพยากรของโปรแกรมที่ถูกคัดกรอง (Starting with Maven 3.4.0, not yet released.)|
|src/main/filters               |ไฟล์ตัวกรองทรัพยากร|
|src/main/webapp                |รหัสต้นฉบับของเว็บแอปพลิเคชั่น|
|src/test/java                  |รหัสต้นฉบับของชุดทดสอบ|
|src/test/resources             |ทรัพยากรของชุดทดสอบ|
|src/test/resources-filtered    |ทรัพยากรของชุดทดสอบที่ถูกตัดกรอง (Starting with Maven 3.4.0, not yet released.)|
|src/test/filters               |ไฟล์ตัวคัดกรองทรัพยากรของชุดทดสอบ|
|src/it                         |Integration Tests (primarily for plugins)|
|src/assembly                   |Assembly descriptors|
|src/site                       |Site|
|LICENSE.txt                    |สัญญาอนุญาตของโปรเจค|
|NOTICE.txt                     |Notices and attributions required by libraries that the project depends on|
|README.txt                     |Readme ของโปรเจค|

ที่ด้านบนสุดของโปรเจค จะมีไฟล์ ``pom.xml`` ที่ใช้อธิบายโปรเจค และยังมีไฟล์เอกสารอื่น ๆ ที่ให้ผู้ใช้อ่านเช่น README.txt, LICENSE.txt

โครงสร้างของโปรเจคจะประกอบด้วยสองไดเรกทอรี่ย่อย ได้แก่ ``src`` และ ``target`` ไดเรกทอรี่อื่น ๆ ที่มีอยู่จะเป็น metadata เช่น CVS, .git หรือ .svn และโปรเจคย่อย 

ไดเรกทอรี่ ``target`` ใช้ในการจัดเก็บผลลัพธ์ของการ build

ไดเรกทอรี่ ``src`` ใช้ในการจัดเก็บรหัสต้นฉบับและทรัพยากรที่ใช้ในการ build โปรเจค โดยประกอบด้วยไดเรกทอรี่ย่อยต่าง ๆ 