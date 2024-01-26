# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

### The Problem
Many people discard their belongings that they no longer require, without realizing its harmful environmental impact. This results in a loss of resources that could have been recycled and reused by someone else. For instance, statistics indicate that nearly 70% of used clothing ends up in landfills, which contributes to environmental concerns. On the other hand, only 1% of clothes are recycled into new garments, highlighting the challenges faced in textile recycling. [[﻿1](https://circ.earth/the-global-glut-of-clothing-is-an-environmental-crisis/)]

This issue of textile waste management has led to an environmental crisis, causing negative impacts on the planet. However, SelliX has come up with a solution to tackle the problem. It provides a platform for users to sell their used and unwanted items, and also buy or rent things they need. This way, users can earn money from items they were going to throw away, while also contributing to recycling and minimizing their impact on the environment. This not only results in financial gain but also has a positive mental effect.

Finnish online marketplaces are mainly for a Finnish audience and are likely to be difficult to use for an internationalizing population. This could be fixed by building a platform that everyone can understand.

### Our Approach
- Implement online marketplace utilizing RESTful API connected to a database and front-end client
- RESTful API must cover necessary CRUD actions for each resource in the marketplace architecture 
- Implementing is done feature by feature taking into account the assessment of the course Programmable Web requirements.
# Goals & Success
- Users can create an account or log in.
- Users can create and edit listings for items in the marketplace through the front end which utilizes the API.
- Users can search for items listed by other users. 
- User satisfaction could be tracked with product/seller reviews and ratings.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

In our application:

- Users can create an account or log in.
- Users can create and edit listings for items in the marketplace through the front end which utilizes the API.
- Users can search for items listed by other users. 
- User satisfaction could be tracked with product/seller reviews and ratings.

### Features
- User Registration
    - Users can create an account providing basic details
- Browse Listing of Products
    - Navigate through the web app's user-friendly interface to explore various categories like furniture, home decor, and electronics.
- Search and filtering
    - Search for specific products with keywords, etc. and filter with location, price range, etc.
- Detailed description of the product
    - Detailed information about the product with multiple images
- Product reviews
    - Buyers can give ratings and reviews about the products
- Discounts and offers (consideration)
    - Discounts, deals and offers on products
- Messaging (consideration)
    - We can build a messaging section or a simple form to send a message and the buyer/seller will get the message as an email
- Geolocation (consideration)
    - Display product location on Google map
### User Flows & Mocks

![user-flow.png](./uploads/6O8udTKhOMJaYwfHdvvE___34m8FpSJhJhqwuV9MP4c3sfQZq42___8ysZfsJr8K705tvHcarJC.png "user-flow.png")
test
![](https://unioulu-my.sharepoint.com/:i:/g/personal/bwagle23_student_oulu_fi/EYUO36dFaAdCuDIoLvNd46cBYl2MFD61Fge3sZUygkv03w?e=ZbQn3i)

### A basic sketch of the screen
![wireframing.png](./uploads/6O8udTKhOMJaYwfHdvvE___34m8FpSJhJhqwuV9MP4c3sfQZq42___ucW3sMWJ7Fx5lzXhpgiez.png "wireframing.png")

### Technical Architecture

Data model diagram which describes more about possible data models.

#### Data model
![data-model.png](./uploads/6O8udTKhOMJaYwfHdvvE___34m8FpSJhJhqwuV9MP4c3sfQZq42___k6WrDo5s5U9VTS2NRanNk.png "data-model.png")

---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

#### System architecture

Our system architecture describes clients and services that will use our API. For example, there are CRUD options available for product in our front-end client which relies on our API.

![system-architecture.png](./uploads/6O8udTKhOMJaYwfHdvvE___34m8FpSJhJhqwuV9MP4c3sfQZq42___Ui1NfoFHYfF0Mpv4LwKto.png "system-architecture.png")


## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---
In exploring existing APIs closely related to the functionality we visioned for Sellix, we came across the eBay API. The eBay API facilitates access to eBay's vast marketplace, enabling developers to integrate features such as user authentication, listing management, and search functionalities into their applications.

### Functionality Provided by the eBay API:

* **User Authentication**: Allows users to authenticate and access their eBay accounts securely.
* **Listing Management**: Permits users to create, edit, and manage listings for products or services they wish to sell on eBay's platform.
* **Search Functionalities**: Offers robust search capabilities, enabling users to search for specific items based on keywords, categories, and other parameters.
* **Product Reviews**: Provides access to product reviews and ratings, allowing buyers to make informed purchasing decisions.
* **Messaging System**: Facilitates communication between buyers and sellers through an integrated messaging system.

### Classification of the eBay API:
The eBay API falls under the category of CRUD REST (Create, Read, Update, Delete Representational State Transfer) APIs. It allows users to perform CRUD operations on various resources within the eBay marketplace, including listings, user accounts, and product reviews.

### Example Client Using the eBay API:
An example client that utilizes the eBay API is the GarageSale application for macOS and iOS. GarageSale allows users to create and manage eBay listings directly from their desktop or mobile devices, leveraging the functionality provided by the eBay API for seamless integration with eBay's marketplace.

### References:
* eBay Developer Program (https://developer.ebay.com)
* eBay API Reference.(https://developer.ebay.com/api-docs)

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Writing documentation, planning, research on topic|Konsta Laurila|6| 
|Writing documentation, planning, research on topic|Bishwas Wagle|6| 
|Writing documentation, planning, research on topic|Kurosh Husseini|6| 
|Writing documentation, planning, research on topic|Aleksi Illikainen|6|