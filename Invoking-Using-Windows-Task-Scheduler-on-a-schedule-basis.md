If you just want to execute the task once and manage the schedule externally (Windows Task Scheduler Or Unix Cron Job) then you have to set `app.schedule.externally_managed=true` in `application.properties` and make sure External source triggers execution on a regular basis daily. In this case we would use Windows Task Scheduler

### Step 1: Create a New Task

Click Create

![](https://github.com/mnadeem/wishing-app/raw/master/docs/wts_create_task.png)

Provide details

![](https://github.com/mnadeem/wishing-app/raw/master/docs/wts_general.png)

### Step 2: Trigger Details

![](https://github.com/mnadeem/wishing-app/raw/master/docs/wts_triggers.png)

### Step 3: Action Details
![](https://github.com/mnadeem/wishing-app/raw/master/docs/wts_actions.png)

### Step 4: Actions

![](https://github.com/mnadeem/wishing-app/raw/master/docs/wts_conditions.png)

### Step 5: View Task Details

![](https://github.com/mnadeem/wishing-app/raw/master/docs/wts_task_details.png)
