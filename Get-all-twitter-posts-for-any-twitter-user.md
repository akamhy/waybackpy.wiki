Ever wanted to get all the URLs for all tweets including the deleted ones for a Twitter user? If yes, then you are in luck because of the Wayback Machine you can. Before we go ahead I would like to clarify that the title is a bit clickbaity as we can't get all the URLs but certainly we can get all the tweets that were archived on the Wayback Machine.


> :warning: **NOTE**: I don't like politically-motivated witch-hunting and am a hundred percent against canceling someone for something they tweeted 10 years ago or if they were below 18. This is an educational post and I am not promoting the cancel culture in any way.


Wayback Machine has three useful public APIs: SavePageNow API, Availability API, and the CDX API. For fetching all archived tweets by a user, we will be using the CDX API. 

What is CDX API? <br />
The wayback-cdx-server is a standalone HTTP servlet that serves the index that the wayback machine uses to lookup captures. The [index format is known as 'cdx'](http://archive.org/web/researcher/cdx_file_format.php) and contains various fields representing the capture, usually sorted by URL and date. The CDX server responds to GET requests and returns the CDX data. [[ref]](https://github.com/internetarchive/wayback/tree/master/wayback-cdx-server#intro-and-usage-1)

In the post, we will be using the Twitter user, [https://twitter.com/elonmusk](elonmusk) for example code.
```python
import waybackpy

user_agent = "This is an example user agent"
url = "https://twitter.com/elonmusk"

wayback = waybackpy.Url(url=url, user_agent=user_agent)
known_urls = wayback.known_urls(subdomain=False)

for url in known_urls:
    print(url)
```