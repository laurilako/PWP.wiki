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

|      **Name**      | **Type** |        **Restrictions**        |                          **Description**                           | **Characteristics** |                              **Links**                              |
| :----------------: | :------: | :----------------------------: | :----------------------------------------------------------------: | :-----------------: | :-----------------------------------------------------------------: |
|      User ID       |  String  |         Must be unique         |                     Unique identifier for user                     |     Primary Key     | Referenced by Product For Sell, Product For Rent, Purchased Product |
|       Image        |  Image   |               -                |                         Image of the user                          |          -          |                                  -                                  |
|     First Name     |  String  |               -                |                       First name of the user                       |          -          |                                  -                                  |
|     Last Name      |  String  |               -                |                       Last name of the user                        |          -          |                                  -                                  |
|    Phone Number    |  String  |         Must be unique         |                     Contact number of the user                     |       Unique        |                                  -                                  |
|      Address       |  String  |               -                |                        Address of the user                         |          -          |                                  -                                  |
|       Email        |  String  |         Must be unique         |                     Email address of the user                      |       Unique        |                                  -                                  |
|      Password      |  String  |               -                |                   Encrypted password of the user                   |          -          |                                  -                                  |
|    Review Stat     |  Float   |               -                |                   Review statistics of the user                    |          -          |                                  -                                  |
|      Listings      |  Array   |     Contains Users Created Products     |                    Listings posted by the user for sell or rent                    |          -          |                        Referenced by Listing                        |
| Products For Rent  |  Array   | Contains Product For Rent IDs  |                   Products for rent by the user                    |          -          |                   Referenced by Product For Rent                    |
| Products For Sell  |  Array   | Contains Product For Sell IDs  |                   Products for sale by the user                    |          -          |                   Referenced by Product For Sell                    |
| Purchased Products |  Array   | Contains Purchased Product IDs |                   Products purchased by the user                   |          -          |                   Referenced by Purchased Product                   |
|     Favourites     |  Array   |     Contains products IDs      | Products marked as favourite by the user could be rent or for sell |          -          |                        Referenced by Listing                        |

## Users created products

|     **Name**      | **Type** |     **Restrictions**      |         **Description**          | **Characteristics** |           **Links**            |
| :---------------: | :------: | :-----------------------: | :------------------------------: | :-----------------: | :----------------------------: |
| Products For Sell |  Array   | Contains Product For Sell | Products for sale in the listing |          -          | Referenced by Product For Sell |
| Product For Rent  |  Array   | Contains Product For Rent | Product for rent in the listing  |          -          | Referenced by Product For Rent |

## Product for sell

|  **Name**   | **Type**  | **Restrictions** |               **Description**                | **Characteristics** |     **Links**      |
| :---------: | :-------: | :--------------: | :------------------------------------------: | :-----------------: | :----------------: |
|     Id      |  String   |  Must be unique  |      Unique identifier for the product       |     Primary Key     |         -          |
|    Name     |  String   |        -         |             Name of the product              |          -          |         -          |
|   Images    |   Array   | Contains strings |            Images of the product             |          -          |         -          |
| Description |  String   |        -         |          Description of the product          |          -          |         -          |
|  Location   | Location  |        -         |           Location of the product            |          -          |         -          |
|    Price    |  Number   |        -         |             Price of the product             |          -          |         -          |
|    Tags     |   Array   |  Contains Type   |       Tags associated with the product       |          -          |         -          |
|    Owner    |   User    |        -         |          User who owns the product           |          -          | Referenced by User |
|    Buyer    |   User    |        -         |         User who bought the product          |          -          | Referenced by User |
|    Sold     |  Boolean  |        -         |      Whether the product has been sold       |          -          |         -          |
| Created At  | Timestamp |        -         |    Timestamp when the product was created    |          -          |         -          |
| Modified At | Timestamp |        -         | Timestamp when the product was last modified |          -          |         -          |

## Product for rent

|    **Name**     | **Type**  | **Restrictions** |               **Description**                | **Characteristics** |     **Links**      |
| :-------------: | :-------: | :--------------: | :------------------------------------------: | :-----------------: | :----------------: |
|       Id        |  String   |  Must be unique  |      Unique identifier for the product       |     Primary Key     |         -          |
|      Name       |  String   |        -         |             Name of the product              |          -          |         -          |
|     Images      |   Array   | Contains strings |            Images of the product             |          -          |         -          |
|   Description   |  String   |        -         |          Description of the product          |          -          |         -          |
|    Location     | Location  |        -         |           Location of the product            |          -          |         -          |
|      Price      |  Number   |        -         |             Price of the product             |          -          |         -          |
|      Tags       |   Array   |  Contains Type   |       Tags associated with the product       |          -          |         -          |
|      Owner      |   User    |        -         |          User who owns the product           |          -          | Referenced by User |
|     Renter      |   User    |        -         |          User who rents the product          |          -          | Referenced by User |
|     Rented      |  Boolean  |        -         |     Whether the product has been rented      |          -          |         -          |
|   Created At    | Timestamp |        -         |    Timestamp when the product was created    |          -          |         -          |
|   Modified At   | Timestamp |        -         | Timestamp when the product was last modified |          -          |         -          |
|   Start Date    | Timestamp |        -         |            Start date of the rent            |          -          |         -          |
| Expiration Date | Timestamp |        -         |         Expiration date of the rent          |          -          |         -          |

## Purchased product

|  **Name**   | **Type** | **Restrictions** |               **Description**               | **Characteristics** |     **Links**      |
| :---------: | :------: | :--------------: | :-----------------------------------------: | :-----------------: | :----------------: |
|     Id      |  String  |  Must be unique  | Unique identifier for the purchased product |     Primary Key     |         -          |
|    Name     |  String  |        -         |        Name of the purchased product        |          -          |         -          |
|   Images    |  Array   | Contains strings |       Images of the purchased product       |          -          |         -          |
| Description |  String  |        -         |    Description of the purchased product     |          -          |         -          |
|  Location   | Location |        -         |      Location of the purchased product      |          -          |         -          |
|    Price    |  Number  |        -         |       Price of the purchased product        |          -          |         -          |
|   Seller    |   User   |        -         |          User who sold the product          |          -          | Referenced by User |


:pencil2: _Do not forget to include a diagram presenting the relations_

<img src="./uploads/image.png" width="1000" height="auto" alt="Image of diagram presenting the relations"/>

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

:pencil2: _You do not need to write anything in this section, just complete the implementation._

---

## Resources allocation

|                      **Task**                      |    **Student**    | **Estimated time** |
| :------------------------------------------------: | :---------------: | :----------------: |
| Writing documentation, planning, research on topic |  Konsta Laurila   |         0          |
| Writing documentation, planning, research on topic |   Bishwas Wagle   |         0          |
| Writing documentation, planning, research on topic |  Kurosh Husseini  |         6          |
| Writing documentation, planning, research on topic | Aleksi Illikainen |         0          |
