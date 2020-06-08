Under WISHING_APP_HOME lets create data folder.

![](https://github.com/mnadeem/wishing-app/raw/master/docs/data_folder.png)

Under **WISHING_APP_HOME/data** folder lets add all the worksheets you have

Lets say you have got two files to load, and those files are **workbook1.xlsx** and **workbook2.xlsx**

In this case `app.count.excel_files=2` should be defined in your `application.properties`

### Workbook level keys

* `app.count.excel_files` : Number of excel files to load
* `app.name<index>.excel_file` : Name of the excel file at <index>
* `app.number<index>.excel_sheet` : Excel sheet number in the given workbook at <index>

### Column level keys in a given sheet

* `app.name<index>.column` : Column index for **name** column (mandatory)
* `app.email<index>.column` : Column index for **email** column (mandatory) 
* `app.dob<index>.column` : Column  index for **dob** column, these cells should be **date** and **not text** (at least one of dob or hire date column is required)
* `app.hire<index>.column` : Column index for hire date column, these cells should be **date** and **not text** (at least one of dob or hire date column is required)

```
## workbook 1
app.name1.excel_file=file:data/workbook1.xlsx
app.number1.excel_sheet=1
app.name1.column=1
app.email1.column=2
app.dob1.column=3
app.hire1.column=4

#app.name1.from=donotreply@nowhere.com
#app.name1.cc=

## workbook 2
app.name2.excel_file=file:data/workbook2.xlsx
app.number2.excel_sheet=1
app.name2.column=1
app.email2.column=2
app.dob2.column=3
app.hire2.column=4

#app.name2.from=donotreply@nowhere.com
#app.name2.cc=

```



#### Note
1. **Email** and **date** (Either dob or hire date) combination uniquely identify a wish.
2. You may optionally define workbook level configuration for `app.name<index>.from` and `app.name<index>.cc`

![](https://github.com/mnadeem/wishing-app/raw/master/docs/workbook_configurations.png)

## Various Options

1. We can load birthday report (name, email, dob) and anniversary (name, email, hire) report in separate excel files
2. We can load birthday report from sheet x and anniversary report from sheet y of same excel file
3. we can load an excel file having both birthday and anniversary data in same sheet (name, email, dob, hire).
4. We can load any combination of above.

## Next
**[Configurations Unleashed](https://github.com/mnadeem/wishing-app/wiki/Configurations-unleashed)**