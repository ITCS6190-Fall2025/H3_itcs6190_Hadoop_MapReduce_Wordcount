# Hadoop MapReduce WordCount  

## 📌 Project Overview  
This project implements a WordCount application using Hadoop MapReduce on a Docker-based Hadoop cluster.  
It processes a text dataset and counts the frequency of each word.  

## ⚙️ Approach and Implementation  

### Mapper (WordMapper.java)  
- Splits each line into words using `StringTokenizer`.  
- Ignores words shorter than 3 characters.  
- Emits key-value pairs `(word, 1)`.  

### Reducer (WordReducer.java)  
- Aggregates the values for each word.  
- Emits `(word, total count)`.  

### Driver (Controller.java)  
- Configures the job and sets the mapper, reducer, and input/output paths.  

---

## 🚀 Execution Steps  

### 1. Start Hadoop Cluster  
```text
docker compose up -d

```markdown
### 2. Build the Project with Maven  
```text
mvn clean package
