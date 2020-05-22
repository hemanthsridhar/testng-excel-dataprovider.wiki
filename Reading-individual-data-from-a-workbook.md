# Reading individual data from a workbook XLSX Format

### 1.Using Column name and row number from default sheet (Sheet1)
```java
ExcelLibrary excel = new ExcelLibrary("src/test/resources/workbook.xlsx");
excel.xlsxReadCell("columnName", 2);
```

### 2.Using Column number and row number from default sheet (Sheet1)
```java
ExcelLibrary excel = new ExcelLibrary("src/test/resources/workbook.xlsx");
excel.xlsxReadCell(3, 1);
```

### 3.Using Column name and row number from custom sheet name
```java
ExcelLibrary excel = new ExcelLibrary("src/test/resources/workbook.xlsx", "sheetName");
excel.xlsxReadCell("columnName", 2);
```

### 4.Using Column number and row number from custom sheet name
```java
ExcelLibrary excel = new ExcelLibrary("src/test/resources/workbook.xlsx", "sheetName");
excel.xlsxReadCell(3, 1);
```


# Reading individual data from a workbook XLS Format

### 1.Using Column name and row number from default sheet (Sheet1)
```java
ExcelLibrary excel = new ExcelLibrary("src/test/resources/workbook.xls");
excel.xlsReadCell("columnName", 2);
```

### 2.Using Column number and row number from default sheet (Sheet1)
```java
ExcelLibrary excel = new ExcelLibrary("src/test/resources/workbook.xls");
excel.xlsReadCell(3, 1);
```

### 3.Using Column name and row number from custom sheet name
```java
ExcelLibrary excel = new ExcelLibrary("src/test/resources/workbook.xls", "sheetName");
excel.xlsReadCell("columnName", 2);
```

### 4.Using Column number and row number from custom sheet name
```java
ExcelLibrary excel = new ExcelLibrary("src/test/resources/workbook.xls", "sheetName");
excel.xlsReadCell(3, 1);
```