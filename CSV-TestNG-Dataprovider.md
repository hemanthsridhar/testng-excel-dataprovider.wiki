## CSV TestNG Dataprovider
Assuming that the CSV is defined as below with name **random_comma_seperated_value.csv**
```csv
param1 | param2 | param3
hi,bye,hello
bye,hi,hello
hello,hi,bye
```

```java
    @DataProvider
    public Iterator<Object[]> csvDataRead() throws Exception {
        String path = "src/test/resources/random_comma_seperated_value.csv");
        return new CSVLibrary().parseCSVData(path);
    }
```



**IMPORTANT NOTE :** The read operation starts from the second row so that we can name each column.