![YARC Logo](https://raw.githubusercontent.com/paulhitz/yet-another-rest-client/master/img/screenshots/promotional_440x280.png)

Welcome to the YARC wiki!

***

### Overview

YARC is an easy-to-use REST Client for Google Chrome. Use it to develop, test and debug RESTful services. It supports GET, POST, PUT, DELETE, PATCH, HEAD and OPTIONS request methods.


### Install

The tool is available as either a Chrome Extension or a Chrome App. Installation is trivial. It can be installed from the Chrome Web Store...

* [Install the Extension](https://chrome.google.com/webstore/detail/yarc-yet-another-rest-cli/ehafadccdcdedbhcbddihehiodgcddpl)
* [Install the Chrome App](https://chrome.google.com/webstore/detail/yet-another-rest-client-c/oaelcicjdkdkcioniblhpnanpnhegoad)

[![Install](https://raw.githubusercontent.com/paulhitz/yet-another-rest-client/master/img/ChromeWebStore_Badge_v2_496x150.png)](https://chrome.google.com/webstore/detail/yarc-yet-another-rest-cli/ehafadccdcdedbhcbddihehiodgcddpl)


### Send Request

You can send a basic request by simply specifying a URL (e.g. http://www.google.com) in the 'URL' field and pressing the 'Send Request' button. By default it will be a GET request. This is similar to how a browser functions.

For more complex requests, use a RESTful service and experiment with basic CRUD operations (POST / GET / PUT / DELETE).


### Favorites

To add a request to favorites, simply press the star icon next to the 'URL' field or select 'Save Current Request' in the Favorites menu. You'll need to specify a name in order to add a favorite.

The saved favorite will include the request URL and any custom headers. To re-apply the favorite, simply select it from the Favorites menu.

All favorites can be viewed, deleted and re-applied from the Manage Favorites screen.

Favorites are synced with your Google profile meaning they'll appear on all instances of YARC associated with your Google account.


### Import / Export

Favorites can be easily shared via the Import and Export functionality. This is a useful way for colleagues to share custom requests.

It can also be used to back-up favorites.


### Request History

Every request is automatically saved so it can easily be re-used at any time. Nothing is lost.

The date, payload, headers, request method, response time and the response body are saved as part of the request history. Only response bodies less than 100KB are saved.


### Custom Headers

Custom headers can easily be added to requests. A number of common headers are provided and new ones can be added, edited or deleted. 

Saved custom headers are synced with your Google profile.


### Basic Authentication

YARC supports Basic Authentication. Simply enter a username/password and YARC will generate the authorization header.


### Request Response

The request response contains a response body (with syntax highlighting) and the request/response headers. The time taken for the service to respond is also included.
