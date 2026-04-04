# Big Data Analytics - Web Log Analysis Project

## Overview

This project is a comprehensive web log analysis system developed using Apache Spark (PySpark) for the MSc Computer Science Big Data Analytics module at University of East London.

## Project Description

The project analyzes web server logs to extract meaningful insights about:
- **Traffic Patterns**: Understanding visitor behavior and request patterns
- **Security Threats**: Identifying potential security risks and error patterns  
- **Performance Metrics**: Analyzing server performance and data transfer
- **User Activity**: Tracking IP addresses, HTTP methods, and request paths

## Dataset

- **File**: `web.log`
- **Location**: Google Drive (mounted at `/content/drive/My Drive/web.log`)
- **Format**: Standard Apache Combined Log Format

### Log Entry Structure
Each log entry contains:
- IP Address
- Client ID
- User ID
- Timestamp
- HTTP Method (GET, POST, PUT, DELETE)
- Request Path/URL
- HTTP Version
- Status Code
- Bytes Sent

## Technical Stack

- **Framework**: Apache Spark (PySpark)
- **Language**: Python 3
- **Libraries**: 
  - PySpark SQL & DataFrame API
  - Matplotlib (visualization)
  - Seaborn (statistical visualization)
  - Regular Expressions (log parsing)

## Project Structure

### Task 1: Data Loading and Parsing
- Loading web log data from file
- Defining custom schema for log entries
- Parsing log entries using regex patterns
- Creating temporary views for SQL queries

### Task 2: Traffic Analysis
- Grouping requests by IP address and time
- Analyzing hourly visit patterns
- Identifying high-traffic sources
- Time-based traffic metrics

### Task 3: Advanced Analytics
- Complex SQL queries for threat detection
- Error classification (Client vs Server errors)
- Statistical analysis and visualizations
- Security pattern identification

## Key Features

1. **Flexible Log Parsing**: Custom regex-based parser handles various log formats
2. **SQL Integration**: Spark SQL for complex queries on log data
3. **RDD Operations**: Low-level transformations for detailed analysis
4. **Data Visualization**: Charts and graphs for traffic insights
5. **Error Analysis**: Classification of HTTP errors for security monitoring

## How to Run

1. **Google Colab**: Mount Google Drive and run cells sequentially
2. **Local Spark**: Set up PySpark environment and adjust file paths

```python
# Mount Google Drive
from google.colab import drive
drive.mount('/content/drive')

# Import required libraries
from pyspark.sql import SparkSession
```

## Expected Outputs

- Parsed log data in DataFrame format
- Traffic analysis by IP and time
- Error classification results
- Visualization charts
- Top IP addresses by request count
- Security threat identification

## Course Information

- **Module**: Big Data Analytics
- **Course**: MSc Computer Science
- **University**: University of East London
- **Group**: 26

## License

This project is developed for educational purposes as part of the MSc coursework.