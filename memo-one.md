# Voice of the Shuttle Stewardship Memo



This document sketches out the conceptual and practical approach I am taking towards the preservation of Voice of the Shuttle. VoS is a rich tapestry of sociotechnical components and their complexity makes stewardship of the project somewhat difficult. There are many practical and theoretical threads running through the project, so I am drawing on the software architecture design pattern of the [model-view-controller](https://en.wikipedia.org/wiki/Model–view–controller) as a means of untangling these various threads.

Model-view-controller, or MVC, is a design pattern used in the architecture of software systems. While its history extends back into the 1970s, it has recently become popular as a way of designing web applications. The pattern is baked into frameworks like [Ruby on Rails](https://en.wikipedia.org/wiki/Ruby_on_Rails) and [Django](https://en.wikipedia.org/wiki/Django_(web_framework). Fundamentally, the MVC architecture divides a system into three parts, the model, which encapsulates the the data of the system; the view, which encapsulates the the output and representation to be presented to a user; and the controller, which encapsulates the user’s interactions to manipulate the model or the view. Check out the diagram embedded below from Wikipedia, which I think it does a good job showing how the different components relate to each other.

![MVC diagram from Wikipedia](https://upload.wikimedia.org/wikipedia/commons/a/a0/MVC-Process.svg)

￼

MVC is a useful conceptual model for understanding the technical architecture of complex, database-driven websites. For example, imagine you have a Wordpress powered blog. The Wordpress platform stores the content and metadata of blogs posts in a database; this is the model. When someone visits a particular blog post, the Wordpress platform fetches content from the database and renders it as HTML and CSS; this is the view. Finally, when you want to create a blog post, you log into the system, write a post, and save it in the database; this is the controller. Many popular web application frameworks like Ruby on Rails or Django are have the MVC paradigm built into their design, which is how many web developers (including me) were first introduced to the idea.

For VoS, I am using MVC as a conceptual framework to distinguish components for different approaches to their stewardship. When looking at VoS through the lens of MVC, the the model of VoS is the collection of links, their metadata, and the taxonomic classification of the links stored in the Microsoft SQL Server database. The view is the rendered HTML and CSS pages generated “on the fly” from information in the database. The controller is the ASP and VBScript application that enabled the “MyVos” and “Suggest a Link” features that allowed others to contribute links. There is a bit of deviation from a rigid adherence to the MVC paradigm in the ways I’m thinking about the ASP code, what was called the “middleware programming” on the [VoS help page](http://vos.ucsb.edu/help.asp#tech). There is code associated with the view, that is, the template code that renders the HTML and CSS for the user *and* there is code that is associated with the controller, that is, the code the updates the database with user submissions and manages the “MyVos” administrative space. For the purposes of this stewardship project, I am lumping all of the ASP code and middleware as the *controller.* Furthermore, I am only considering the HTML and CSS representation of VoS as the *view.* So the diagram below is a more accurate visual representation of my thinking.

![VoS MVC Components](components.png)

￼

I want to argue that each component of Voice of the Shuttle should be preserved differently and that the overall approach to stewarding VoS caters to the unique properties of the project. While some large-scale, generalized preservation practices can and should be used, there is no single approach to stewardship of complex, database-driven websites.



## Preserving the View - The Dynamically Generated HTML & CSS

Preserving the view of a dynamic website means crawling the site and creating a web archive. VoS has [fairly good coverage](https://web.archive.org/web/*/http://vos.ucsb.edu/) on the Internet Archive. The IA reports that it has saved VoS 988 time as of this writing, with the earliest [snapshot occurring on November 28th, 1999.](https://web.archive.org/web/19991128221800/http://vos.ucsb.edu/). While I don’t know exactly how deep the Internet Archive’s crawls go, a very cursory examination seems to indicate the site has been completely captured. What is nice about the IA preserved site is that it it already links to a specific temporal context, that is, the links point to archived copies of links.

I have also crawled VoS and created a crude-static copy of the site. That copy has been uploaded to GitHub which allows us to [browse the files](https://github.com/mcburton/vos-archive) and [view a hosted copy of the site](http://mcburton.net/vos-archive/). I have also created a copy of VoS as a WARC file (the standard file format for web archives), but this is more for preservation than access purposes. What is missing is a place to deposit these file beyond the Internet Archive or GitHub, neither of which are academic archives.

Raw web crawls are also difficult for use beyond simple web browsing. The dynamic code generated over seven thousand pages, although much of that is duplicated content. The raw HTML and CSS preserves one particular experience of VoS, but there might be other, more computationally inflected, uses of VoS from an analytical or representative perspective. There is data in VoS that I would like to draw out of the HTML.



## Preserving the Controller - The Code & Database Schema

For the purposes of this memo I am going to punt on addressing the stewardship of the code. Preserving code is a whole separate challenges in electronic records management and is deserving of a memo of its own; it is the bleeding edge of digital preservation.

The “data” of VoS and the SQL Server database span the boundary between Model and Controller. The framework gets a bit muddled here, but I would place the SQL Serve database schema as part of the Controller, as a *representation* of the data, and thus defer it (along with the ASP code) as the focus of stewardship. What I am more interested in obtaining is the contents of the SQL Server database, what I am calling the Model, which are the links and the taxonomic structure.

## Preserving the Model

Doing this means getting the VoS data into a form that is easier to work with than the dynamically generated HTML pages or the proprietary format of the SQL Server database. There are two ways to do this: One is to get a dump of the database (SQL Server has an export function) and write a script that transforms the contents into a more friendly format. The second approach involves scraping the HTML structure of VoS. Each approach has strengths and weaknesses.

### Dumping the Database

Depending on how the database was structured, this is the least lossy way to preserve the underlying Model of Voice of the Shuttle. Accessing the database directly provides access to all information, not just the information that gets rendered into HTML. I presume there is metadata, such as creation date, associated with the links (at least those that were created after the transition from a static to dynamic site).

Working directly with relational data can be a pain and it is not necessarily a great idea to re-create the code that generates the taxonomic structure of VoS when there already is code that does this to produce the HTML. Ultimately, my interest is in getting the data in a *usable* form so I (and others) can programmatically interact with the data (either in HTML or CSV or JSON or XML or all of the above). Basically, it might be easier to extract the data out of the database by scraping it out of the existing HTML pages.

### Scraping VoS

An alternative approach to accessing the database directly is accessing the mediated HTML representation of the site. One advantage of this approach is that the HTML structure is already designed to represent the data in a meaningful way. By this I mean that the taxonomy is constructed and represented as a hierarchical structure rather than in a relational database. This makes getting at the data and that structure a bit easier.

This approach would scrape the “Contents” and “Resources” pages and parse the HTML structure to extract not only each link, but also the links placement within the taxonomy. The classification system is just as important to extract as the links themselves.

I can use the `width` property of the `<table>` elements in the HTML structure to suss out the hierarchical classification scheme for each link. It will be a bit tricky, but I personally enjoy the challenge of extracting structured data from semi-structured HTML pages.

### Flattening the Data Model - A Link-Centric Representation

From the web scrap I propose to generate simple, flat, tabular structure using standardized data formats (CSV) to make preserving the Model underlying the Voice of the Shuttle as easy as possible. This is not necessarily the only representation of the Model

The tabular data structure is useful for working with the links, like iterating over the list and finding the link in the Internet Archive. However, the hierarchical structure isn't necessarily best expressed as a flat table, but but there are ways of overloading particular fields in the tabular structure to capture the taxonomy as well.

**Columns:**

- **taxonomy** - The headings hierarchy will have to be expressed as a concatenated string. For example, "Level 1 /// Level 2 /// Level 3" will be the format within the taxonomy column.
- **id** - The link ID from VoS
- **link** - the actual URL itself
- **text**  - Link text and extra commentary around the link

examples of two entries in the CSV file:

``` 
General Humanities Resources///Humanities Metapages & Portals,info17556,http://www.britac.ac.uk/portal/,British Academy PORTAL (the British Academy's directory of online resources in the humanities and social sciences; designed as an entry point to available resources for those working in higher education and research)

General Humanities Resources///Humanities Metapages & Portals,info17635,http://www.virtualref.com/,"Virtual Reference Desk (Christopher C. Brown, U. Denver)"

...
```

This table is only one of many possible representations of VoS's data. The reason for focusing on the model is by stabilizing the data into a more generic format it becomes possible to generate new representations of the site that are easier to maintain. For example, re-building VoS as a flat, static site.

## Stabilization of http://vos.usdb.edu

My immediate goal is to get the website located at http://vos.ucsb.edu/ transformed from a database backed web application into a static website that can be easily hosted with little to no maintenance costs. The process is described in the diagram below:

![VoS MVC Stable site](stable-site.png)

￼

### What have I done so far:



* I have done a first-pass scrape of VoS. The data is not complete, I still need to write the code to grab sub-pages linked off the main content pages (for example the many sub-pages off the [Philosophy](http://mcburton.net/vos-archive/browse.asp%3Fid=2724.html) page).
  
* I have put all of my work and materials in various Github repositories. There are two main repositories, [vos-archive](https://github.com/mcburton/vos-archive) and [steward-vos](https://github.com/mcburton/steward-vos). Note, this memo is stored in the [wiki belonging to the steward-vis repository](https://github.com/mcburton/steward-vos/wiki). This is a bit of a wonky structure and will probably change, it is mainly a result of the emergent complexity and thinking about the project.
  
* The next step is generating a static site from the CSV data and see if this static site (and workflow) is a strategy everyone wants to pursue.
  
* The final step is point the the VoS links on the live site into archives as a way to deal with the many dead or dying links on the live site.
  
  ​

It is perhaps an ironic turn that VoS will return to a static HTML site. However,  using a static site generator instead of hand coding the HTML site we gain some of the flexibility of a dynamic site in terms of generating new representations. That is, we can decide to redesign the site and then generate content from the data without an extensive and laborious process of editing many individual pages. My plan is to use a static site generator like [Jekyll](https://jekyllrb.com/) to generate an HTML site that can be easily hosted on the UCSB servers with minimal maintenance.

