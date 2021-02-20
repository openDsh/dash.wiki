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
* pageX [`X` is the page's index] : object(bool, string)
  * page availability and name
  * only availability is settable
* pages : array of object(bool, string, string)
  * availability, key, and name of all pages
  * not settable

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