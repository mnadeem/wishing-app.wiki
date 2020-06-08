There are various configurations

## Image Configurations

Refer [this](https://github.com/mnadeem/wishing-app/wiki/Custom-wish-images-for-birthday-and-anniversary) for more details.

## Workbook Configurations

Refer [this](https://github.com/mnadeem/wishing-app/wiki/Workbook-Loading-Options) for more details.

## SMTP Configurations

```
spring.mail.default-encoding=UTF-8
spring.mail.host=smtp.gmail.com
spring.mail.username=YourEmail@gmail.com
spring.mail.password=GmailPAssword
spring.mail.port=587
spring.mail.protocol=smtp
spring.mail.test-connection=false
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```
### For corporate you may specify the following minimal configurations
```
spring.mail.host=<corporte_host>
spring.mail.port=<corporate_port>
spring.mail.protocol=smtp
```

## Application Level Configurations

## Logging Level Configurations

## Next
**[Various Options To Run](https://github.com/mnadeem/wishing-app/wiki/Running)**