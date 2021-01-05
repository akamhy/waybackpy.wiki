You are currently reading **waybackpy docs to use it as a python library**. If you want to use waybackpy as CLI tool visit our [CLI docs](https://github.com/akamhy/waybackpy/wiki/CLI-docs).

-----------------------------------------------------

## Table of contents

* [Archiving/Saving a webpage](#archiving-or-saving-a-webpage)
* [Get archive of webpage]()
  * [Get any random archive of a webpage](#retrieving-the-archive-for-an-url-using-archive_url)
  * [Get the oldest archive of a webpage](#retrieving-the-oldest-archive-for-an-url-using-oldest)
  * [Get the newest/latest archive of a webpage](#retrieving-the-newest-archive-for-an-url-using-newest)
  * [Get the JSON response of the availability API](#retrieving-the-json-response-for-the-availability-api-request)
  * [Retrieving archive close to a specified time (year, month, day, hour, and minute)](#retrieving-archive-close-to-a-specified-year-month-day-hour-and-minute-using-near)
* [Get the text of archive or the webpage](#get-the-content-of-webpage-using-get)
* [Count total number of archives for a webpage](#count-total-archives-for-an-url-using-total_archives)
* [List of URLs that Wayback Machine knows and has archived for a domain name](#list-of-urls-that-wayback-machine-knows-and-has-archived-for-a-domain-name)
* [Cdx](#cdx)


--------------------------------------------------------
--------------------------------------------------------

- An instance of the Url class (<class 'waybackpy.wrapper.Url'>) is created when you use waybackpy.Url(url, user_agent)

- url and user_agent must be strings.

--------------------------------------------------------
--------------------------------------------------------


#### Archiving or Saving a webpage

```python
import waybackpy

url = "https://en.wikipedia.org/wiki/Multivariable_calculus" # must be string
user_agent = "Mozilla/5.0 (Windows NT 5.1; rv:40.0) Gecko/20100101 Firefox/40.0" # must be string

waybackpy_url_obj = waybackpy.Url(url, user_agent) # <class 'waybackpy.wrapper.Url'>
archive = waybackpy_url_obj.save() # <class 'waybackpy.wrapper.Url'>, convert to string using str()

print(archive)
```

```bash
https://web.archive.org/web/20201016171808/https://en.wikipedia.org/wiki/Multivariable_calculus
```

<sub>Try this out in your browser @ <https://repl.it/@akamhy/WaybackPySaveExample></sub>

- call save() on the instance of waybackpy.Url (<class 'waybackpy.wrapper.Url'>) class to create an archive.
- save() returns a <class 'waybackpy.wrapper.Url'>, use str() on it to get the archive URL as string.
- Sometimes the wayback machine may not return the archive nor save the page. If archive not found in the header, WaybackError is raised.
> ```python
> url = "https://github.com/akamhy/waybackpy/this-page-doesn't-exit"
> user_agent = "..."
> a = waybackpy.Url(url, user_agent)
> b = a.save()
> ````

> ```bash
> WaybackError: No archive URL found in the API response. This version of waybackpy (2.3.2) is likely out of date or WayBack Machine is 
> malfunctioning. Visit https://github.com/akamhy/waybackpy for the latest version of waybackpy.
> Header:
> {'Server': 'nginx/1.15.8', 'Date': 'Sun, 03 Jan 2021 09:41:47 GMT', 'Content-Type': 'text/html; charset=utf-8', 'Transfer-Encoding': 
> 'chunked', 'Connection': 'keep-alive', 'Cache-Control': 'no-cache', 'X-App-Server': 'wwwb-app14', 'X-ts': '523', 'X-RL': '0', 'X-Page-
> Cache': 'MISS', 'X-Archive-Screenname': '0'}
> ```

> An exception (WaybackError) is raised, you can handle it using try except block. `except WaybackError as e:`

> ```python
> import waybackpy
> from waybackpy.exceptions import WaybackError
> url = "https://github.com/akamhy/waybackpy/this-page-doesn't-exit"
> user_agent = "..."
> a = waybackpy.Url(url, user_agent)
> try:
>     b = a.save()
> except WaybackError as e:
>    #handle as you wish
> ```

- You can use .save().timestamp for timestamp of the archive.
> Maybe not really useful here as the archive timestamp will be current utc time. (datetime.datetime.utcnow())
> timestamp is a datetime object <class 'datetime.datetime'>.
> ```python
> print(url_object.save().timestamp) # <class 'datetime.datetime'>
> ```
> ```bash
> 2021-01-03 10:13:48.015417
> ```

-------------------------------------------------------------------------------------------
#### Get archive of webpage

##### Retrieving the archive for an URL using archive_url

```python
import waybackpy

url = "https://www.google.com/"
user_agent = "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.8; rv:40.0) Gecko/20100101 Firefox/40.0"

waybackpy_url_obj = waybackpy.Url(url, user_agent)
archive_url = waybackpy_url_obj.archive_url
print(archive_url)
```

```bash
https://web.archive.org/web/20201016153320/https://www.google.com/
```

<sub>Try this out in your browser @ <https://repl.it/@akamhy/WaybackPyArchiveUrl></sub>

-------------------------------------------------------------------------------------------

##### Retrieving the oldest archive for an URL using oldest()

```python
import waybackpy

url = "https://www.google.com/"
user_agent = "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.8; rv:40.0) Gecko/20100101 Firefox/40.0"

waybackpy_url_obj = waybackpy.Url(url, user_agent)
oldest_archive_url = waybackpy_url_obj.oldest()
print(oldest_archive_url)
```

```bash
http://web.archive.org/web/19981111184551/http://google.com:80/
```

<sub>Try this out in your browser @ <https://repl.it/@akamhy/WaybackPyOldestExample></sub>

-------------------------------------------------------------------------------------------

##### Retrieving the newest archive for an URL using newest()

```python
import waybackpy

url = "https://www.facebook.com/"
user_agent = "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.10; rv:39.0) Gecko/20100101 Firefox/39.0"

waybackpy_url_obj = waybackpy.Url(url, user_agent)
newest_archive_url = waybackpy_url_obj.newest()
print(newest_archive_url)
```

```bash
https://web.archive.org/web/20201016150543/https://www.facebook.com/
```

<sub>Try this out in your browser @ <https://repl.it/@akamhy/WaybackPyNewestExample></sub>

-------------------------------------------------------------------------------------------

##### Retrieving the JSON response for the availability API request

```python
import waybackpy

url = "https://www.facebook.com/"
user_agent = "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.10; rv:39.0) Gecko/20100101 Firefox/39.0"

waybackpy_url_obj = waybackpy.Url(url, user_agent)
json_dict = waybackpy_url_obj.JSON
print(json_dict)
```

```javascript
{'url': 'https://www.facebook.com/', 'archived_snapshots': {'closest': {'available': True, 'url': 'http://web.archive.org/web/20201016150543/https://www.facebook.com/', 'timestamp': '20201016150543', 'status': '200'}}}
```

<sub>Try this out in your browser @ <https://repl.it/@akamhy/WaybackPyJSON></sub>

-------------------------------------------------------------------------------------------

##### Retrieving archive close to a specified year, month, day, hour, and minute using near()

```python
from waybackpy import Url

user_agent = "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.10; rv:38.0) Gecko/20100101 Firefox/38.0"
url = "https://github.com/"

waybackpy_url_obj = Url(url, user_agent)

# Do not pad (don't use zeros in the month, year, day, minute, and hour arguments). e.g. For January, set month = 1 and not month = 01.
```

```python
github_archive_near_2010 = waybackpy_url_obj.near(year=2010)
print(github_archive_near_2010)
```

```bash
https://web.archive.org/web/20101018053604/http://github.com:80/
```

```python
github_archive_near_2011_may = waybackpy_url_obj.near(year=2011, month=5)
print(github_archive_near_2011_may)
```

```bash
https://web.archive.org/web/20110518233639/https://github.com/
```

```python
github_archive_near_2015_january_26 = waybackpy_url_obj.near(year=2015, month=1, day=26)
print(github_archive_near_2015_january_26)
```

```bash
https://web.archive.org/web/20150125102636/https://github.com/
```

```python
github_archive_near_2018_4_july_9_2_am = waybackpy_url_obj.near(year=2018, month=7, day=4, hour=9, minute=2)
print(github_archive_near_2018_4_july_9_2_am)
```

```bash
https://web.archive.org/web/20180704090245/https://github.com/
```

<sub>The package doesn't support the seconds' argument yet. You are encouraged to create a PR ;)</sub>

<sub>Try this out in your browser @ <https://repl.it/@akamhy/WaybackPyNearExample></sub>

-------------------------------------------------------------------------------------------

#### Get the content of webpage using get()

```python
import waybackpy

google_url = "https://www.google.com/"

User_Agent = "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_10_0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/45.0.2454.85 Safari/537.36"

waybackpy_url_object = waybackpy.Url(google_url, User_Agent)


# If no argument is passed in get(), it gets the source of the Url used to create the object.
current_google_url_source = waybackpy_url_object.get()
print(current_google_url_source)


# The following chunk of code will force a new archive of google.com and get the source of the archived page.
# waybackpy_url_object.save() type is string.
google_newest_archive_source = waybackpy_url_object.get(waybackpy_url_object.save())
print(google_newest_archive_source)


# waybackpy_url_object.oldest() type is str, it's oldest archive of google.com
google_oldest_archive_source = waybackpy_url_object.get(waybackpy_url_object.oldest())
print(google_oldest_archive_source)
```

<sub>Try this out in your browser @ <https://repl.it/@akamhy/WaybackPyGetExample#main.py></sub>

-------------------------------------------------------------------------------------------

#### Count total archives for an URL using total_archives()

```python
import waybackpy

URL = "https://en.wikipedia.org/wiki/Python (programming language)"
UA = "Mozilla/5.0 (iPad; CPU OS 8_1_1 like Mac OS X) AppleWebKit/600.1.4 (KHTML, like Gecko) Version/8.0 Mobile/12B435 Safari/600.1.4"

waybackpy_url_object = waybackpy.Url(url=URL, user_agent=UA)

archive_count = waybackpy_url_object.total_archives()

print(archive_count) # total_archives() returns an int
```

```bash
2516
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

waybackpy_url_object = waybackpy.Url(url=URL, user_agent=UA)
known_urls = waybackpy_url_object.known_urls(alive=True, subdomain=False) # alive and subdomain are optional.
print(known_urls) # known_urls() returns list of URLs
```

```bash
['http://akamhy.github.io',
'https://akamhy.github.io/waybackpy/',
'https://akamhy.github.io/waybackpy/assets/css/style.css?v=a418a4e4641a1dbaad8f3bfbf293fad21a75ff11',
'https://akamhy.github.io/waybackpy/assets/css/style.css?v=f881705d00bf47b5bf0c58808efe29eecba2226c']
```

<sub>Try this out in your browser @ <https://repl.it/@akamhy/WaybackPyKnownURLsToWayBackMachineExample#main.py></sub>

#### Cdx
The docs for Cdx is not complete yet but the following code maybe be useful.
```python
from waybackpy import Cdx # waybackpy >= 2.3.3
url = "https://github.com/akamhy/*"
user_agent = "Your-apps-user-agent"

cdx = Cdx(url=url, user_agent=user_agent)
snapshots = cdx.snapshots()

for snapshot in snapshots:
    print(snapshot.archive_url)
```