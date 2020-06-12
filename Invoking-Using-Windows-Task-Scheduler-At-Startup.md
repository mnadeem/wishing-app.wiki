If you want to make sure the application runs in windows irrespective of system restarts then `app.schedule.externally_managed=false` in `application.properties` (Or remove this property since default is Application managed)

### Step 0 : Setup

![](https://github.com/mnadeem/wishing-app/raw/master/docs/app_running.png)

Add `app.schedule.externally_managed=true` in `application.properties` 

### Step 1: Create a New Task

Click Create

![](https://github.com/mnadeem/wishing-app/raw/master/docs/wtss_create_task.jpg)

Provide details

Configure for **Windows 10** is important
![](https://github.com/mnadeem/wishing-app/raw/master/docs/wtss_general.jpg)

### Step 2: Trigger Details

![](https://github.com/mnadeem/wishing-app/raw/master/docs/wtss_triggers.jpg)

### Step 3: Action Details

![](https://github.com/mnadeem/wishing-app/raw/master/docs/wtss_actions.jpg)

### Step 4: Actions
Make sure all the checkboxes are unchecked as shown below, **this is important**
![](https://github.com/mnadeem/wishing-app/raw/master/docs/wtss_conditions.jpg)

### Step 5: View Task Details

![](https://github.com/mnadeem/wishing-app/raw/master/docs/wtss_task_details.jpg)





