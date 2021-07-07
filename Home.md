# **Simulate Store Data Systems Project**

This project is still in development. Various part of this wiki will be posted when they become available.

Simulated superstore chain data system with simulated data, data warehousing and reporting.

# **Table Of Contents**
1. [Installation](/JAWolfe04/Simulated-Store-OLTP-OLAP-Data-Systems/wiki/Installation)
2. [Usage](/JAWolfe04/Simulated-Store-OLTP-OLAP-Data-Systems/wiki/Usage)
3. [Documentation](/JAWolfe04/Simulated-Store-OLTP-OLAP-Data-Systems/wiki/Documentation)
4. [Reports](/JAWolfe04/Simulated-Store-OLTP-OLAP-Data-Systems/wiki/Reports)

# Project Overview
This project creates a simulated superstore chain data system with simulated data of a full inventory of products, hired employees and continuous business transactions. The system consists of a working business database and reports from various business interactions that are integrated together into a data warehouse. The project involves collecting product data from the web, using the collected data to continuously generate store and payment data within a working business database then collecting this data daily into a data warehouse that is subsequently used to create reports. The project is run on a private server; thus, the goal is to keep the data lightweight while also attempting to closely simulate the business of a real-life superstore chain. The initial project is divided into 4 primary components: data collection, data generation, data warehousing and reporting.

**Data Collection**

Product data is collected from Walmart.com and stored in a product database. Products are selected in a manner to provide a variety of products but also be few enough not to overwhelm the server. The program to collect the data must be able to traverse any necessary pages to retrieve data while also keeping user interaction to a minimum.

**Data Generation**

Programs generate data to simulate hiring employees, active store inventories and continuous purchases of products by customers. Data can be randomly or pseudo-randomly generated; creating trends in generation of data is preferred over completely random patterns. Data is stored in heterogenous formats to simulate the heterogeneity of business functionality. APIs are used if possible, to retrieve any necessary data. Data is constantly generated, thus purging policies are implemented.

**Data Warehousing**

Data is collected regularly from the working business database and reports of different file types then stored in a data warehouse. Data is transformed to provide for efficient analytical processing. The data warehousing adapts a schema that is optimal for analytical processing. The retrieval of data is managed by a workflow management system to provide appropriate feedback to the status of the system.

**Reporting**

Reports can be produced from the data warehouse and accessible at any point from the data collected from the prior day. Report data will be made available with an API and viewable through tableau. The reports will be flexible enough to easily add new reports as seen fit and will be used to decide critical functions of the business operations.