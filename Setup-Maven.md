```winbatch
set MAVEN_HOME=D:\soa\apache-maven
set PATH=.;%MAVEN_HOME%\bin;%PATH%
```

another solution

```winbatch
setx MAVEN_HOME "D:\soa\apache-maven-3.3.9"
setx PATH "%PATH;%%MAVEN_HOME%\bin;"
```