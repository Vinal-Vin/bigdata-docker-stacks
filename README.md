# Kafka & Hadoop Big Data Environment

This Docker Compose setup provides a complete big data environment for learning Kafka and Hadoop. Perfect for beginners who want to quickly get hands-on experience with both technologies.

## 🚀 What's Included

- **Kafka Ecosystem**: Single broker, Zookeeper, Web UI
- **Hadoop Ecosystem**: HDFS, YARN, MapReduce, History Server
- **Apache Spark**: Master and Worker nodes
- **Jupyter Notebook**: Interactive analysis environment
- **Sample Data**: Pre-loaded datasets for experimentation

## 📋 Prerequisites

- Docker Desktop installed
- At least 8GB RAM available for Docker
- Ports 2181, 8042, 8077, 8080, 8081, 8088, 8188, 8888, 9000, 9092, 9864, 9870 available

## 🏃‍♂️ Quick Start

### 1. Setup

```bash
# Clone or download these files to a directory
mkdir bigdata-environment
cd bigdata-environment

# Create required directories
mkdir -p sample-data notebooks spark-apps

# Download sample data (optional)
echo "user_id,name,email,signup_date" > sample-data/users.csv
echo "1,John Doe,john@example.com,2024-01-15" >> sample-data/users.csv
echo "2,Jane Smith,jane@example.com,2024-01-20" >> sample-data/users.csv
echo "3,Bob Johnson,bob@example.com,2024-01-25" >> sample-data/users.csv
```

### 2. Start the Environment

```bash
# Start all services
docker-compose up -d

# Check if all services are running
docker-compose ps
```

### 3. Wait for Services to Start

The environment takes 2-3 minutes to fully initialize. You can monitor progress:

```bash
# Watch logs
docker-compose logs -f

# Check specific service
docker-compose logs namenode
```

## 🌐 Access Points

Once running, access these web interfaces:

| Service | URL | Description |
|---------|-----|-------------|
| Kafka UI | http://localhost:8080 | Manage Kafka topics, messages |
| Hadoop NameNode | http://localhost:9870 | HDFS file system browser |
| YARN ResourceManager | http://localhost:8088 | Job monitoring and cluster info |
| Spark Master | http://localhost:8077 | Spark cluster management |
| Spark Worker | http://localhost:8081 | Worker node details |
| History Server | http://localhost:8188 | MapReduce job history |
| Jupyter Notebook | http://localhost:8888 | Interactive notebooks |

## 🔧 Kafka Quick Start

### Using CLI Commands

```bash
# Access Kafka container
docker exec -it kafka bash

# Create a topic
kafka-topics --bootstrap-server localhost:9092 --create --topic test-topic --partitions 3 --replication-factor 1

# List topics
kafka-topics --bootstrap-server localhost:9092 --list

# Start a producer (type messages and press Enter)
kafka-console-producer --bootstrap-server localhost:9092 --topic test-topic

# In another terminal, start a consumer
docker exec -it kafka kafka-console-consumer --bootstrap-server localhost:9092 --topic test-topic --from-beginning
```

### Using Web UI

1. Open http://localhost:8080
2. Navigate to "Topics" → "Create Topic"
3. Create a topic named "user-events"
4. Go to "Topics" → "user-events" → "Messages"
5. Produce and consume messages through the web interface

## 🐘 Hadoop Quick Start

### HDFS Operations

```bash
# Access namenode container
docker exec -it namenode bash

# Create directories in HDFS
hdfs dfs -mkdir /user
hdfs dfs -mkdir /user/data

# Upload sample data
hdfs dfs -put /sample-data/users.csv /user/data/

# List files
hdfs dfs -ls /user/data

# View file contents
hdfs dfs -cat /user/data/users.csv

# Check HDFS status
hdfs dfsadmin -report
```

### Running MapReduce Jobs

```bash
# Word count example
echo "hello world hello hadoop" > /tmp/input.txt
hdfs dfs -mkdir /input
hdfs dfs -put /tmp/input.txt /input/

# Run word count job
hadoop jar $HADOOP_HOME/share/hadoop/mapreduce/hadoop-mapreduce-examples-*.jar wordcount /input /output

# View results
hdfs dfs -cat /output/part-r-00000
```

## ⚡ Spark Quick Start

### Using Spark Shell

```bash
# Access Spark master container
docker exec -it spark-master bash

# Start Spark shell
spark-shell --master spark://spark-master:7077

# In Spark shell, create a simple RDD
val data = sc.parallelize(List(1, 2, 3, 4, 5))
val squared = data.map(x => x * x)
squared.collect()
```

