# Hadoop MapReduce WordCount
## 📌 Project Overview

This project implements a WordCount application using Hadoop MapReduce on a Docker-based Hadoop cluster.
It processes a text dataset and counts the frequency of each word.

## ⚙️ Approach and Implementation

### Mapper (WordMapper.java)

Splits each line into words using StringTokenizer.

Ignores words shorter than 3 characters.

Emits key-value pairs (word, 1).

### Reducer (WordReducer.java)

Aggregates the values for each word.

Emits (word, total count).

### Driver (Controller.java)

Configures the job and sets the mapper, reducer, and input/output paths.

## 🚀 Execution Steps
### 1. Start Hadoop Cluster
```text
docker compose up -d

## 2. Build the Project with Maven
```text
mvn clean package


This generates the JAR file at:
```text
target/WordCountUsingHadoop-0.0.1-SNAPSHOT.jar

## 3. Copy JAR and Input File to ResourceManager Container
```text
docker cp target/WordCountUsingHadoop-0.0.1-SNAPSHOT.jar resourcemanager:/opt/hadoop-3.2.1/share/hadoop/mapreduce/
docker cp shared-folder/input/data/input.txt resourcemanager:/opt/hadoop-3.2.1/share/hadoop/mapreduce/

## 4. Enter the ResourceManager Container
```text
docker exec -it resourcemanager /bin/bash
cd /opt/hadoop-3.2.1/share/hadoop/mapreduce/

## 5. Load Input into HDFS
```text
hadoop fs -mkdir -p /input/data
hadoop fs -put -f ./input.txt /input/data

## 6. Run the MapReduce Job
```text
hadoop jar WordCountUsingHadoop-0.0.1-SNAPSHOT.jar com.example.controller.Controller /input/data/input.txt /output1


⚠️ If /output1 already exists, remove it with:
```text
hadoop fs -rm -r /output1

## 7. View Job Output in HDFS
```text
hadoop fs -cat /output1/*

## 8. Copy Output from HDFS to Local Machine

Inside container:
```text
hdfs dfs -get /output1 /opt/hadoop-3.2.1/share/hadoop/mapreduce/
exit


Outside container (PowerShell):
```text
docker cp resourcemanager:/opt/hadoop-3.2.1/share/hadoop/mapreduce/output1/ shared-folder/output/

## 9. Final Results Location
```text
shared-folder/output/output1/part-r-00000

# ⚡ Challenges & Solutions

 Maven not recognized → fixed by setting JAVA_HOME and adding Maven bin to PATH.

 HDFS output folder already exists → resolved by running hadoop fs -rm -r /output1.

 File not found → solved by copying input.txt to the container before running hdfs put.

## 📥 Input Dataset (input.txt)
```text
Hadoop makes data processing easy.
Hadoop helps analyze big data.
Big data needs scalable systems.

## 📤 Actual Output (part-r-00000)
```text
Hadoop     2
data       2
data.      1
makes      1
systems.   1
helps      1
scalable   1
needs      1
analyze    1
easy.      1
processing 1
Big        1
big        1
