Application to send birthday and anniversary wish emails easily and elegantly (Download, Configure and go).

Refer ***[this](https://github.com/mnadeem/wishing-app/wiki/Why-Wishing-Application)*** to know **Why Choose Wishing Application**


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
The above configuration would run the job every day at **10:00 AM**, if you want to change the schedule, add `app.schedule.corn` property in `application.properties`. 

For example, following would kick off the job daily at **12:30**

```
app.schedule.corn = 0 30 12 * * ?
```
Here is how keys are mapped to excel columns

![](https://github.com/mnadeem/wishing-app/raw/master/docs/column_mapping.png)

### Step 2: Go

And that's it, you are good to go. Double click **wishing-app-2.0.0**, It will run the application in background

![](https://github.com/mnadeem/wishing-app/raw/master/docs/app_running.png)

Alternatively you can go to command prompt and execute the `java -jar wishing-app-2.0.0.jar` command to execute it in foreground

![](https://github.com/mnadeem/wishing-app/raw/master/docs/app_cp.png)

## Next 

**[Details on customizing images](https://github.com/mnadeem/wishing-app/wiki/Custom-wish-images-for-birthday-and-anniversary)**