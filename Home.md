Welcome to the xshovel wiki!

There's three main things XShovel can do:

**1)** Scrape articles on Plos, Science Direct, Wiley, and Taylor and Francis. **This is probably why you want to use it.** If you're not sure what to do, go here --> [Go here to learn more about scraping with XShovel.](https://github.com/jeffthemaximum/xshovel/wiki/Article-Scrapers)

**2)** It's a Django app that uses Django Channels to implement a simple WebSocket-based chat server. It also uses Channels as an asynchronous task queue to help run a time intensive web scraper. It then uses Channels to stream the output of the scraper to the end user via WebSockets. [Docs for the Django app are here.](https://github.com/jeffthemaximum/xshovel/wiki/Django-App) 

**3)** It can scrape ALL of Taylor and Francis and get every email address that exists on the site. It populates a Postgres database with info about the author, journals, and articles. [Learn more about this here.](https://github.com/jeffthemaximum/xshovel/wiki/Scrape-all-Taylor-and-Francis.)

![](http://i.imgur.com/5pnFVpl.png)