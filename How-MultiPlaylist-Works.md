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


**3.** The URL object is then parsed and stored within a JSON String.

<br>

DailyMotion's Data
```
data: JSON.stringify({
        host: url.host,
        type: param[0],
        id: param[1]
      })
```

YouTube's Data
```
data: JSON.stringify({
        host: url.host,
        type: url.pathname,
        id: url.searchParams.get('v' || 'list')
      })
```

More Detailed Documentation on the sent [YouTube and DailyMotion Data](www.google.com)


<br>


**4.** If the input is not a valid link, currently, it displays a message to the console, but informing the User is to be implemented soon.
```
else {
    console.log("Not valid link");
  }
```

If the input is a valid link, it is sent to the Back-end to be dealt with.
## Back-end
Back-end developed using Java Spring Boot with a PostgreSQL database. Data is structured and managed in a RESTful manner.

### Dealing With The Parsed Url's Data