1. ทำการ Enable Actuator ของ Spring Boot โดยการใส่ dependency ในไฟล์ pom.xml

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
``` 

2. แล้วเราจะเข้าใช้งาน /health, /info, /metrics, /trace ได้

    ![](http://i.imgur.com/skF1xui.jpg)

3. ติดตั้ง Prometheus โหลดที่ https://prometheus.io/

4. ใส่ dependency Prometheus ในไฟล์ pom.xml 

```
<dependency>
    <groupId>com.moelholm</groupId>
    <artifactId>prometheus-spring-boot-starter</artifactId>
    <version>1.0.1</version>
</dependency>
```

5. เราก็จะใช้งาน Prometheus ได้ โดยการใช้ /prometheus

    ![](http://i.imgur.com/PazdeM9.jpg)
