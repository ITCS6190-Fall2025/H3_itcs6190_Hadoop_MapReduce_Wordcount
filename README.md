# Hadoop MapReduce WordCount  

This repository demonstrates a simple **WordCount** program using Hadoop MapReduce on a Docker-based Hadoop cluster.  
It processes a text dataset and produces the frequency of each word in the input file.  

---

## ⚙️ Approach and Implementation  

1. **Mapper Logic (WordMapper.java):**  
   - Uses `StringTokenizer` to split each line into words.  
   - Ignores words shorter than 3 characters.  
   - Emits key-value pairs `(word, 1)`.  

2. **Reducer Logic (WordReducer.java):**  
   - Aggregates the values for each word.  
   - Emits `(word, total count)` as the final result.  

3. **Driver (Controller.java):**  
   - Configures the job by setting the Mapper, Reducer, and Input/Output paths.  

---

## 🚀 Setup and Execution  

### 1. **Start the Hadoop Cluster**  
Run the following command to start Hadoop inside Docker:  

```bash
docker compose up -d
```

---

### 2. **Build the Project with Maven**  
Compile and package the project into a JAR file:  

```bash
mvn clean package
```

This generates the JAR at:  

```bash
target/WordCountUsingHadoop-0.0.1-SNAPSHOT.jar
```

---

### 3. **Copy JAR and Input File to ResourceManager Container**  
Copy the JAR and dataset into the Hadoop ResourceManager container:  

```bash
docker cp target/WordCountUsingHadoop-0.0.1-SNAPSHOT.jar resourcemanager:/opt/hadoop-3.2.1/share/hadoop/mapreduce/
docker cp shared-folder/input/data/input.txt resourcemanager:/opt/hadoop-3.2.1/share/hadoop/mapreduce/
```

---

### 4. **Enter the ResourceManager Container**  
Access the container and navigate to the Hadoop directory:  

```bash
docker exec -it resourcemanager /bin/bash
cd /opt/hadoop-3.2.1/share/hadoop/mapreduce/
```

---

### 5. **Load Input into HDFS**  
Create the HDFS input directory and upload the dataset:  

```bash
hadoop fs -mkdir -p /input/data
hadoop fs -put ./input.txt /input/data
```

---

### 6. **Run the MapReduce Job**  
Execute the WordCount program:  

```bash
hadoop jar WordCountUsingHadoop-0.0.1-SNAPSHOT.jar com.example.controller.Controller /input/data/input.txt /output1
```

⚠️ If `/output1` already exists, remove it first:  

```bash
hadoop fs -rm -r /output1
```

---

### 7. **View the Job Output in HDFS**  

```bash
hadoop fs -cat /output1/*
```

---

### 8. **Copy Output from HDFS to Local Machine**  

Inside the container:  
```bash
hdfs dfs -get /output1 /opt/hadoop-3.2.1/share/hadoop/mapreduce/
exit
```

Outside (host machine):  
```bash
docker cp resourcemanager:/opt/hadoop-3.2.1/share/hadoop/mapreduce/output1/ shared-folder/output/
```

---

## ⚡ Challenges & Solutions  

- **Maven not recognized** → Fixed by setting `JAVA_HOME` and adding Maven `bin` to `PATH`.  
- **HDFS output folder already exists** → Resolved by removing it with `hadoop fs -rm -r /output1`.  
- **File not found** → Solved by copying `input.txt` into the container before running `hdfs put`.  

---

## 📥 Input Dataset (input.txt)  

```bash
Hadoop makes data processing easy.
Hadoop helps analyze big data.
Big data needs scalable systems.
```

---

## 📤 Actual Output (part-r-00000)  

```bash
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
```
