# Beginner Big Data Docker Stack

This folder contains a beginner-friendly Docker Compose setup for running a local big data environment with Hadoop, Kafka, Spark, and Jupyter Notebook.

## Contents

- `kafka_hadoop_compose.yml`: Docker Compose file to launch all services.
- `hadoop_env_config.sh`: Environment configuration for Hadoop and YARN.
- `sample-data/`: Directory for sample datasets to use with the stack.
  - `sample1.csv`: Example CSV data.
  - `sample2.json`: Example JSON data.

## Services Included

- **Zookeeper**: Required for Kafka.
- **Kafka**: Distributed event streaming platform.
- **Kafka UI**: Web interface for managing Kafka.
- **Hadoop HDFS**: Distributed file system (NameNode, DataNode).
- **YARN**: Resource management for Hadoop (ResourceManager, NodeManager, HistoryServer).
- **Spark**: Big data processing (Master, Worker).
- **Jupyter Notebook**: Interactive data analysis with PySpark.

## Usage

1. Place your sample data in the `sample-data/` directory (see provided examples).
2. Configure Hadoop/YARN settings in `hadoop_env_config.sh` if needed.
3. Start the stack:
   ```powershell
   docker-compose -f beginner/kafka_hadoop_compose.yml up -d
   ```
4. Access web UIs:
   - Kafka UI: [http://localhost:8080](http://localhost:8080)
   - Hadoop NameNode: [http://localhost:9870](http://localhost:9870)
   - YARN ResourceManager: [http://localhost:8088](http://localhost:8088)
   - Jupyter Notebook: [http://localhost:8888](http://localhost:8888)

## Notes

- All services are connected via a shared Docker network.
- Environment variables for Hadoop are loaded from `hadoop_env_config.sh` via `hadoop.env`.
- Volumes are used for persistent data storage.
- Sample data files are provided for testing and experimentation.
