## CSV TestNG Dataprovider
Assuming that the CSV is defined as below with name **random_comma_seperated_value.csv**
```csv
param1,param2,param3
hi,bye,hello
bye,hi,hello
hello,hi,bye
```

```java
@DataProvider(parallel=true)
public Object[][] csvDataRead() throws Exception {
  String path = "src/test/resources/random_comma_seperated_value.csv";
  ExtUtils ext = new CSVUtils("src/test/resources/random_comma_seperated_value.csv");
  return ext.parseData();
}
```

**If it has column names, we need to skip the first row read.**

```java
@DataProvider(parallel=true)
public Object[][] csvDataRead() throws Exception {
  String path = "src/test/resources/random_comma_seperated_value.csv";
  ExtUtils ext = new CSVUtils("src/test/resources/random_comma_seperated_value.csv", true);
  return ext.parseData();
}
```

```java
@Test(dataProvider = "csvDataRead", dataProviderClass = ExtDataProvider.class)
public void csvRead(String param1, String param2, String param3) {
  System.out.print(param1 + ",");
  System.out.print(param2 + ",");
  System.out.print(param3);
  System.out.println();
}
```