### 1.Using Column name and row number

```java
String path = "src/test/resources/sample.csv";
ExtUtils ext = new CSVUtils(path);
ext.parseData();
ext.readCell("columnName", 2);
```

### 2.Using Column number and row number

```java
String path = "src/test/resources/sample.csv";
ExtUtils ext = new CSVUtils(path);
ext.parseData();
ext.readCell(3, 1);
```