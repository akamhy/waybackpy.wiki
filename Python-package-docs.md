You are currently reading **waybackpy docs to use it as a python module**. If you want to use waybackpy as CLI tool visit our [CLI docs](https://github.com/akamhy/waybackpy/wiki/CLI-docs).

--------------------------------------------------------
--------------------------------------------------------

## Contents

* [Archiving/Saving a webpage](#archiving-or-saving-a-webpage)
  * [Exception/Error Handling](#exceptionerror-handling)
* [Retrieve archive of webpage](#retrieve-archive-of-webpage)
  * [Get the oldest archive of a webpage](#retrieving-the-oldest-archive-for-an-url-using-oldest)
  * [Get the newest/latest archive of a webpage](#retrieving-the-newest-archive-for-an-url-using-newest)
  * [Retrieving archive close to a specified time (year, month, day, hour, and minute) or unix timestamp](#retrieving-archive-close-to-a-specified-year-month-day-hour-and-minute-or-unix-timestamp-using-near)
* [Get the page source of archives](#get-the-content-of-webpage-using-get)
* [Count total number of archives for a webpage](#count-total-archives-for-an-url-using-total_archives)
* [List of URLs that Wayback Machine knows and has archived for a domain name](#list-of-urls-that-wayback-machine-knows-and-has-archived-for-a-domain-name)
* [CDX Server API](#cdx-server-api)
  * [Basic usage](#basic-usage)
  * [Url Match Scope](#url-match-scope)
  * [Filtering](#filtering)
  * [Collapsing](#collapsing)




#### Archiving or Saving a webpage

```python
>>> import waybackpy
>>> url = "https://en.wikipedia.org/wiki/Multivariable_calculus"
>>> user_agent = "Mozilla/5.0 (Windows NT 5.1; rv:40.0) Gecko/20100101 Firefox/40.0"
>>> 
>>> wayback = waybackpy.Url(url, user_agent) # <class 'waybackpy.wrapper.Url'>
>>> 
>>> archive = wayback.save() # <class 'waybackpy.wrapper.Url'>
>>> 
>>> archive_url = archive.archive_url # <class 'str'>
>>> archive_url
'https://web.archive.org/web/20210111205023/https://en.wikipedia.org/wiki/Multivariable_calculus'
>>> 
>>> timestamp  = archive.timestamp  # <class 'datetime.datetime'>
>>> timestamp
datetime.datetime(2021, 1, 12, 12, 40, 26, 767263)
>>> 
>>> archive.get() # get the source code of this nascent archive
'<!DOCTYPE html>\n<html class="client-nojs" lang="en" dir="ltr">\n<head><script src="//archive.org/includes/analytics.js?v=cf34f82" type="text/javascript"></script>\n<script type="text/javascript">window.addEventListener(\'DOMContentLoaded\',function(){var v=archive_analytics.values;v.service=\'wb\';v.server_name=\'www
... Lots of text
\n  exclusion.robots: 0.113\n  exclusion.robots.policy: 0.104\n  RedisCDXSource: 7.363\n  esindex: 0.011\n  LoadShardBlock: 106.572 (3)\n  PetaboxLoader3.datanode: 92.368 (4)\n  CDXLines.iter: 22.139 (3)\n  load_resource: 95.684\n  PetaboxLoader3.resolve: 38.23\n-->'
>>>
```

<sub>Try this out in your browser @ <https://repl.it/@akamhy/WaybackPySaveExample></sub>

##### Exception/Error Handling 

- Sometimes the Wayback Machine may deny your archiving requests and not save the webpage. waybackpy will raise 'WaybackError' if your request failed.

```python
>>> 
>>> url = "https://github.com/akamhy/waybackpy/this-page-doesn't-exit" # This webpage doesn't exist (404), therefore can't archive.
>>> user_agent = "Mozilla/5.0 (Windows NT 5.1; rv:40.0) Gecko/20100101 Firefox/40.0"
>>> wayback = waybackpy.Url(url, user_agent)
>>> archive = wayback.save()
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "/home/akamhy/.pyenv/versions/3.5.3/lib/python3.5/site-packages/waybackpy/wrapper.py", line 141, in save
    self._archive_url = "https://" + _archive_url_parser(response.headers, self.url)
  File "/home/akamhy/.pyenv/versions/3.5.3/lib/python3.5/site-packages/waybackpy/utils.py", line 223, in _archive_url_parser
    "of waybackpy.\nHeader:\n%s" % (url, __version__, str(header))
waybackpy.exceptions.WaybackError: No archive URL found in the API response. If 'https://github.com/akamhy/waybackpy/this-page-doesn't-exit' can be accessed via your web browser then either this version of waybackpy (2.4.1) is out of date or WayBack Machine is malfunctioning. Visit 'https://github.com/akamhy/waybackpy' for the latest version of waybackpy.
Header:
{'X-NA': '0', 'Content-Type': 'text/html; charset=utf-8', 'Date': 'Tue, 12 Jan 2021 12:53:21 GMT', 'X-NID': '-', 'Transfer-Encoding': 'chunked', 'X-ts': '523', 'Connection': 'keep-alive', 'Server': 'nginx/1.15.8', 'Cache-Control': 'no-cache', 'X-Tr': '6049', 'X-RL': '0', 'X-App-Server': 'wwwb-app52', 'X-Page-Cache': 'MISS'}
>>> 

````

* You can handle it (WaybackError) using a try except block.

```python
>>> 
>>> import waybackpy
>>> from waybackpy.exceptions import WaybackError
>>> url = "https://github.com/akamhy/waybackpy/this-page-doesn't-exit"
>>> user_agent = "Mozilla/5.0 (Windows NT 5.1; rv:40.0) Gecko/20100101 Firefox/40.0"
>>> 
>>> wayback = waybackpy.Url(url, user_agent)
>>> 
>>> try:
...      archive = wayback.save()
... except WaybackError as e:
...     pass # handle as you like!
... 
>>> 
```

-------------------------------------------------------------------------------------------

#### Retrieve archive of webpage

##### Retrieving the oldest archive for an URL using oldest()

```python
>>> 
>>> 
>>> import waybackpy
>>> 
>>> url = "https://www.google.com/"
>>> user_agent = "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.8; rv:40.0) Gecko/20100101 Firefox/40.0"
>>> 
>>> wayback = waybackpy.Url(url, user_agent) # <class 'waybackpy.wrapper.Url'>
>>> 
>>> archive = wayback.oldest() # <class 'waybackpy.wrapper.Url'>
>>> 
>>> archive.archive_url # <class 'str'>
'https://web.archive.org/web/19981111184551/http://google.com:80/'
>>> 
>>> archive.timestamp # <class 'datetime.datetime'>
datetime.datetime(1998, 11, 11, 18, 45, 51)
>>> 
>>> archive.JSON # <class 'dict'>
{'url': 'https://www.google.com/', 'archived_snapshots': {'closest': {'url': 'http://web.archive.org/web/19981111184551/http://google.com:80/', 'status': '200', 'timestamp': '19981111184551', 'available': True}}, 'timestamp': '199401121300'}
>>> 
>>> len(archive) # <class 'int'> Here len is (date of archive - todays date) in days
8097
>>> 
>>> archive.get() # source of the oldest archive of google.com
'<script src="//archive.org/includes/analytics.js?v=cf34f82" type="text/javascript"></script>\n<script type="text/javascript">window.addEventListener(\'DOMContentLoaded\',function(){var v=archive_analytics.values;v.service=\'wb\';v.server_name=\'wwwb-app12.us.archive.org\';v.server_ms=2562;archive_analytics.send_pageview({});});</script><script type="text/javascript" src="/_static/js/playback.bundle.js?v=SOX25l-I" charset="utf-8"></script>\n<script type="text/javascript" src="/_static/js/wombat.js?v=cRqOKCOw" charset="utf-8"></script>\n<script type="text/javascript">\n  __wm.init("https://web.archive.org/web");\n  __wm.wombat("http://google.com:80/","19981111184551","https://web.archive.org/","web","/_static/",\n\t      "910809951");\n</script>\n<link rel="stylesheet" type="text/css" href="/_static/css/banner-styles.css?v=bsmaklHF" />\n<link rel="stylesheet" type="text/css" href="/_static/css/iconochive.css?v=qtvMKcIJ" />\n<!-- End Wayback Rewrite JS Include -->\n<h1>Welcome to Google</h1>\n<a href="https://web.archive.org/web/19981111184551/http://google.stanford.edu/">Google Search Engine Prototype</a><br>\n<a href="https://web.archive.org/web/19981111184551/http://alpha.google.com/">\nMight-work-some-of-the-time-prototype that is much more up to date.</a>\n\n<!--\n     FILE ARCHIVED ON 18:45:51 Nov 11, 1998 AND RETRIEVED FROM THE\n     INTERNET ARCHIVE ON 13:02:34 Jan 12, 2021.\n     JAVASCRIPT APPENDED BY WAYBACK MACHINE, COPYRIGHT INTERNET ARCHIVE.\n\n     ALL OTHER CONTENT MAY ALSO BE PROTECTED BY COPYRIGHT (17 U.S.C.\n     SECTION 108(a)(3)).\n-->\n<!--\nplayback timings (ms):\n  load_resource: 99.357\n  RedisCDXSource: 4.949\n  exclusion.robots.policy: 0.124\n  LoadShardBlock: 2241.633 (6)\n  PetaboxLoader3.datanode: 2162.682 (7)\n  esindex: 0.01\n  CDXLines.iter: 188.262 (3)\n  exclusion.robots: 0.135\n  PetaboxLoader3.resolve: 37.029\n-->'
>>> 
>>> 

```

<sub>Try this out in your browser @ <https://repl.it/@akamhy/WaybackPyOldestExample></sub>


##### Retrieving the newest archive for an URL using newest()

```python
>>> 
>>> import waybackpy
>>> 
>>> url = "https://www.facebook.com/"
>>> user_agent = "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.8; rv:40.0) Gecko/20100101 Firefox/40.0"
>>> 
>>> wayback = waybackpy.Url(url, user_agent) # <class 'waybackpy.wrapper.Url'>
>>> archive = wayback.newest() # <class 'waybackpy.wrapper.Url'>

>>> 
>>> archive.archive_url # <class 'str'>
'https://web.archive.org/web/20210112130109/https://www.facebook.com/'
>>> 
>>> archive.timestamp # <class 'datetime.datetime'>
datetime.datetime(2021, 1, 12, 13, 1, 9)
>>> 
>>> archive.JSON # <class 'dict'>
{'url': 'https://www.facebook.com/', 'archived_snapshots': {'closest': {'url': 'http://web.archive.org/web/20210112130109/https://www.facebook.com/', 'status': '200', 'timestamp': '20210112130109', 'available': True}}, 'timestamp': '202101121306'}
>>> 
>>> 
>>> len(archive) # <class 'int'>
0
>>> 
>>> archive.get()
'<!DOCTYPE html>\n<html lang="en" id="facebook" class="no_js">\n<head><script src="//archive.org/includes/analytics.js?v=cf34f82" type="text/javascript"></script>\n<script type="text/javascript">window.addEventListener(\'DOMContentLoaded\',function(){var v=archive_analytics.values;v.service=\'wb\';v.server_name=\'wwwb-app39.us.archive.org\';v.server_ms=617;archive_analytics.send_pageview({});});</script><script type="text/javascript" src="/_static/js/playback.bundle.js?v=SOX25l-I" charset="utf-8"></script>\n<script type="text/javascript" src="/_static/js/wombat.js?v=cRqOKCOw" charset="utf-8"></script>\n<script type="text/javascript">\n  __wm.init("https://web.archive.org/web");\n  __wm.wombat("https://www.facebook.com/","20210112130109","https://web.archive.org/","web","/_static/",\n\t    
...
\n  RedisCDXSource: 18.667\n  exclusion.robots: 0.247\n  PetaboxLoader3.datanode: 272.07 (6)\n  CDXLines.iter: 24.723 (3)\n  load_resource: 115.351\n  exclusion.robots.policy: 0.226\n  esindex: 0.017\n  LoadShardBlock: 374.921 (6)\n-->'
>>> 
```

<sub>Try this out in your browser @ <https://repl.it/@akamhy/WaybackPyNewestExample></sub>


##### Retrieving archive close to a specified year, month, day, hour, and minute or unix timestamp using near()

```python
>>> 
>>> 
>>> from waybackpy import Url
>>> 
>>> url = "https://github.com/"
>>> user_agent = "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.10; rv:38.0) Gecko/20100101 Firefox/38.0"
>>> 
>>> wayback = Url(url, user_agent)
>>> 
>>> github_archive_near_2010 = wayback.near(year=2010)
>>> 
>>> github_archive_near_2010.archive_url # <class 'str'>
'https://web.archive.org/web/20100114051436/http://github.com:80/'
>>> github_archive_near_2010.timestamp # <class 'datetime.datetime'>
datetime.datetime(2010, 1, 14, 5, 14, 36)
>>> github_archive_near_2010.JSON # <class 'dict'>
{'url': 'https://github.com/', 'archived_snapshots': {'closest': {'url': 'http://web.archive.org/web/20100114051436/http://github.com:80/', 'status': '200', 'timestamp': '20100114051436', 'available': True}}, 'timestamp': '201001121312'}
>>> 
>>> len(github_archive_near_2010) # <class 'int'>
4016
>>> 
>>> github_archive_near_2010.get()
'\n\n<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"\n  "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">\n\n<html 
...
PetaboxLoader3.datanode: 214.642 (7)\n  RedisCDXSource: 11.036\n  CDXLines.iter: 179.035 (3)\n  load_resource: 75.475\n  LoadShardBlock: 1014.357 (6)\n  PetaboxLoader3.resolve: 57.963 (2)\n-->'
>>> 
>>> 
>>> github_archive_near_2018_4th_july_9_2_am = wayback.near(year=2018, month=7, day=4, hour=9, minute=2)
>>> # NOTICE : Do not pad the day, hour and minute etc, they must be integers <class 'int'>
... 
>>> 
>>> archive_url = github_archive_near_2018_4th_july_9_2_am.archive_url # <class 'str'>
>>> timestamp = github_archive_near_2018_4th_july_9_2_am.timestamp # <class 'datetime.datetime'>
>>> json_res = github_archive_near_2018_4th_july_9_2_am.JSON # <class 'dict'>
>>> days_old = len(github_archive_near_2018_4th_july_9_2_am) # <class 'int'>
>>> 
>>> archive_url
'https://web.archive.org/web/20180704090245/https://github.com/'
>>> timestamp
datetime.datetime(2018, 7, 4, 9, 2, 45)
>>> json_res
{'url': 'https://github.com/', 'archived_snapshots': {'closest': {'url': 'http://web.archive.org/web/20180704090245/https://github.com/', 'status': '200', 'timestamp': '20180704090245', 'available': True}}, 'timestamp': '201807040902'}
>>> 
>>> days_old
923
>>>
>>> 
>>> unix_ts = 1200144258 # you can pass str, int or float.
>>> archive = wayback.near(unix_timestamp=unix_ts)
>>> 
>>> archive.archive_url
'https://web.archive.org/web/20080514210148/http://github.com/'
>>> 
>>> archive.timestamp
datetime.datetime(2008, 5, 14, 21, 1, 48)
>>> 
>>> 

```

<sub>Try this out in your browser @ <https://repl.it/@akamhy/WaybackPyNearExample></sub>

-------------------------------------------------------------------------------------------

#### Get the content of webpage using get()

```python
>>> import waybackpy
>>> 
>>> url = "https://stackoverflow.com/"
>>> user_agent = "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_10_0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/45.0.2454.85 Safari/537.36"
>>> 
>>> wayback = waybackpy.Url(url, user_agent)
>>> 
>>> archive = wayback.oldest()
>>> archive.get()
'\n<html>\n<head><script src="//archive.org/includes/analytics.js?v=cf34f82" type="text/javascript"></script>\n<script type="text/javascript">window.addEventListener(\'DOMContentLoaded\',function(){var v=archive_analytics.values;v.service=\'wb\';v.server_name=\'wwwb-app12.us.archive.org\';v.server_ms=1979;archive_analytics.send_pageview({});});</script><script type="text/javascript" src="/_static/js/playback.bundle.js?v=SOX25l-I" charset="utf-8"></script>\n<script type="text/javascript" src="/_static/js/wombat.js?v=cRqOKCOw" charset="utf-8"></script>\n<script type="text/javascript">\n  __wm.init("https://web.archive.org/web");\n  __wm.wombat("http://www.stackoverflow.com:80/","20040203071020","https://web.archive.org/","web","/_static/",\n\t      "1075792220");\n</script>\n<link rel="stylesheet" type="text/css" href="/_static/css/banner-styles.css?v=bsmaklHF" />\n<link rel="stylesheet" type="text/css" href="/_static/css/iconochive.css?v=qtvMKcIJ" />\n<!-- End Wayback Rewrite JS Include -->\n\n<link rel="SHORTCUT ICON" href="/web/20040203071020im_/http://www.stackoverflow.com/favicon.ico">\n<title>-  - stackoverflow.com</title>\n\n<script>\n<!--\n    var scrmsg = "               BuyDomains.com--The World\'s Leading Domain Market.........Best Prices & Free Services"; \n    var scrspacer = " "; \n    var scrpos = 0; \n    function ScrollMessage() \n    { \n        window.status = scrmsg.substring(scrpos, scrmsg.length) + scrspacer + \n            scrmsg.substring(0,scrpos); \n        scrpos++; \n        if (scrpos > scrmsg.length) scrpos = 0; \n        window.setTimeout("ScrollMessage()", 150); \n    } \n\n    ScrollMessage(); \n\n    var msg="BuyDomains.com - The World Leader in Virtual Real Estate - Business Starts Here - ";\n    var speed=200;\n\n    function ScrollTitle() {\n        document.title=msg;\n        msg=msg.substring(1,msg.length)+msg.charAt(0);\n        setTimeout("ScrollTitle()",speed);\n    }\n    ScrollTitle();\n    //-->\n    </script> \n\n<meta name="revisit-after" content="30days">\n<meta name="robots" content="follow,index">\n<meta name="keywords" content="stackoverflow">\n<meta name="description" content="Information and resources for ">\n</head>\n<frameset rows="0,95,0,*" scrolling="no" framespacing="0" frameborder="no" noresize border="0" framespacing="0">\n    <frame name="ads" src="/web/20040203071020fw_/http://www.stackoverflow.com/blue.html" marginwidth="0" marginheight="0" frameborder="no" scrolling="no" noresize>\n    <frame name="nav1" src="/web/20040203071020fw_/http://www.stackoverflow.com/nav1.jsp?domain=stackoverflow.com&amp;pop=true" marginwidth="0" marginheight="0" frameborder="no" scrolling="no" noresize>\n    <frame name="nav2" src="/web/20040203071020fw_/http://www.stackoverflow.com/blue.html" marginwidth="0" marginheight="0" frameborder="no" scrolling="no" noresize>\n\n    <frame name="body" src="/web/20040203071020fw_/http://www.stackoverflow.com/count.jsp?referrer=&amp;host=stackoverflow.com×tamp=1075792220571" marginwidth="0" marginheight="0" frameborder="no" noresize>\n\n</frameset>\n\n<noframes>\n\n<p>Information and resources for  stackoverflow Information and resources for .</p>\n<p>stackoverflow Information and resources for .</p>\n<p>Information and resources for  stackoverflow.</p>\n\n<a href="https://web.archive.org/web/20040203071020/http://www.stackoverflow.com/" title="stackoverflow">\n    stackoverflow\n</a>\n<a href="https://web.archive.org/web/20040203071020/http://www.stackoverflow.com/" title="stackoverflow">\n    <img alt="stackoverflow" src="/web/20040203071020im_/http://www.stackoverflow.com/stackoverflow.gif">\n</a>\n\n<a href="https://web.archive.org/web/20040203071020/http://www.stackoverflow.com/" title="">\n    \n</a>\n<a href="https://web.archive.org/web/20040203071020/http://www.stackoverflow.com/" title="">\n    <img alt="" src="/web/20040203071020im_/http://www.stackoverflow.com/.gif">\n</a>\n\n\n</noframes>\n\n</html> \n<!--\n     FILE ARCHIVED ON 07:10:20 Feb 03, 2004 AND RETRIEVED FROM THE\n     INTERNET ARCHIVE ON 13:33:21 Jan 12, 2021.\n     JAVASCRIPT APPENDED BY WAYBACK MACHINE, COPYRIGHT INTERNET ARCHIVE.\n\n     ALL OTHER CONTENT MAY ALSO BE PROTECTED BY COPYRIGHT (17 U.S.C.\n     SECTION 108(a)(3)).\n-->\n<!--\nplayback timings (ms):\n  load_resource: 287.868\n  RedisCDXSource: 4.243\n  exclusion.robots.policy: 0.191\n  LoadShardBlock: 266.918 (3)\n  captures_list: 1573.73\n  esindex: 0.017\n  CDXLines.iter: 100.487 (3)\n  PetaboxLoader3.datanode: 258.079 (4)\n  exclusion.robots: 0.209\n  PetaboxLoader3.resolve: 62.955\n-->'
>>> 
>>> 
>>> archive = wayback.newest()
>>> archive.archive_url
'https://web.archive.org/web/20210112125911/https://stackoverflow.com/'
>>> 
>>> archive.get()
'\n<html>\n<head><script src="//archive.org/includes/analytics.js?v=cf34f82" type="text/javascript"></script>\n<script type="text/javascript">window.addEventListener(\'DOMContentLoaded\',function(){var v=archive_analytics.values;v.service=\'wb\';v.server_name=\'wwwb-app12.us.archive.org\';v.server_ms=1979;archive_analytics.send_pageview({});});</script><script type="text/javascript" src="/_static/js/playback.bundle.js?v=SOX25l-I" charset="utf-8">
...
PetaboxLoader3.datanode: 92.613 (4)\n  RedisCDXSource: 1.051\n  exclusion.robots: 0.137\n  load_resource: 99.777\n  CDXLines.iter: 94.078 (3)\n  exclusion.robots.policy: 0.127\n  esindex: 0.01\n  LoadShardBlock: 285.892 (3)\n  captures_list: 1410.006\n-->'
>>> 

```

<sub>Try this out in your browser @ <https://repl.it/@akamhy/WaybackPyGetExample#main.py></sub>

-------------------------------------------------------------------------------------------

#### Count total archives for an URL using total_archives()

```python
>>> 
>>> import waybackpy
>>> 
>>> URL = "https://en.wikipedia.org/wiki/Python (programming language)"
>>> UA = "Mozilla/5.0 (iPad; CPU OS 8_1_1 like Mac OS X) AppleWebKit/600.1.4 (KHTML, like Gecko) Version/8.0 Mobile/12B435 Safari/600.1.4"
>>> 
>>> wayback = waybackpy.Url(url=URL, user_agent=UA)
>>> 
>>> total_archives = wayback.total_archives() # <class 'int'>
>>> total_archives
2550
>>> 
```

<sub>Try this out in your browser @ <https://repl.it/@akamhy/WaybackPyTotalArchivesExample></sub>

-------------------------------------------------------------------------------------------

#### List of URLs that Wayback Machine knows and has archived for a domain name

1) If alive=True is set, waybackpy will check all URLs to identify the alive URLs. Don't use with popular websites like google or it would take too long.
2) To include URLs from subdomain set sundomain=True

```python
import waybackpy

URL = "akamhy.github.io"
UA = "Mozilla/5.0 (iPad; CPU OS 8_1_1 like Mac OS X) AppleWebKit/600.1.4 (KHTML, like Gecko) Version/8.0 Mobile/12B435 Safari/600.1.4"

wayback = waybackpy.Url(url=URL, user_agent=UA)

known_urls = wayback.known_urls(alive=True, subdomain=False) # <class 'list'>

print(known_urls)
```

```bash
['http://akamhy.github.io',
'https://akamhy.github.io/waybackpy/',
'https://akamhy.github.io/waybackpy/assets/css/style.css?v=a418a4e4641a1dbaad8f3bfbf293fad21a75ff11',
'https://akamhy.github.io/waybackpy/assets/css/style.css?v=f881705d00bf47b5bf0c58808efe29eecba2226c']
```

<sub>Try this out in your browser @ <https://repl.it/@akamhy/WaybackPyKnownURLsToWayBackMachineExample#main.py></sub>

#### CDX Server API
This CDX server API doc is derived from the <https://github.com/internetarchive/wayback/blob/master/wayback-cdx-server/README.md>.

##### Basic usage

```python
from waybackpy import Cdx
url = "https://github.com/akamhy/*"
user_agent = "Your-apps-user-agent"

cdx = Cdx(url=url, user_agent=user_agent)
snapshots = cdx.snapshots()

def snapshot_printer(i, snapshot):
    """
    This function is not necessary but we are using to print the output nicely.
    """
    urlkey = snapshot.urlkey
    timestamp = snapshot.timestamp
    original = snapshot.original
    mimetype = snapshot.mimetype
    statuscode = snapshot.statuscode
    digest = snapshot.digest
    length = snapshot.length
    archive_url = snapshot.archive_url
    datetime_timestamp = snapshot.datetime_timestamp
    text = (
        "\n\n"
        "%d\n"
        " urlkey : %s\n"
        " timestamp : %s\n"
        " original : %s\n"
        " mimetype : %s\n"
        " statuscode : %s\n"
        " digest : %s\n"
        " length : %s\n"
        " archive_url : %s\n"
        " datetime_timestamp : %s\n"
    ) % (
        i, 
        urlkey, 
        timestamp, 
        original, 
        mimetype, 
        statuscode,
        digest,
        length,
        archive_url,
        datetime_timestamp,
        )
    print(text)

for i, snapshot in  enumerate(snapshots, start =1):
    snapshot_printer(i, snapshot)
```

<sub >Try this out in your browser @ <https://repl.it/@akamhy/CDX-Basic-usage#main.py> </sub>

##### Url Match Scope
The default behavior is to return matches for an exact url. However, the cdx server can also return results matching a certain prefix, a certain host or all subdomains by using the match_type= param.

  - `match_type=exact `  (default if omitted) will return results matching exactly archive.org/about/
  - `match_type=prefix ` will return results for all results under the path archive.org/about/
  - `match_type=host ` will return results from host archive.org
  - `match_type=domain ` will return results from host archive.org and all subhosts *.archive.org

```python
from waybackpy import Cdx
url = "archive.org/about/"
user_agent = "Your-apps-user-agent"

cdx = Cdx(url=url, user_agent=user_agent, match_type="prefix")
snapshots = cdx.snapshots()

for snapshot in snapshots:
    print(snapshot.archive_url)
```
<sub >Try this out in your browser @ <https://repl.it/@akamhy/CDX-UrlMatchScope#main.py> </sub>

##### Filtering

###### Date Range
Date Range: Results may be filtered by timestamp using start_timestamp= and end_timestamp= params. The **ranges are inclusive** and are specified in the same 1 to 14 digit format used for wayback captures: yyyyMMddhhmmss

```python
from waybackpy import Cdx
url = "google.com"
user_agent = "Your-apps-user-agent"

cdx = Cdx(url=url, user_agent=user_agent, start_timestamp=1998, end_timestamp=2000)
snapshots = cdx.snapshots()

for snapshot in snapshots:
    print(snapshot.archive_url)
```

<sub >Try this out in your browser @ <https://repl.it/@akamhy/CDX-Filtering-Date-Range#main.py> </sub>

###### Regex filtering
  - It is possible to filter on a specific field or the entire CDX line (which is space delimited). Filtering by specific field is often simpler. Any number of filter params of the following form may be specified: filters=["[!]field:regex"] may be specified.



    - field is one of the named cdx fields (listed in the JSON query) or an index of the field. It is often useful to filter by mimetype or statuscode


    - Optional: ! before the query inverts the match, that is, will return results that do NOT match the regex.


    - regex is any standard Java regex pattern (http://docs.oracle.com/javase/6/docs/api/java/util/regex/Pattern.html)

  - Ex: Query for 2 capture results with a non-200 status code:

```python
from waybackpy import Cdx
url = "archive.org"
user_agent = "Your-apps-user-agent"

cdx = Cdx(url=url, user_agent=user_agent, filters=["!statuscode:200"])
snapshots = cdx.snapshots()

i = 0
for snapshot in snapshots:
    print(snapshot.statuscode, snapshot.archive_url)
    i += 1
    if i == 2:
        break
```
<sub>Try this out in your browser @ <https://repl.it/@akamhy/filtering1#main.py></sub>

  - Ex: Query for 10 capture results with a non-200 status code and non text/html mime type matching a specific digest:
```python
from waybackpy import Cdx
url = "archive.org"
user_agent = "Your-apps-user-agent"

cdx = Cdx(url=url, user_agent=user_agent, filters=["!statuscode:200", "!mimetype:text/html", "digest:2WAXX5NUWNNCS2BDKCO5OVDQBJVNKIVV"])
snapshots = cdx.snapshots()

i = 0
for snapshot in snapshots:
    print(snapshot.digest, snapshot.statuscode, snapshot.archive_url)
    i += 1
    if i == 10:
        break
```
<sub>Try this out in your browser @ <https://repl.it/@akamhy/filtering2#main.py> </sub>

##### Collapsing
A new form of filtering is the option to 'collapse' results based on a field, or a substring of a field. Collapsing is done on adjacent cdx lines where all captures after the first one that are duplicate are filtered out. This is useful for filtering out captures that are 'too dense' or when looking for unique captures.

To use collapsing, add one or more field or field:N to 'collapses=[]' where field is one of (urlkey, timestamp, original, mimetype, statuscode, digest and length) and N is the first N characters of field to test.

  - Ex: Only show at most 1 capture per hour (compare the first 10 digits of the timestamp field). Given 2 captures 20130226010000 and 20130226010800, since first 10 digits 2013022601 match, the 2nd capture will be filtered out.
```python 
from waybackpy import Cdx
url = "google.com"
user_agent = "Your-apps-user-agent"

cdx = Cdx(url=url, user_agent=user_agent, collapses=["timestamp:10"])
snapshots = cdx.snapshots()

for snapshot in snapshots:
    print(snapshot.archive_url)
```
<sub>Try this out in your browser @ <https://repl.it/@akamhy/Cdx-collapsing-first#main.py> </sub>

  - Ex: Only show unique captures by digest (note that only adjacent digest are collapsed, duplicates elsewhere in the cdx are not affected)
```python
from waybackpy import Cdx
url = "google.com"
user_agent = "Your-apps-user-agent"

cdx = Cdx(url=url, user_agent=user_agent, collapses=["digest"])
snapshots = cdx.snapshots()

for snapshot in snapshots:
    print(snapshot.archive_url)
```
<sub >Try this out in your browser @ <https://repl.it/@akamhy/Cdx-collapsing-second#main.py> </sub>

  - Ex: Only show unique urls in a prefix query (filtering out captures except first capture of a given url). This is similar to the old prefix query in wayback (note: this query may be slow at the moment):
```python
from waybackpy import Cdx
url = "archive.org"
user_agent = "Your-apps-user-agent"

cdx = Cdx(url=url, user_agent=user_agent, collapses=["urlkey"], match_type="prefix")
snapshots = cdx.snapshots()

for snapshot in snapshots:
    print(snapshot.archive_url)
```
<sub >Try this out in your browser @ <https://repl.it/@akamhy/Cdx-collapsing-last#main.py> </sub>