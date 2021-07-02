# Documentation

* [Requirements](#Requirements-Documentation)
* [User Stories](#User-Stories-Documentation)
* [Technologies](#Technologies)
* [Data Flow](#Data-Flow-Documentation)
* [Class](#Class-Documentation)
* [API Design Goals](#API-Design-Goals)
* [Business API](#Business-API-Documentation)
* [Analytic API](#Analytic-API-Documentation)

## Requirements Documentation

## User Stories Documentation
1. In order to indicate the desired function as a user, I can navigate a main menu divided into sub-menus for similar functions.
2. In order to review progress of a function as a user, I can observe on-screen print-outs of progress of the function.
3. In order to interrupt long lived functions as a user, I can occasionally enter a prompt to end the function.
4. In order to the create a new position as the Chief Operations Officer, I can create position by providing its department, name and min and max salaries.
5. In order to the remove a position as the Chief Operations Officer, I can retire position by providing its position id.
6. In order to alter a pay range for a position as the Chief Operations Officer, I can set the minimum and maximum pay ranges for a position given the position id, minimum pay and maximum pay.
7. In order to the create a new department as the Chief Operations Officer, I can create department by providing the department name.
8. In order to the remove a department as the Chief Operations Officer, I can retire department by providing the department id.
9. In order to rename a department as the Chief Operations Officer, I can rename department given the department id and new name.
10. In order to simulate the opening of a new store as the Chief Operations Officer, I can open a new store location by providing state code, city name, address and postal code.
11. In order to simulate the closing of a store as the Chief Operations Officer, I can close a store location by providing a store id.
12. In order to determine the status of company sales as the Chief Operations Officer, I can print the most recent sales report.
13. In order to simulate the purchasing behaviors of customers as a user, I can start payments.
14. In order to simulate purchasing products as a customer, I can select products given a list of products.
15. In order to simulate selecting the best product as a customer, I can review advertisements and product deals for desired products given a product id.
16. In order to hire an employee as human resources, I can hire employee by providing the position id and store id.
17. In order to fire an employee human resources, I can fire employee by providing the employee id.
18. In order to give raises as human resources, I can give a raise given the employee id and new salary.
19. In order to transfer an employee as human resources, I can transfer employee given the employee id, location id and position id.
20. In order to evaluate employee performance as human resources, I can print an employee review given the employee id.
21. In order to simulate restocking a shelf as a stock clerk, I can restock shelf given then inventory id.
22. In order to process customer payments as a cashier, I can create payment given the cashier's id, location id, products selected, total amount paid, payment type and payment date.
23. In order to populate a department's product catalog as the Chief Product Officer, I can research department products given the department name and link to products to cellect.
24. In order to add a product to a product catalog as the Chief Product Officer, I can add product given name, price, manufacturer, brand, shelf name, aisle name and department name.
25. In order to remove a product as the Chief Product Officer, I can remove product given the product id.
26. In order to evaluate a product's profitability as the Chief Product Officer, I can get product report given the product id.
27. In order to simulate restocking an inventory as a supplier, I can restock inventory given the location id, product id, quantity on shelf and quantity in storage.
28. In order to review the amount of a product in an inventory as a stock clerk or supplier, I can print an inventory item amounts given the inventory item id or the product id and location id.
29. In order to evaluate the profitability of the company as the Chief Financial Officer, I can get sales report given the quarter and year.
30. In order add a deal for a product to boost sales as the Chief Marketing Officer, I can add product deal given the product id, price reduction, start date and end date.
31. In order to alter a product deal to either change the end date or price reduction as the Chief Marketing Officer, I can update product deal given the deal id, price reduction, start date and end date.
32. In order to boost awareness of a product as the Chief Marketing Officer, I can add advertisement given the product id, start date and end date.
33. In order to alter an advertisement to either change the start or end dates as the Chief Marketing Officer, I can update advertisement given the advertisement id, start date and end date.
34. In order to evaluate a product's profitability as the Chief Marketing Officer, I can get product report given the product id.
35. In order to review a store's employees as a user, I can print store employees.
36. In order to review departments as a user, I can print departments to a screen.
37. In order to review a department's products as a user, I can print department products given the department id.
38. In order to review products by supplier as a user, I can print products by manufacturer given the manufacturer name to a screen.
39. In order to review information about a product as a user, I can print product information given the product id to a screen.
40. In order to review positions as a user, I can print positions to a screen.
41. In order to review departments as a user, I can print departments to a screen.
42. In order to review store locations as a user, I can print locations to a screen.

## Technologies
* Python 3.8
* Pytest
* FastAPI
* PostgreSQL
* Airflow
* Docker
* Hive
* Spark

## Data Flow Documentation
### Data Flow Diagram 0
![Data Flow Diagram 0](https://raw.githubusercontent.com/JAWolfe04/Simulated-Store-OLTP-OLAP-Data-Systems/main/docs/Data_Flow_Diagram_0.png)

### Data Flow Diagram 1
![Data Flow Diagram 1](https://raw.githubusercontent.com/JAWolfe04/Simulated-Store-OLTP-OLAP-Data-Systems/main/docs/Data_Flow_Diagram_1.png)

## Class Documentation
![System Class Diagram](https://raw.githubusercontent.com/JAWolfe04/Simulated-Store-OLTP-OLAP-Data-Systems/main/docs/Store_System_Class_Diagram.png)

## API Design Goals
* Explorable via a browser address bar
* Requests by https will fail due to the cost of SSL certificate
* Simple, intuitive and consistent
* Flexible enough to meet all needs for applications
* Use GET, POST, PUT and DELETE to enable CRUD operations
* Use plural, snake_case end-point names
* Good, easily accessible documentation with examples of complete request/response cycles
* Major version in the URL, e.g "v1"
* Minor version a custom HTTP request header
* Use result filtering, sorting, searching and aliases for common queries
* Select the result fields returned
* Create and update responses should include the altered resource
* Return json responses only with pretty print and avoid wrapping in envelopes
* Rate limit requests with authentication
* Descriptive error messages with meaningful status codes

## Business API Documentation
### Jobs
This object represents the jobs within the system as it pertains to a type of job with its associated title, department and salary range.
#### List All Jobs
List jobs within the system

**Parameters**
| Name | Type | Description |
| --- | --- | --- |
| `title` | string | Returns all jobs with titles containing the matching search phrase or phrases |
| `department_id` | integer | Returns all jobs from matching department ids |
| `min_salary` | integer | Returns all jobs with at least the specified minimum salary. Using a unary negative character before the salary implies returning all jobs with at most the specified minimum salary. |
| `max_salary` | integer | Returns all jobs with at least the specified maximum salary. Using a unary negative character before the salary implies returning all jobs with at most the specified maximum salary. |
| `include` | string | Limits returned data to only contain specified fields: id, title, department, min_salary or max_salary |
| `exclude` | string | Excludes fields of specified data: id, title, department, min_salary or max_salary |
| `sort` | string | Sorts the results based on either id, title, department id, minimum salary or maximum salary with job id being the default sort criteria. Using a unary negative character before the field implies a descending order otherwise it will be an ascending order |

<details>
<summary>Title Example</summary>

Request
```html
/v1/jobs?title=Janitor
```
Response
```json
[
  {
    "job_id": 4,
    "department_id": 1,
    "title": "Janitor",
    "min_salary": 24000,
    "max_salary": 42000
  }
]
```
</details>

<details>
<summary>Department_id Example</summary>

Request
```html
```
Response
```json
```

</details>

<details>
<summary>Min_salary Example</summary>

Request
```html
```
Response
```json
```

</details>

<details>
<summary>Max_salary Example</summary>

Request
```html
```
Response
```json
```

</details>

<details>
<summary>Include Example</summary>

Request
```html
```
Response
```json
```

</details>

<details>
<summary>Exclude Example</summary>

Request
```html
```
Response
```json
```

</details>

<details>
<summary>Sort Example</summary>

Request
```html
```
Response
```json
```

</details>

#### Retrieve a Job
#### Create a Job
#### Alter a Job
#### Delete a Job


## Analytic API Documentation