### Using PySpark in Jupyter

1. Open http://localhost:8888
2. Create a new Python notebook
3. Try this code:

```python
from pyspark.sql import SparkSession

# Create Spark session
spark = SparkSession.builder \
    .appName("BigDataLearning") \
    .master("spark://spark-master:7077") \
    .getOrCreate()

# Read CSV data
df = spark.read.csv("/home/jovyan/sample-data/users.csv", header=True, inferSchema=True)
df.show()

# Simple analysis
df.count()
df.groupBy("signup_date").count().show()
```

## 🔄 Integration Examples

### Kafka → HDFS Pipeline

1. **Create Kafka topic for logs:**
```bash
docker exec -it kafka kafka-topics --bootstrap-server localhost:9092 --create --topic user-logs --partitions 3 --replication-factor 1
```

2. **Produce some log data:**
```bash
docker exec -it kafka bash
kafka-console-producer --bootstrap-server localhost:9092 --topic user-logs
# Type these messages:
{"user_id": 1, "action": "login", "timestamp": "2024-01-15T10:00:00"}
{"user_id": 2, "action": "purchase", "timestamp": "2024-01-15T10:05:00"}
{"user_id": 1, "action": "logout", "timestamp": "2024-01-15T10:30:00"}
```

3. **Use Spark to consume and save to HDFS:**
```python
# In Jupyter notebook
from pyspark.sql import SparkSession
from pyspark.sql.functions import from_json, col
from pyspark.sql.types import StructType, StructField, StringType, IntegerType

spark = SparkSession.builder \
    .appName("KafkaToHDFS") \
    .master("spark://spark-master:7077") \
    .config("spark.jars.packages", "org.apache.spark:spark-sql-kafka-0-10_2.12:3.3.0") \
    .getOrCreate()

# Define schema for log data
schema = StructType([
    StructField("user_id", IntegerType()),
    StructField("action", StringType()),
    StructField("timestamp", StringType())
])

# Read from Kafka (for batch processing)
df = spark.read \
    .format("kafka") \
    .option("kafka.bootstrap.servers", "kafka:29092") \
    .option("subscribe", "user-logs") \
    .load()

# Parse JSON data
parsed_df = df.select(
    from_json(col("value").cast("string"), schema).alias("data")
).select("data.*")

# Save to HDFS
parsed_df.write.mode("overwrite").csv("hdfs://namenode:9000/user/data/kafka-logs")
```

## 🛠️ Troubleshooting

### Common Issues

1. **Services not starting:**
```bash
# Check available resources
docker system df
docker system prune  # Clean up if needed

# Restart specific service
docker-compose restart namenode
```

2. **Port conflicts:**
```bash
# Check what's using a port
lsof -i :9092  # Replace with problematic port

# Modify docker-compose.yml to use different ports if needed
```

3. **Memory issues:**
```bash
# Check Docker resource limits in Docker Desktop settings
# Increase memory to at least 8GB
```

4. **Cannot access web UIs:**
```bash
# Ensure all services are healthy
docker-compose ps

# Check specific service logs
docker-compose logs kafka-ui
```

## 📚 Learning Path

### Beginner (Week 1-2)
1. Explore Kafka UI - create topics, produce/consume messages
2. Browse HDFS through NameNode UI
3. Upload and download files using HDFS commands
4. Run simple MapReduce examples

### Intermediate (Week 3-4)
1. Write custom Kafka producers/consumers
2. Create MapReduce jobs for data processing
3. Use Spark for data analysis in Jupyter
4. Build Kafka → Spark → HDFS pipeline

### Advanced (Week 5+)
1. Implement real-time streaming with Spark Structured Streaming
2. Performance tuning and optimization
3. Integrate with external systems
4. Build complete data pipelines

## 🧹 Cleanup

```bash
# Stop all services
docker-compose down

# Remove all data (careful - this deletes everything!)
docker-compose down -v

# Remove images (optional)
docker system prune -a
```

## 📖 Additional Resources

- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
- [Hadoop Documentation](https://hadoop.apache.org/docs/current/)
- [Spark Documentation](https://spark.apache.org/docs/latest/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)

## 🤝 Contributing

This setup is designed for learning. Feel free to:
- Add more sample datasets
- Include additional big data tools
- Improve documentation
- Share your learning projects

Happy learning! 🎓