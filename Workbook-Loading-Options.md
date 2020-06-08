Under WISHING_APP_HOME lets create data folder.

![](https://github.com/mnadeem/wishing-app/raw/master/docs/data_folder.png)

Under **WISHING_APP_HOME/data** folder lets add all the worksheets you have

Lets say you have got two files to load, and those files are **workbook1.xlsx** and **workbook2.xlsx**

In this case `app.count.excel_files=2` should be defined in your `application.properties`

### Workbook level keys

* `app.count.excel_files` : Number of excel files to load
* `app.name<index>.excel_file` : Name of the excel file at <index>
* `app.number<index>.excel_sheet` : Excel sheet number in the given workbook at <index>

## Next
**[Configurations Unleashed](https://github.com/mnadeem/wishing-app/wiki/Configurations-unleashed)**