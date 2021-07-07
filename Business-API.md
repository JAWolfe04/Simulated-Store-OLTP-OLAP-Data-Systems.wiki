<!-- Using HTML exclusively instead of markup because markup is difficult to edit with HTML elements -->
<h1>Business API Documentation</h1>
<p>This project is still in development. API instructions will be posted here when they become available.</p>
<ul>
	<li><a href="#Introduction">Introduction</a></li>
	<li><a href="#Authentication">Authentication</a></li>
	<li><a href="#Advertisements">Advertisements</a></li>
	<li><a href="#Deals">Deals</a></li>
	<li><a href="#Departments">Departments</a></li>
	<li><a href="#Employees">Employees</a></li>
	<li><a href="#Inventories">Inventories</a></li>
	<li><a href="#Jobs">Jobs</a></li>
	<li><a href="#Login">Login</a></li>
	<li><a href="#Payments">Payments</a></li>
	<li><a href="#Positions">Positions</a></li>
	<li><a href="#Products">Products</a></li>
	<li><a href="#Shelves">Shelves</a></li>
	<li><a href="#Stores">Stores</a></li>
	<li><a href="#Users">Users</a></li>
</ul>

<h2>Introduction</h2>

<h2>Authentication</h2>

<p>The Business API uses OAuth2 with password grant type to maintain user authentication. This will require the creation of a user account with a username and password. You can then login with your account to recieve a limited-time renewable JWT token that is then used with each API endpoint. To begin authentication, a user must first create a user account described in the <a href="#Create-User">Create User</a> section. Then the user can login, described in the <a href="#Login">Login</a> section, to recieve a token. This token is required for authentication with all other endpoints. The token is passed in the Authorization header: </p>

<code>Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJob21lcGFnZSI6Imh0dHBzOi8vemFwaWVyLmNvbS9kZXZlbG9wZXIvIiwidGFnbGluZSI6IlphcGllciBtYWtlcyB5b3UgaGFwcGllciIsIm1lc3NhZ2UiOiJHb29kIGpvYiEgWW91J3JlIGEgbWFzdGVyIGRlY29kZXIhIPCfkY8ifQ.qti9DKAJhwoTzu511CbVJ0g2cuSGbcIILjOiQ7yXp_E</code>

<p>User accounts can be removed by providing the username and password for the account as detailed in the <a href="#Remove-User">Remove User</a> section.</p>

<h2>Advertisements</h2>

<h2>Deals</h2>

<h2>Departments</h2>

<h2>Employees</h2>
<ul>
	<li><a href="#List-All-Employees">List All Employees</a></li>
</ul>

<h3>List All Employees</h3>

<h2>Inventories</h2>

<h2>Jobs</h2>

<ul>
	<li><a href="#List-All-Jobs">List All Jobs</a></li>
	<li><a href="#Retrieve-a-Job">Retrieve a Job</a></li>
	<li><a href="#Create-a-Job">Create a Job</a></li>
	<li><a href="#Alter-a-Job">Alter a Job</a></li>
	<li><a href="#Delete-a-Job">Delete a Job</a></li>
</ul>

<p>This object represents the jobs within the system as it pertains to a type of job with its associated title, department and salary range.</p>

<h3>List All Jobs</h3>
<p>List all jobs within the system</p>
<code>GET /v1/jobs</code>

<b>Parameters</b>
<table>
  <thead>
	<tr>
	  <th>Name</th>
	  <th>Type</th>
	  <th>In</th>
	  <th>Description</th>
	</tr>
  </thead>
  <tbody>
	<tr>
	  <td><code>title</code></td>
	  <td>string</td>
	  <td>query</td>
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
	  <td>query</td>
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
	  <td>query</td>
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
	  <td>query</td>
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
	  <td>query</td>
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
	  <td>query</td>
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
	  <td>query</td>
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

<h3>Retrieve a Job</h3>
<p>Returns job data about a specific job given the job id</p>
<code>GET /v1/jobs/{id}</code>

