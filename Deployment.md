1\. Create file ```src/main/resources/application-staging-secret.properties``` with content

```
# Profile containing the credentials for our staging mysql instance on the live server
# NOT UNDER VERSION CONTROL 

spring.datasource.username=root
spring.datasource.password=xxx
```

2\. call ```gradle deploy```