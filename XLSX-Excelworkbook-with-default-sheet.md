## XLSX Excelworkbook with default sheet

Assuming that we have 2 columns in the 

excelworkbook name **workbookName.xlsx**

and with default sheet name (**Sheet1**)

```java
@DataProvider
public Object[][] excelSheetDataRead() throws Exception {
 String path = "src/test/resources/workbookName.xlsx";
 return new ExcelLibrary(path).readFromExcelDataForTestNGDataProvider();
}
```


```java
@Test(dataProvider = "excelSheetDataRead", dataProviderClass = ExtDataProvider.class)
public void excelReadFromASingleWorkbook(String param1, String param2) {
 System.out.print(param1 + ",");
 System.out.print(param2);
 System.out.println();
}
```