# Important information for Deadline 2

:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** _(see course information at [Lovelace](http://lovelace.oulu.fi))_

---

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:

<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database Design

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<blockquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" because their meanings are obvious.</li>
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</blockquote>
</details>

---

:pencil2: _The table can have the following structure_

## Auth Session

| **Attribute** | **Type**         | **Description**                                    | **Restrictions** |
| ------------- | ---------------- | -------------------------------------------------- | ---------------- |
| id            | string (max 255) | Unique identifier for the auth session.            | PRIMARY KEY      |
| user          | dbref to User    | User associated with the auth session.             | REQUIRED         |
| api_key       | string (max 255) | API key for the auth session.                      | REQUIRED         |
| createdAt     | timestamp        | Timestamp when the auth session was created.       | REQUIRED         |
| updatedOn     | timestamp        | Timestamp when the auth session was last modified. | REQUIRED         |

### Relationships

- **Auth Session.user** `<` **User**

## Explanation of the table

Attributes:

- id: A unique identifier for the authentication session, which is a string with a maximum length of 255 characters. It is the primary key for the Auth Session table.
- user: A reference to the User associated with the authentication session.
- api_key: A string that represents the API key for the authentication session, with a maximum length of 255 characters.
- createdAt: A timestamp indicating when the authentication session was created.
- updatedOn: A timestamp indicating when the authentication session was last modified.

## User

| **Attribute**     | **Type**                       | **Description**                                                                   | **Restrictions** |
| ----------------- | ------------------------------ | --------------------------------------------------------------------------------- | ---------------- |
| id                | string (max 255)               | Unique identifier for the user.                                                   | PRIMARY KEY      |
| username          | string (max 255)               | username of the user.                                                             | UNIQUE, REQUIRED |
| phoneNumber       | string (max 255)               | Contact number of the user, must be unique.                                       | UNIQUE           |
| address           | string (max 255)               | Address of the user.                                                              |                  |
| email             | string (max 255)               | Email address of the user, must be unique.                                        | UNIQUE, REQUIRED |
| password          | string (max 255)               | Encrypted password of the user. Must include on upper letter character and number | REQUIRED         |
| reviewStat        | float                          | Review statistics of the user.                                                    |                  |
| createdProducts   | array of references to product | Products posted by the user for sell.                                             |                  |
| purchasedProducts | array of references to product | Products purchased by user                                                        |                  |
| favourites        | array of strings (max 255)     | product ids marked as favorite by the user.                                       |                  |
| createdAt         | timestamp                      | Timestamp when the user was created.                                              | REQUIRED         |
| updatedOn         | timestamp                      | Timestamp when the user was last modified.                                        | REQUIRED         |

### Relationships

- **User.createdProducts** `<` **Product.id**
- **User.purchasedProducts** `<` **Product.id**
- **User.favourites** `<` **Product.id**

## Explanation of the table

**Note: This is saparate table**
Attributes:

- id: A unique identifier (ObjectId in MongoDB) for the user. It is the primary key for the User table.
- username: The Unique username of the user, which is a string with a maximum length of 255 characters.
- phoneNumber: The contact number of the user, which is a string with a maximum length of 255 characters and must be unique.
- address: The address of the user, which is a string with a maximum length of 255 characters.
- email: email address of the user, which is a string with a maximum length of 255 characters and must be unique.
- password: The encrypted password of the user, which is a string with a maximum length of 255 characters.
- reviewStat: The review statistics of the user, which is a floating-point number.
- createdProducts: An array of products that represent products posted by the user for sale. Technically when user posts a product its DbReference is added to the this array.
- purchasedProducts: An array of DbReferences to Products that user has purchased.
- favorites: An array of DbReferences to Products user has added to favourites.

## ProductListing

| **Attribute** | **Type**         | **Description**                               | **Restrictions**        |
| ------------- | ---------------- | --------------------------------------------- | ----------------------- |
| id            | string (max 255) | Unique identifier for the product.            | PRIMARY KEY             |
| name          | string (max 255) | Name of the product.                          | UNIQUE, REQUIRED        |
| images        | array of strings | Images of the product.                        |                         |
| description   | string (max 255) | Description of the product.                   | REQUIRED                |
| location      | location         | Location of the product.                      | REQUIRED                |
| price         | number           | Price of the product.                         | REQUIRED                |
| tags          | array of strings | Tags associated with the product.             | REQUIRED                |
| owner         | username         | username who owns the product (created).      | REQUIRED                |
| buyer         | username         | username who bought the product.              |                         |
| createdAt     | timestamp        | Timestamp when the product was created.       | REQUIRED                |
| updatedOn     | timestamp        | Timestamp when the product was last modified. | REQUIRED                |
| sold          | boolean          | Boolean to hold status is the product sold    | REQUIRED, DEFAULT=FALSE |

### Relationships

- **Products.owner** `<` **username (unique field from User identifies owner)**
- **Products.buyer** `<` **username (unique field from User that identifies buyer)**

## Explanation of the table

- id: A unique identifier for the product, which is a string with a maximum length of 255 characters. It is the primary key for the Product table.
- name: The name of the product, which is a string with a maximum length of 255 characters.
- images: An array of strings that represent images of the product
- description: The description of the product, which is a string with a maximum length of 255 characters.
- location: The location of the product.
- price: The price of the product, which is a number.
- tags: An array of strings that represent tags associated with the product. This is used to filter products accordingly.
- owner: A reference to the User (username) who owns the product.
- buyer: A reference to the User (username) who bought the product.
- createdAt: A timestamp indicating when the product was created.
- updatedOn: A timestamp indicating when the product was last modified.
- sold: A boolean that holds status if the product is sold or not

:pencil2: _Do not forget to include a diagram presenting the relations_

<img src="./uploads/database_schema.png" width="1000" height="auto" alt="Image of diagram presenting the relations"/>

## Database implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

https://github.com/laurilako/PWP/tree/main/Database

---

## Resources allocation

|                      **Task**                      |    **Student**    | **Estimated time** |
| :------------------------------------------------: | :---------------: | :----------------: |
|          Database design, implementation           |  Konsta Laurila   |         10         |
| Writing documentation, planning, research on topic |   Bishwas Wagle   |         0          |
| Writing documentation, planning, research on topic |  Kurosh Husseini  |         10         |
| Writing documentation, planning, research on topic | Aleksi Illikainen |         0          |
