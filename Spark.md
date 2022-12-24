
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

|Steps|Object Name|Action|
|----|---|-----|
|Step 1:Establishing Connection to Spark Master|SparkSession|MasterNode,|
|Step 2:Reading Input from AWS S3 and convert to Dataset|Dataset<Row>|spark.read()-Reading Object<br>load()-Loading file<br>df.withColumn()-Add column<br>df.show()-Show Dataset<br>|
|Step 3:Transform the data |Filtering,Sorting|df.filter()- Filtering<br>orderBy - Sorting<br>|
|Step 4:Write the Data |df.write()<br>.mode(SaveMode.Overwrite)<br>||

