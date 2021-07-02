# Business API Documentation

* [Advertisements](#Advertisements)
* [Deals](#Deals)
* [Departments](#Departments)
* [Employees](#Employees)
* [Inventories](#Inventories)
* [Jobs](#Jobs)
* [Payments](#Payments)
* [Positions](#Positions)
* [Products](#Products)
* [Shelves](#Shelves)
* [Stores](#Stores)

## Advertisements

## Deals

## Departments

## Employees
* [List All Employees](#List-All-Employees)

### List All Employees

## Inventories

## Jobs

* [List All Jobs](#List-All-Jobs)
* [Retrieve a Job](#Retrieve-a-Job)
* [Create a Job](#Create-a-Job)
* [Alter a Job](#Alter-a-Job)
* [Delete a Job](#Delete-a-Job)

This object represents the jobs within the system as it pertains to a type of job with its associated title, department and salary range.

### List All Jobs
List all jobs within the system
```
GET /v1/jobs
```

**Parameters**
<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>title</code></td>
      <td>string</td>
      <td><p>Returns all jobs with titles containing the matching search phrase or phrases
        <details><summary>Example</summary>
          Request: <code>/v1/jobs?title=Janitor</code><br>
          Response:
<pre><code>[
  {
    "job_id": 4,
    "department_id": 1,
    "title": "Janitor",
    "min_salary": 24000,
    "max_salary": 42000
  }
]</code></pre>
        </details></p>
      </td>
    </tr>
    <tr>
      <td><code>department_id</code></td>
      <td>integer</td>
      <td><p>Returns all jobs from matching department ids
        <details><summary>Example</summary>
          Request: <code>/v1/jobs?</code><br>
          Response:
<pre><code>
</code></pre>
        </details></p>
      </td>
    </tr>
    <tr>
      <td><code>min_salary</code></td>
      <td>integer</td>
      <td><p>Returns all jobs with at least the specified minimum salary. Using a unary negative character before the salary implies returning all jobs with at most the specified minimum salary.
        <details><summary>Example</summary>
          Request: <code>/v1/jobs?</code><br>
          Response:
<pre><code>
</code></pre>
        </details></p>
      </td>
    </tr>
    <tr>
      <td><code>max_salary</code></td>
      <td>integer</td>
      <td><p>Returns all jobs with at least the specified maximum salary. Using a unary negative character before the salary implies returning all jobs with at most the specified maximum salary.
        <details><summary>Example</summary>
          Request: <code>/v1/jobs?</code><br>
          Response:
<pre><code>
</code></pre>
        </details></p>
      </td>
    </tr>
    <tr>
      <td><code>include</code></td>
      <td>string</td>
      <td><p>Limits returned data to only contain specified fields: id, title, department, min_salary or max_salary
        <details><summary>Example</summary>
          Request: <code>/v1/jobs?</code><br>
          Response:
<pre><code>
</code></pre>
        </details></p>
      </td>
    </tr>
    <tr>
      <td><code>exclude</code></td>
      <td>string</td>
      <td><p>Excludes fields of specified data: id, title, department, min_salary or max_salary
        <details><summary>Example</summary>
          Request: <code>/v1/jobs?</code><br>
          Response:
<pre><code>
</code></pre>
        </details></p>
      </td>
    </tr>
    <tr>
      <td><code>sort</code></td>
      <td>string</td>
      <td><p>Sorts the results based on either id, title, department id, minimum salary or maximum salary with job id being the default sort criteria. Using a unary negative character before the field implies a descending order otherwise it will be an ascending order
        <details><summary>Example</summary>
          Request: <code>/v1/jobs?</code><br>
          Response:
<pre><code>
</code></pre>
        </details></p>
      </td>
    </tr>
  </tbody>
</table>

### Retrieve a Job
Returns job data about a specific job given the job id
```
GET /v1/jobs/{id}
```

**Parameters**
<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>include</code></td>
      <td>string</td>
      <td><p>Limits returned data to only contain specified fields: id, title, department, min_salary or max_salary
        <details><summary>Example</summary>
          Request: <code>/v1/jobs?</code><br>
          Response:
<pre><code>
</code></pre>
        </details></p>
      </td>
    </tr>
    <tr>
      <td><code>exclude</code></td>
      <td>string</td>
      <td><p>Excludes fields of specified data: id, title, department, min_salary or max_salary
        <details><summary>Example</summary>
          Request: <code>/v1/jobs?</code><br>
          Response:
<pre><code>
</code></pre>
        </details></p>
      </td>
    </tr>
  </tbody>
</table>

### Create a Job
Creates a job within the system with provided title, department id, minimum salary and maximum salary.
```
POST /v1/jobs
```

**Parameters**
<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
  </tbody>
</table>

### Alter a Job
Updates data for a job in the system with the indicated job id and the provided updates to either title, department id, minimum salary or maximum salary.
```
PUT /v1/jobs/{id}
```

**Parameters**
<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
  </tbody>
</table>

### Delete a Job
Delete a job within the system by providing the job id
```
DELETE /v1/jobs/{id}
```

## Payments

## Positions

## Products

## Shelves

## Stores