
**Spark Architecture:**<br>
<img width="1075" alt="Screen Shot 2022-12-23 at 8 02 12 PM" src="https://user-images.githubusercontent.com/15185122/209417535-950604a4-84d7-4d46-bd0c-c84fad35a422.png">

We have 2 kinds of Node <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Master Node<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Worker Node<br>

|Master Node|Worker Nodes|Worker Node with Driver|
|-----------|------------|-----------------------|
|Manages all Worker Nodes & executes Application Code in Executor JVM|Executes Application Code in Executor JVM|Driver which assigns the Application Code to Worker & <br> executes Application Code in Executor JVM|
|Master Node will control the Worker Node with Driver||| 

i)Data Partition is loaded into Memory<br>
ii)Task are Threads which executes the Application Code<br>

|Data Set|Data Frame|
|-----|-----|
|DataSet<UserDefinedPOJO>|DataSet<Row>|
|It loads UserDefined Java pojo classes|It loads json, xml, Database tables and so|
|--|Its more efficient Query optimizers known as tungsten|
|Convert UserDefined DataSet to DataFrame for efficient Optimization||
|It needs to be converted to DataFrame for using inbuilt functions||

|Steps|Object Name|Action|
|----|---|-----|
|Step 1:Establishing Connection to Spark Master|SparkSession|MasterNode,|
|Step 2:Reading Input from AWS S3 and convert to Dataset|Dataset<Row>|spark.read()-Reading Object<br>load()-Loading file<br>df.withColumn()-Add column<br>df.show()-Show Dataset<br>|
|Step 3:Transform the data |Filtering,Sorting|df.filter()- Filtering<br>orderBy - Sorting<br>|
|Step 4:Write the Data |df.write()<br>.mode(SaveMode.Overwrite)<br>||

**Reading Input format:**<br>

|Input Format|Usage|
|---|---|
|.option("header","true")| if Title column is present then True|
|.option("multiline","true")|if a single row data is present in multiple lines|
|.option("sep",";")|Separator between each column|
|.option("quote","^")|Consider ^ as quotes|
|.option("dateFormat","M/d/y")|Date Format is read based on the following format|
|.option("inferSchema",true)|Spark should figure out the Schema & datatype|
|.schema(schema)|If UserDefined Schema type needs to be used ,<br> Ex: StructType schema=DataTypes.createStructType(new StructField[]{<br>DataTypes.createStructField("field_name",DataTypes.IntegerType,isNullable)<br>}|
|.load("src/main/resources/a.txt")|Read the data from file path|


**Transforming Input format :** <br>

|Transforming Format|Usage|References|
|---|---|--|
|Creating New Column|df.withColumn("newColName","data")||
|Creating New Column from inner field|df.withColumn("newColName",df.col("outerFieldName.innerFieldName"))||
|Filtering by a specific column values<br>Converting that field to lowercase values and contains park |df.filter("lower(fieldName) like '%park%' ")<br> df.filter("value NOT IN "+ arr)||
|Where by a specific column|df.where(df.col("gpa").gt(3.0).and(df.col("gpa").lt(4.5)) )|Its exactly same as filter condition|
|Renaming Column|df.withColumnRenamed("newColumnName","oldColumnName")||
|Grouping & ordering by Count|df=df.groupBy("specificColumn").count();<br> df = df.orderBy(df.col("count").count());||
|No Data to supply to column|df.withColumn("nullValColumnName",lit("UNKNOWN"))||
|Dropping a column|df.drop("oldColName")<br> If needed Extract Values and only then Drop||
|Getting first Index and second Index to a specific column| df.withColumn("geoX",df.col("fieldName.innerfieldName").getItem(0))<br>df.withColumn("geoX",df.col("fieldName.innerfieldName").getItem(1))||
|Joining 2 DataFrames|df1.unionByName(df2) - Irrespective of order , joining based on column Name<br> df1.union(df2) - columns order in both dataframes should match||
|Joining 2 DataFrames based on specific column|df1.join(df2,df1.col("col1").equalTo(df2.col("col1")));<br>//They are joining df1 & df2 based on col1||
|Joining 2 DataFrames and Selecting only specific columns|df1.join(df2,df1.col("col1").equalTo(df2.col("col1")))<br>.select("col1","col2",df1.col("ambiguosColumn")).show()||
|Finding common between 2 DataFrames|df1.intersect(df2)||
|Except of DataFrames1 in DataFrames2|df1.except(df2)||
|Converting DataSet to DataFrame|ds.toDF()||
|Converting DataFrame to DataSet|df.as(Encoders.STRING())||
|Creating a new DataSet|sparkSession.createDataset(userDefinedObj,Encoders.STRING())||
|Mapping Function|ds.map((MapFunction<String,String>)row->row+"Add Text",Encoders.STRING());<br>//Passing lambda in 1st parameter,Encoder format in 2nd parameter|Needed to implement MapFunction |
|Reducing Function|ds.reduce(new StringReducer());<br><br> class StringReducer implements ReduceFunction<String,Serializable>{<br> @Override<br>public String call(String v1,String v2){<br> &nbsp;&nbsp;&nbsp;&nbsp;return v1+v2;<br> }<br> //Passing 2 Input parameters and getting 1 output result|Needed to implement ReduceFunction|
|flatMap Function| df.flatMap(new LineMapper(),Encoders.STRING());<br> //Param with 1 input and generates multiple outputs<br> //Its exact opposite of Reduce function |Needed to implement FlatMapFunction |
|Count by Particular column|df.groupBy("col1").agg(count("col1").as("ColCount"))||
|Max by Particular column|df.groupBy("col1").agg(max("col1").as("maxColCount"))||
|Multiple Aggregate functions together|df.groupBy("col1").agg(<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;count("col1").as("ColCount")<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;max("col1").as("maxColCount")<br>);||

**Print the Details:**<br>

|Input Format|Usage|Customization|
|--|--|----|
|df.show()|Print the DataSet Frame|df.show(7)-Only 7 rows,<br>df.show(7,90)- After 90 characters truncate|
|df.printSchema()|Print the Schema which is fetched|

When nested json is put into DataSet , only the values of nested fields will be present in Dataset.<br>For Ex: {<br>&nbsp;&nbsp;&nbsp;&nbsp;"address":{<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"city":"cbe"<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>}<br> which will give the dataset value as <br> 
|address|
|---|
|cbe|
                                          
