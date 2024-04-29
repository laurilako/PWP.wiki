# Important information for Deadline 3

:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** _(see course information at [Lovelace](http://lovelace.oulu.fi))_

---

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 20 points)</strong>
</summary>

<bloquote>
You can get a maximum of 20 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment.

</bloquote>

</details>

---

:pencil2: _List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning_

|   Resource name    |      Resource url      |             Resource description              |   Supported Methods    |    Implemented    |
| :----------------: | :--------------------: | :-------------------------------------------: | :--------------------: | :---------------: |
|       Users        |        /users/         |        Collection of all users in API         |          GET           |     UsersView     |
|        User        |  /users/\<username\>/  |            Individual user in API             | GET, POST, DELETE, PUT |     UserView      |
|      Products      |       /products/       | Collection of all products created in the API |       GET, POST        |     Products      |
|      Product       | /products/\<product\>/ |            Invidual product in API            | GET, POST, DELETE, PUT |      Product      |
| Purchased products |  /purchased_products/  | All of the products purchased by single user  |          GET           | PurchasedProducts |
|     Favorites      |  /products/favorites/  |       Products favorited by single user       |          GET           |   UserFavorites   |

---

## Basic implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail).
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---

:pencil2: _You do not need to write anything in this section, just complete the implementation._

---

### RESTful API testing

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---

:pencil2: _Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests._

The repository contains functional test code written in Python using the pytest framework. Test cases are well-documented with comments to explain the purpose of each test scenario. Functional testing served as a critical tool for validating the correctness and reliability of the RESTful API implementation. Through rigorous testing and diligent error resolution, we were able to deliver a high-quality API that meets user expectations and industry standards.

- Examples of tests include:
- - Testing user registration with valid and invalid inputs.
- - Testing authentication endpoints with correct and incorrect credentials.
- - Testing CRUD operations on various resource endpoints.
- - Testing edge cases such as boundary values and null inputs.

- External Libraries Used:
- - pytest: version 8.0.0
- - requests: version 2.31.0

- Dependencies:
- - Python 3.9.6
- - pytest 8.0.0
- - requests 2.31.0

- Functional testing revealed several key errors that were addressed:
- - **Input Validation Errors:**
    Identified and fixed issues where the API failed to validate user inputs properly.
- - **Error Handling Flaws:**
    Improved error handling logic to provide clear and informative error messages.
- - **Inconsistent Response Codes:**
    Ensured consistent HTTP status codes across all API endpoints.
- - **Boundary Cases Handling:**
    Implemented handling for edge cases and boundary conditions to enhance reliability.

**Reflection on Main Errors Detected and Solved:**
Functional testing played a pivotal role in enhancing the robustness and reliability of the RESTful API implementation. By systematically testing various endpoints and scenarios, we were able to uncover and address several critical errors, including:

- **Input Validation Errors:**
  For example, we discovered that the API did not validate email addresses properly during user registration, leading to potential security vulnerabilities. This issue was rectified by implementing robust input validation logic.

- **Error Handling Flaws:**
  Through functional testing, we identified instances where the API returned generic error messages without providing actionable information to the client. By refining error handling mechanisms, we ensured that users receive meaningful error responses that aid in troubleshooting.

- **Inconsistent Response Codes:**
  We observed inconsistencies in the response codes returned by the API for similar scenarios. By standardizing response codes across endpoints, we improved the predictability and consistency of the API's behavior, leading to a better user experience.

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in more depth in Deadline 4.
</bloquote>

</details>

---

**1. Addressability:**
Addressability in REST refers to the ability to address and uniquely identify resources using URIs (Uniform Resource Identifiers).
In the API, each resource is represented by a unique URI. For example:

- `/users/` represents the collection of users.
- `/users/{user_id}` represents a specific user identified by user_id.
- `/products/` represents the collection of products.
- `/products/{product_id}` represents a specific product identified by product_id.
  These URIs allow clients to address and interact with individual resources using standard HTTP methods.

**2. Uniform Interface:**
The uniform interface in REST ensures that all components interact with resources in a consistent manner.
HTTP methods such as GET, POST, PUT, DELETE are used consistently to perform operations on resources.
Examples of how each HTTP method works in the API:

- **GET**: Used to retrieve resource representations. For example, retrieving a list of users (GET `/users/`) or a specific user (GET `/users/{user_id}`).
- **POST**: Used to create new resources. For example, creating a new user (POST /users/) or adding a product to favorites (POST `/products/{product_id}/favourite/add`).
- **PUT**: Used to update existing resources. For example, updating user information (PUT `/users/{user_id}`) or modifying a product (PUT `/products/{product_id}`).
- **DELETE**: Used to delete resources. For example, deleting a user (DELETE `/users/{user_id}`) or removing a product from favorites (DELETE `/products/{product_id}/favourite/remove`).

**3. Statelessness:**
Statelessness in REST means that each request from a client to the server must contain all the information necessary to understand and process the request.
The server does not store any client state between requests. Each request is independent and self-contained.
In the API, each request contains all the required information for the server to process it.
For example, when a client sends a request to delete a user (DELETE `/users/{user_id}`), the request contains the user_id in the URI, and the server can process the request based solely on this information without relying on any previous interactions.
By adhering to these principles, the API provides a consistent, predictable, and scalable architecture for clients to interact with resources over HTTP.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

URL converters in Flask are used to capture dynamic values from the URL path and pass them as parameters to view functions. They provide a flexible way to define routes that can handle varying inputs. The main rationale behind using URL converters is to make the URL paths more expressive and to extract specific data from the URL for processing within the application.

In the provided API, several URL parameters are utilized with converters:

**1. User Routes:**

- `/users/<string:username>`: The `username` parameter is captured using the `<string>` converter, allowing for any text string in the URL path.

**2. Product Routes:**

- `/products/<string:pid>`: The `pid` parameter is captured using the `<string>` converter, enabling the handling of product IDs as text strings.
- `/products/<product_id>/favourite/add` and `/products/<product_id>/favourite/remove`: The `product_id` parameter is captured as a string, which is then converted to an object ID within the view functions.

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

The API uses schemas which are created with marshmallow library. These schemas are used for validating data included in requests. Schemas exist for `User` and `Product` models. Each field is validated according to its type definition in the database model. String fields such as `name` and `description` are validated as ordinary strings. Same logic is applied to other types such as float. Some special fields exists though. For example, images are validated as list of strings where the strings represent the path to the image.

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

We are developing an application that is similar to an e-commerce platform. In the backend, we have implemented a caching feature. Although caching may not be necessary since the software frequently changes, we have added it to certain parts of the code that are stable, even if only for a few seconds. This helps to reduce the number of requests made and improves the performance.

For instance, we have added caching to the `products` and `purchased_product` routes for a brief period. Since we are still testing the API and the data changes frequently due to multiple users adding and removing products, it is not advisable to configure the cache for a long time. We have also implemented caching for the `ApiKey` route, which returns a list of all the API keys created when a user registers, and getting all the `user's` routes.

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

When client creates an account to the API, they are given an API key in the response from registration. The API key is JWT token generated from information given at registration.

Client is then responsible for the handling of the API key, for example client is responsiple for ensuring that the API key is included in the request that requires authentication.

When client makes a request which requires authentication, the API key is expected to be include in X-API-KEY header. The header is checked for the API key and validated from the database. If the key is valid, client is allowed to perform the request. Otherwise access is denied. For requests that require client information, the API key is also used to control that clients can only modify their own information.

**1. User Routes:**

- `/users/`: Users can be queried and created without key.
  - Anyone should be able to query list of usernames in API.
- `/users/<username>`: GET, PUT and DELETE methods require valid key.
  - As querying single user reveals more critical information, it should be hidden from unauthenticated clients.

**2. Product Routes:**

- `/products/`: GET does not require API key. POST does require API key.
  - Anyone should be able to query the list of products available in the API, so that the client can see products before registering. Creating them is reserved for only authenticated clients, so that the API is not full of spam.
- `/products/<string:pid>`: PUT, GET and DELETE all require API key.
  - Authentication is required for updating and deleting product, so that clients are unauthorized can not cause harm by modifying existing products.

**3. Favorite Routes:**

- `/products/<product_id>/favourite/add`: All methods require API key.
  - Only clients who exist in the API can have favorite items
- `/products/<product_id>/favourite/remove`: All methods require API key
  - Only clients who exist in the API can have favorite items

---

---

## Resources allocation

| **Task** |   **Student**   | **Estimated time** |
| :------: | :-------------: | :----------------: |
|  Cache, API Documentation, API implementation, Creating routes, Choosing dependencies, installing and configuring them such as Marshmellow, folder structure, refactoring, fixing circular importing, setting up the project, improving code     | Kurosh Husseini |         25          |
|  Implementing API | Konsta Laurila | 30 |
| User routes and unit tests| Aleksi Illikainen | 20 |
|          |                 |                    |
