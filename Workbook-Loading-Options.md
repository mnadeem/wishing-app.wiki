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


![](https://github.com/mnadeem/wishing-app/raw/master/docs/column_mapping.png)


**Note** : **Email** and **date** (Either dob or hire date) combination uniquely identify a wish.

## Various Options

1. We can load birthday report (name, email, dob) and anniversary (name, email, hire) report in separate excel files
2. We can load birthday report from sheet x and anniversary report from sheet y of same excel file
3. we can load an excel file having both birthday and anniversary data in same sheet (name, email, dob, hire).
4. We can load any combination of above.

## Next
**[Configurations Unleashed](https://github.com/mnadeem/wishing-app/wiki/Configurations-unleashed)**