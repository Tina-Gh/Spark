# Spark
Spark, Pyspark, Databricks


1. Open a <i>SparkSessions</i> by: 
. pyspark (or if not in the PATH: ./bin/pyspark) -> launches the pPython console
. spark-shell for scala (or if not in the PATH: ./bin/spark-shell) -> launches the Scala console
. spark-sql (or if not in the PATH: ./bin/spark-sql) -> launches the SQL console


2. Now, inside the <i>SparkSessions</i>, you can interactively use python, scala, or sql to run spark stuff: 
. spark -> double-checking if everything is good 


3. Then you can write an example code: 
. % in Python 
myRange = spark.range(1000).toDF("number")

. % in Scala
val myRange = spark.range(1000).toDF("number")
