# Combined Work Summary - Group 26

## Project: Web Log Analysis using Apache Spark

This document provides a summary of all work completed in the Big Data Analytics project without individual attribution, as requested.

---

## Project Overview

The project involves analyzing web server logs using Apache Spark (PySpark) to extract meaningful insights about:
- Traffic patterns and visitor behavior
- Security threats and error patterns
- Server performance metrics
- User activity tracking

---

## Work Completed by Tasks

### Task 1: Data Loading and Parsing

**Components Completed:**
1. Google Drive mounting for data access
2. Import of required libraries (PySpark, regex, etc.)
3. SparkSession creation
4. Custom schema definition for log data
5. Log file reading and parsing
6. Regex pattern implementation for log parsing
7. RDD to DataFrame conversion
8. Temporary SQL view creation

**Technical Implementation:**
- Used `StructType` and `StructField` for schema definition
- Implemented `parse_log_entry()` function with regex patterns
- Created DataFrame from parsed RDD
- Registered temporary view for SQL queries

---

### Task 2: Traffic Analysis

**Components Completed:**
1. IP address frequency analysis
2. Hourly traffic pattern analysis
3. Request grouping by IP and time
4. Visit count aggregation
5. Time-based metrics calculation

**Technical Implementation:**
- Used `map()`, `reduceByKey()`, and `sortByKey()` transformations
- Grouped data by (IP, Hour) tuples
- Calculated request counts per time period
- Identified high-traffic sources

---

### Task 3: Advanced Analytics and Visualization

**Components Completed:**
1. SQL query implementation for complex analysis
2. Error classification (Client Errors vs Server Errors)
3. Threat detection queries
4. Data visualization with Matplotlib and Seaborn
5. Statistical analysis

**Technical Implementation:**
- Used Spark SQL with CTEs (Common Table Expressions)
- CASE statements for error categorization
- Window functions for advanced analytics
- Created bar charts, line graphs, and heatmaps

---

## Key Technical Features

| Feature | Implementation |
|---------|---------------|
| Log Parsing | Regex-based flexible parser |
| Data Processing | PySpark RDD & DataFrame APIs |
| Query Language | Spark SQL |
| Visualization | Matplotlib & Seaborn |
| Schema Definition | Custom StructType |

---

## Dataset Details

- **Input File**: web.log (located in Google Drive)
- **Format**: Apache Combined Log Format
- **Fields Parsed**:
  - IP Address
  - Client ID
  - User ID
  - Timestamp
  - HTTP Method
  - Request URL
  - HTTP Version
  - Status Code
  - Bytes Transferred

---

## Analysis Results

The project produces:
1. Parsed log data in structured DataFrame format
2. Top IP addresses by request volume
3. Error categorization by type (4xx vs 5xx)
4. Hourly traffic distribution
5. Security threat identification
6. Visual representations of traffic patterns

---

## Conclusion

This project demonstrates comprehensive big data analytics capabilities using Apache Spark, including data ingestion, processing, SQL querying, and visualization - all essential skills for modern data analytics workflows.

---

**Group**: 26  
**Course**: MSc Computer Science - Big Data Analytics  
**University**: University of East London  
**Module**: Big Data Analytics