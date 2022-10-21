This page gives some further details on the inner workings of MultiPlaylist.

## Front-end

This app is built with React & uses PostCSS for styling.

### User-Input

**1.** When a User submits an input, the string is turned into a URL object and is then checked & parsed if valid.

`let url = new URL(props);`

<br>


**2.** The object is then checked if the input is a shortened link. A GET request fetches the expanded link and sets the URL to the new link returned.
```
  if (url.hostname.includes("youtu.be" || "dai.ly")) {
    url = await axios.get(url.href)
  }
```


<br>


**3.** The URL object is parsed and stored in a JSON object if it is a valid link and sent to the back-end to be dealt with.

<br>

_*Parsed DailyMotion URL sent to back-end*_
```
data: JSON.stringify({
        host: url.host,
        type: param[0],
        id: param[1]
      })
```

*Parsed YouTube URL sent to back-end*
```
data: JSON.stringify({
        host: url.host,
        type: url.pathname,
        id: url.searchParams.get('v' || 'list')
      })
```

<br>

**4.** Currently, if the input is not a valid link, it will display a message to the console. This is temporary and will be changed in the future.
```
else {
    console.log("Not valid link");
  }
```

## Back-end
Back-end developed using Java Spring Boot with a PostgreSQL database. Data is structured and managed in a RESTful manner.

### Dealing With The Parsed Url's Data