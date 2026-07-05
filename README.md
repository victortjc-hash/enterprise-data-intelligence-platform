# enterprise-data-intelligence-platform
enterprise-demand-forecasting-platform

Enterprise Data Intelligence Platform
Overview

This project demonstrates the design and implementation of an end-to-end enterprise analytics platform using AWS cloud services, Machine Learning, and Generative AI.

The platform ingests large-scale public datasets into an Amazon S3 Data Lake, catalogs metadata using AWS Glue, performs SQL analytics with Amazon Athena, engineers machine learning features, predicts business demand using Scikit-learn, and generates executive-level insights using Amazon Bedrock.

Although the project uses the NYC Taxi dataset as an example, the architecture is designed to be reusable for transportation, infrastructure, utilities, retail, and other enterprise analytics workloads.


Public Data Sources
        │
        ▼
Amazon S3 Data Lake
        │
        ▼
AWS Glue Data Catalog
        │
        ▼
Amazon Athena
        │
        ▼
Feature Engineering
        │
        ▼
Random Forest Machine Learning
        │
        ▼
Prediction Service
        │
        ▼
Amazon Bedrock (Nova Lite)
        │
        ▼
Streamlit Dashboard

Features
Enterprise Data Lake built on Amazon S3
Metadata management using AWS Glue
Serverless SQL analytics with Amazon Athena
Weather-enriched taxi demand analytics
Feature engineering for machine learning
Random Forest demand forecasting model
Interactive Streamlit dashboard
AI-generated executive summaries
AI-powered prediction explanations using Amazon Bedrock

Technology Stack
AWS
Amazon S3
AWS Glue
Amazon Athena
Amazon Bedrock
IAM
Data Engineering
Python
Pandas
SQL
Parquet
Feature Engineering
Machine Learning
Scikit-learn
Random Forest Regression
Joblib
AI
Amazon Nova Lite
Prompt Engineering
Visualization
Streamlit

Dataset
NYC Yellow Taxi Trip Records (~2.96 million trips)
Historical NYC Weather data
Machine Learning

A supervised Random Forest Regression model was trained using engineered features including:

Pickup hour
Day of week
Weekend indicator
Temperature
Rainfall
Snowfall
Wind speed

Target:

Hourly taxi demand

Model performance:

R² Score : 0.94

MAE : 369 trips/hour
AI Capabilities

The platform combines predictive machine learning with Generative AI.

Machine Learning predicts future taxi demand, while Amazon Bedrock explains predictions and provides operational recommendations in natural language.

Example:

Predicted demand is expected to increase due to rainfall coinciding with the evening commute. Consider increasing fleet availability between 4 PM and 8 PM.

Skills Demonstrated

Cloud Architecture
Data Engineering
Data Lake Design
SQL Analytics
Feature Engineering
Machine Learning
Predictive Analytics
Generative AI Integration
Streamlit Application Development
End-to-End AI Solution Design


Future Enhancements
Compare multiple ML algorithms (Random Forest, XGBoost, Linear Regression)
Automated model retraining (MLOps)
Power BI integration
Amazon Redshift data warehouse
Real-time data ingestion
Toronto municipal intelligence datasets
Infrastructure intelligence analytics



| Decision       | Rationale                                                                        |
| -------------- | -------------------------------------------------------------------------------- |
| Amazon S3      | Cost-effective, scalable data lake for raw datasets                              |
| AWS Glue       | Centralized metadata catalog enabling schema discovery                           |
| Amazon Athena  | Serverless SQL analytics without infrastructure management                       |
| Random Forest  | Strong baseline model for structured tabular data with minimal preprocessing     |
| Amazon Bedrock | Natural language explanations of predictions without managing LLM infrastructure |
| Streamlit      | Rapid development of an interactive analytics application                        |


<img width="1828" height="790" alt="Screenshot 2026-07-05 at 11 19 45 AM" src="https://github.com/user-attachments/assets/dd8d625c-cac3-4330-ad9a-c2fd81983881" />
<img width="1865" height="621" alt="Screenshot 2026-07-05 at 11 22 44 AM" src="https://github.com/user-attachments/assets/0c8eed2e-d9e2-4212-9bd5-969e5950c4d2" />
<img width="1868" height="732" alt="Screenshot 2026-07-05 at 11 23 19 AM" src="https://github.com/user-attachments/assets/f1cc67f3-c5e3-476e-8d47-20910d86de94" />
<img width="1810" height="321" alt="Screenshot 2026-07-05 at 11 23 26 AM" src="https://github.com/user-attachments/assets/568e585b-6df9-4798-8f96-44486adaa81b" />


