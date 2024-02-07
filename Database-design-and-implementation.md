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

## User

| **Attribute**      | **Type** | **Description**                                         |
|--------------------|----------|---------------------------------------------------------|
| id                 | string   | Unique identifier for the user.                         |
| image              | image    | Image of the user.                                      |
| firstName          | string   | First name of the user.                                |
| lastName           | string   | Last name of the user.                                 |
| phoneNumber        | string   | Contact number of the user, must be unique.            |
| address            | string   | Address of the user.                                   |
| email              | string   | Email address of the user, must be unique.             |
| password           | string   | Encrypted password of the user.                         |
| reviewStat         | float    | Review statistics of the user.                          |
| products           | array | Product IDs posted by the user for sell.          |
| purchasedProducts  | array    | Products IDs purchased by the user.                        |
| favourites         | array    | Products IDs marked as favourite by the user.               |

### Relationships

- **User.products** `<` **Products**
- **User.purchasedProducts** `<` **PurchasedProduct**
- **User.favourites** `<` **Products.id**

## Product

| **Attribute** | **Type**     | **Description**                                         |
|---------------|--------------|---------------------------------------------------------|
| id            | string       | Unique identifier for the product.                     |
| name          | string       | Name of the product.                                    |
| images        | array        | Images of the product.                                  |
| description   | string       | Description of the product.                             |
| location      | location     | Location of the product.                                |
| price         | number       | Price of the product.                                   |
| tags          | array        | Tags associated with the product.                       |
| owner         | User         | User who owns the product.                              |
| buyer         | User         | User who bought/buys the product.                            |
| sold          | boolean      | Whether the product has been sold.                      |
| createdAt     | timestamp    | Timestamp when the product was created.                 |
| modifiedAt    | timestamp    | Timestamp when the product was last modified.           |

### Relationships

- **Products.owner** `<` **User**
- **Products.buyer** `<` **User**

## PurchasedProduct

| **Attribute** | **Type**     | **Description**                                         |
|---------------|--------------|---------------------------------------------------------|
| id            | string       | Unique identifier for the purchased product.           |
| name          | string       | Name of the purchased product.                          |
| images        | array        | Images of the purchased product.                        |
| description   | string       | Description of the purchased product.                   |
| location      | location     | Location of the purchased product.                      |
| price         | number       | Price of the purchased product.                         |
| seller        | User         | User who sold the product.                              |

### Relationships

- **PurchasedProduct.seller** `<` **User**


:pencil2: _Do not forget to include a diagram presenting the relations_

<img src="./uploads/database_model.png" width="1000" height="auto" alt="Image of diagram presenting the relations"/>

## Database implementation
![alt text](image.png)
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

:pencil2: _You do not need to write anything in this section, just complete the implementation._

---

## Resources allocation

|                      **Task**                      |    **Student**    | **Estimated time** |
| :------------------------------------------------: | :---------------: | :----------------: |
| Writing documentation, planning, research on topic |  Konsta Laurila   |         0          |
| Writing documentation, planning, research on topic |   Bishwas Wagle   |         0          |
| Writing documentation, planning, research on topic |  Kurosh Husseini  |         6          |
| Writing documentation, planning, research on topic | Aleksi Illikainen |         0          |
