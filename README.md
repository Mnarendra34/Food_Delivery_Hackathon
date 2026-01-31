Description:
This repository presents a comprehensive analysis of a food delivery dataset, integrating multiple data sources, including transactional data (CSV), user master data (JSON), and restaurant details (SQL). The project is designed to showcase an end-to-end data analytics workflow, demonstrating the practical application of Python and Pandas for real-world datasets, particularly in hackathon and interview scenarios.

Data Integration:
The project focuses on combining heterogeneous datasets using Pandas’ merge() function with carefully chosen join keys. By aligning transactional orders with user and restaurant master data, the analysis highlights how to handle mismatched or missing records, ensuring robust, accurate datasets for subsequent calculations.

Numerical Analysis:
Key metrics are computed to provide actionable insights, including total orders, revenue, average order values, and rating-based metrics. The notebook also demonstrates city-wise revenue distribution, membership-based order trends (Gold vs. Regular), cuisine popularity, and seasonal ordering patterns, giving a holistic understanding of customer and restaurant performance.

Conceptual Understanding:
Beyond calculations, the repository emphasizes conceptual clarity. It guides users through identifying important columns, understanding different types of joins (inner, left, and outer), and addressing missing values in real-world datasets. The workflow ensures that each step, from data cleaning to final metric calculation, is logical, reproducible, and easy to understand.

User & Restaurant Insights:
The analysis evaluates city-wise performance, highlights the impact of membership tiers on orders and revenue, identifies top-performing cuisines, and examines seasonal trends in customer behavior. These insights can support strategic decision-making for food delivery platforms or restaurant operations.

Hackathon-Ready Workflow:
All calculations are implemented in a clean, well-documented Jupyter Notebook, with clear code and markdown explanations. Numerical answers to all hackathon questions are provided, alongside pivot table and Excel-based verification techniques to ensure accuracy. This structure makes the repository suitable for hackathon submissions, academic assignments, and data analytics interview case studies.

Files Included:

Food_Delivery_Analysis.ipynb – Complete Jupyter Notebook with analysis and explanations

orders.csv – Transactional order data

users.json – User master data

restaurants.sql – Restaurant master data

Purpose:
This repository serves as a complete, end-to-end example of analyzing a multi-source dataset, demonstrating data integration, numerical computation, and actionable insights, providing a valuable reference for learners, hackathon participants, and aspiring data analysts
