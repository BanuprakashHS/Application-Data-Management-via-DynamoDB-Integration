## Application-Data-Management-via-DynamoDB-Integration
# Overview
- This application demonstrates how to manage and manipulate data dynamically using Amazon DynamoDB as the primary backend database. It showcases key DynamoDB
  functionalities such as creating tables, batch writing data, querying, filtering, and indexing to build scalable and responsive data-driven applications.

# Features

- DynamoDB table creation with composite primary key design
- Batch loading of large datasets using DynamoDB's batchWrite operation
- Retrieving data efficiently via scan and filtered scan operations
- Adding individual records programmatically with put method
- Implementing Global Secondary Index (GSI) for optimized queries based on additional attributes
- Handling pagination within DynamoDB responses using LastEvaluatedKey

# Technology Stack
- Amazon DynamoDB (NoSQL Database)
- AWS SDK for JavaScript (Node.js)
- Node.js backend scripts
- JavaScript frontend integration with DynamoDB APIs

# Table Design
- Table Name: BirdSightings (or your custom table name)
- Primary Key:
- Partition Key: id (String)
- Sort Key: student_name_str (String)
- Additional Attributes: bird_name_str, count_int, location_str, date_int, class_level_str

# Global Secondary Index (GSI)
- Index Name: class-date-index
- Partition Key: class_level_str (String)
- Sort Key: date_int (Number)
- This index facilitates targeted queries such as filtering data by class level and date ranges for efficient reporting.

# Integration with Application
- DynamoDB Client Setup
- The application uses AWS SDK's DynamoDB DocumentClient to interact with the service:

# javascript
- const AWS = require('aws-sdk');
- const docClient = new AWS.DynamoDB.DocumentClient({ region: 'us-east-1' });
- Batch Data Loading
- Historical data is loaded into DynamoDB via batchWrite calls, which efficiently write multiple records in batches up to 25 items per request.

# Data Retrieval
- The scan operation fetches all items or applies filter expressions to retrieve subsets of data.
- Pagination is supported to handle large result sets by checking for LastEvaluatedKey and iterating accordingly.
- Adding New Records
- Utilizes the DocumentClient's put method to add individual data entries dynamically from the application interface.

# Querying via GSI
- Queries leverage the GSI on class_level_str and date_int to perform efficient filtered searches for reports and analytics.