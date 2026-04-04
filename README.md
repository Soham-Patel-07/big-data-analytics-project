# Big Data Analytics - Web Log Analysis Project


### 🎓 Group Project | MSc Computer Science | University of East London


## Project Overview

This project demonstrates comprehensive web log analysis using Apache Spark (PySpark) as part of the Big Data Analytics module in the MSc Computer Science program at University of East London.

The project analyzes real-world web server logs to extract valuable insights about traffic patterns, security threats, and server performance using big data processing techniques.

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Apache Spark (PySpark) | Distributed data processing |
| Python 3 | Programming language |
| SQL | Data querying |
| Matplotlib & Seaborn | Data visualization |
| Regular Expressions | Log parsing |

## Project Structure

- **Group_ID_26.html** - Complete Jupyter notebook with all analysis code
- **PROJECT_DOCUMENTATION.md** - Technical documentation
- **README.md** - Project overview
- **LICENSE** - MIT License
- **COMBINED_WORK_SUMMARY.md** - Group work summary

## Key Features

### 1. Data Loading & Parsing
- Custom schema definition for log entries
- Regex-based log parsing
- RDD transformations for data processing

### 2. Traffic Analysis (Task 1)
- IP address analysis
- HTTP method distribution
- Request path categorization

### 3. Time-Based Analysis (Task 2)
- Hourly traffic patterns
- IP-based visit tracking
- Temporal trend analysis

### 4. Security Analysis (Task 3)
- Error classification (Client vs Server errors)
- Threat detection
- Security pattern identification

## Dataset

The project uses web server logs in Apache Combined Log Format containing:
- IP Addresses
- Timestamps
- HTTP Methods (GET, POST, PUT, DELETE)
- Request URLs
- Status Codes
- Data transferred (bytes)


## Running the Project

### Option 1: Google Colab (Recommended)
1. Upload `Group_ID_26.html` to Google Drive
2. Open Google Colab
3. Import the notebook file
4. Mount Google Drive
5. Run cells sequentially

### Option 2: Local Environment
1. Install Python 3.x
2. Install Apache Spark
3. Install required libraries:
```bash
pip install pyspark matplotlib seaborn
```
4. Adjust file paths in the code
5. Run the notebook



## Coursework Information

| Information | Details |
|-------------|---------|
| **Module** | Big Data Analytics |
| **Level** | MSc Computer Science |
| **University** | University of East London |
| **Academic Year** | December 2024 |
| **Project Type** | Group Assignment |



## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.


## Acknowledgement

- Thanks to our module tutor for guidance and support
- University of East London for resources and facilities

---

**Note:** This project was developed as a group project for the **Big Data Analytics** module during my **M.Sc. in Computer Science** at the **University of East London,** completed in **December 2024.**