<b>Parameters</b>
<table>
  <thead>
	<tr>
	  <th>Name</th>
	  <th>Type</th>
	  <th>In</th>
	  <th>Description</th>
	</tr>
  </thead>
  <tbody>
	<tr>
	  <td><code>include</code></td>
	  <td>string</td>
	  <td>query</td>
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
	  <td>query</td>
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

<h3>Create a Job</h3>
<p>Creates a job within the system with provided title, department id, minimum salary and maximum salary.</p>
<code>POST /v1/jobs</code>

<b>Parameters</b>
<table>
  <thead>
	<tr>
	  <th>Name</th>
	  <th>Type</th>
	  <th>In</th>
	  <th>Description</th>
	</tr>
  </thead>
  <tbody>
  </tbody>
</table>

<h3>Alter a Job</h3>
<p>Updates data for a job in the system with the indicated job id and the provided updates to either title, department id, minimum salary or maximum salary.</p>
<code>PUT /v1/jobs/{id}</code>

<b>Parameters</b>
<table>
  <thead>
	<tr>
	  <th>Name</th>
	  <th>Type</th>
	  <th>In</th>
	  <th>Description</th>
	</tr>
  </thead>
  <tbody>
  </tbody>
</table>

<h3>Delete a Job</h3>
<p>Delete a job within the system by providing the job id</p>
<code>DELETE /v1/jobs/{id}</code>

<h2>Login</h2>

<h2>Payments</h2>

<h2>Positions</h2>

<h2>Products</h2>

<h2>Shelves</h2>

<h2>Stores</h2>

<h2>Users</h2>

<h3>Create User</h3>
<p>Creates a user account with the provided username and password as long as the username does not already exist.</p>
<code>POST /v1/users</code><br><br>

<b>Parameters</b>
<table>
  <thead>
	<tr>
	  <th>Name</th>
	  <th>Type</th>
	  <th>In</th>
	  <th>Description</th>
	</tr>
  </thead>
  <tbody>
    <tr>
      <td><code>username</code></td>
      <td>string</td>
      <td>body</td>
      <td><b>Required:</b> Desired username of the account to be created.</td>
    </tr>
    <tr>
      <td><code>password</code></td>
      <td>string</td>
      <td>body</td>
      <td><b>Required:</b> Password for the account to be created.</td>
    </tr>
  </tbody>
</table>

<details><summary>Example</summary>
  <b>Shell Request:</b><br>
<pre><code>curl -X POST \
     http://127.0.0.1:8000/v1/users \
     -d '{"username": "testusername", "password": "testpassword"}'
</code></pre>
  <b>Response:</b><br>
  <code>Status: 201 Created</code><br><br>
<pre><code>{
    "username": "testusername",
    "disabled": false
}</code></pre><br>
  <b>Username already exists:</b><br>
  <code>Status: 409 Conflict</code>
</details>

<h3>Remove User</h3>
<p>Removes the user account when provided with the account's username and password.</p>
<code>DELETE /v1/users</code><br><br>

<b>Parameters</b>
<table>
  <thead>
	<tr>
	  <th>Name</th>
	  <th>Type</th>
	  <th>In</th>
	  <th>Description</th>
	</tr>
  </thead>
  <tbody>
    <tr>
      <td><code>username</code></td>
      <td>string</td>
      <td>body</td>
      <td><b>Required:</b> Desired username of the account to be created.</td>
    </tr>
    <tr>
      <td><code>password</code></td>
      <td>string</td>
      <td>body</td>
      <td><b>Required:</b> Password for the account to be created.</td>
    </tr>
  </tbody>
</table>

<details><summary>Example</summary>
  <b>Shell Request:</b><br>
<pre><code>curl -X DELETE \
     http://127.0.0.1:8000/v1/users \
     -d '{"username": "testusername", "password": "testpassword"}'
</code></pre>
  <b>Response:</b><br>
  <code>Status: 204 No Content</code><br><br>

  <b>Invalid username or password:</b><br>
  <code>Status: 404 Not Found</code>
</details>