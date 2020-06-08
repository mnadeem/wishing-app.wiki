Application to send birthday and anniversary wish emails easily and elegantly (Download, Configure and go).

# Why
* Does it job (Sending Birthday and anniversary email wishes) very elegantly
* Highly Configurable : Load multiple workbooks, specify columns to load, different email details (from, cc) for each workbook, supports multiple LOBs within org
* Randomly choose images from different buckets (birthday and anniversary, anniversary duration)
* Support multiple SMTP servers: Gmail, hotmail, yahoo even corporate
* Run anywhere in local and in cloud, as docker container or as plain application
* Low footprint does not require database, S3, Nas storage or Web server
* Good Coding practices have been followed to allow for extension easily
* Robust documentation to kick started easily
* Download Configure and Run
* Customize When the job runs
* Different ways of loading workbook
* Only open-source application in this area

# Prerequisites
* Java 8
* Excel file with name, email, dob and hire date columns

# Getting Started
### Step 1: Download
Download the [binary](https://github.com/mnadeem/wishing-app/releases/tag/v2.0_release) from the release and place it under a folder ( `E:\wishing-app` for example) lets call it **WISHING_APP_HOME**

![](https://github.com/mnadeem/wishing-app/raw/master/docs/initial_app.png)

### Step 2: Configure

Place the excel file (With minimum name, email, dob and hire date columns) under WISHING_APP_HOME

Create `application.properties` file under WISHING_APP_HOME as follows

```
## workbook 1
app.name1.excel_file=file:population_report.xlsx
app.number1.excel_sheet=1
app.name1.column=1
app.email1.column=2
app.dob1.column=3
app.hire1.column=4


## Email Configuratin details
spring.mail.default-encoding=UTF-8
spring.mail.host=smtp.gmail.com
spring.mail.username=YourEmail@gmail.com
spring.mail.password=GmailPAssword
spring.mail.port=587
spring.mail.protocol=smtp
spring.mail.test-connection=false
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
spring.mail.debug=true

logging.file.name=logs/wishing-app.log
```
### Step 2: Go

And that's it, you are good to go. Double click the **wishing-app-2.0.0**

![](https://github.com/mnadeem/wishing-app/raw/master/docs/app_running.png)

Alternatively you can go to command prompt and execute the `java -jar wishing-app-2.0.0.jar` command

![](https://github.com/mnadeem/wishing-app/raw/master/docs/app_cp.png)