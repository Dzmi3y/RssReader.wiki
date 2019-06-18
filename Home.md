# **"Reading RSS feeds"**
 Application that reads, stores, displays news from RSS feeds:
http://www.interfax.by/news/feed - Habrahabr.
http://habrahabr.ru/rss/ - Interfax

The application should consist of the following components:
Console application that reads news from RSS sources and saves them to the database
Web-application - page for displaying news from the database

The development uses technologies: C#, MVC, Entity Framework, LINQ to SQL.

The console application performs the following actions:
Reads news from all RSS sources
Saves in the database only the latest news (not in the database). The unique identifier of the news is the title and date of publication.
Displays information for each source on the console:
Read news
Saved news

Web application (website)
Dynamic generation of the page using AJAX

In the field “news Title” displays a hyperlink, clicking on which in a new window should open the news from the source.

Implemented pagination of 10 records per page.