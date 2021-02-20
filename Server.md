Accepts WebSocket connections on port **54545** (thats `0xD511` [DSH] in decimal)

This service is disabled by default. It can be toggled on the Settings Page under the _Main_ tab

# API

* mode : string
  * "Light"
  * "Dark"
* color : string
  * RGB (e.g "#112233")
  * ARGB (e.g "#ff112233")
  * color name (e.g "blue")
* page : int
  * index of active page
* brightness : int
  * plz only set between 76 and 255 🙂
* volume : int
  * plz only set between 0 and 100 🙂
* pageX [`X` is the page's index] : bool
  * page availability
* pages : array of strings
  * all pages\* (e.g. _page0_, _page1_, _page2_, ...))
  * READ ONLY PROPERTY

\* For reference, these are the current pages (indexed): Android Auto, Media, Vehicle, Camera, Launcher, Settings

# Getting

send an array of keys, get an object of each key:value 

## Examples

### JavaScript

```javascript
let dash = new WebSocket("ws://localhost:54545");
dash.onmessage = function (event){ console.log(event.data); };
dash.send(JSON.stringify(["mode", "color"]));
```

```
{
    "color": "#8bcc9f",
    "mode": "Dark"
}
```

# Setting

send an object of each key:value to update

## Examples

### JavaScript

```javascript
let dash = new WebSocket("ws://localhost:54545");
dash.send(JSON.stringify({"mode": "Dark"}));
```