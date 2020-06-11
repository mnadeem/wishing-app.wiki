If you just want to execute the task once and manage the schedule externally (Windows Task Scheduler Or Unix Cron Job) then you have to set `app.schedule.externally_managed=true` in `application.properties` and make sure External source triggers execution on a regular basis daily. In this case we would use Windows Task Scheduler which would invoke wishing application on a regular basis.

### Step 0 : Setup

![](https://github.com/mnadeem/wishing-app/raw/master/docs/app_running.png)

Add `app.schedule.externally_managed=true` in `application.properties` 

### Step 1: Create a New Task

Click Create

![](https://github.com/mnadeem/wishing-app/raw/master/docs/wtss_create_task.jpg)

Provide details

![](https://github.com/mnadeem/wishing-app/raw/master/docs/wtss_general.jpg)

### Step 2: Trigger Details

![](https://github.com/mnadeem/wishing-app/raw/master/docs/wtss_triggers.jpg)

### Step 3: Action Details
![](https://github.com/mnadeem/wishing-app/raw/master/docs/wtss_actions.jpg)

### Step 4: Actions

![](https://github.com/mnadeem/wishing-app/raw/master/docs/wtss_conditions.jpg)

### Step 5: View Task Details

![](https://github.com/mnadeem/wishing-app/raw/master/docs/wtss_task_details.jpg)

Application invoked and shut down

![](https://github.com/mnadeem/wishing-app/raw/master/docs/wts_log.png)



