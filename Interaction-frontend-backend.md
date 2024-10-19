# Interaction frontend/backend

I will explain how you can send POST and GET request from frontend/backend.

## backend

### CORS

This is from Flask_CORS and it will allow cross origin resource sharing from the specified origin, this is necessary when your flask server and client are not on the same domain(:8080, :5173).

@cross_origin(), this is used to handle CORS in a flask application

### Routes

@app.route(), we use this to bind a function to an URL route, so when a specific URL is visited the function that is associated to it will execute.

### return

You'll return a `Response` and put the data that you want to send to the frontend in it.
That data can just be a string or a json.

*Example:*
```python
return Response("Password is not strong enough!")
```

```python
return Response(json.dumps(settlement_grid), mimetype="application/json")
```

### POST

You can access the json that you send from the frontend like this,

```python
data = request.get_json()
```

## Frontend

### axios

- axios is a library for making HTTP requests, it can send requests and handle responses.

### POST request

- This will send a POST request to the login endpoint.
- It will send a JSON object containing the Username and Password with it. (look at POST of the backend to see how to access it)
- The withCredentials: true says that cookies should be included in cross-origin requests.

*Login example:*
```javascript
axios.post('http://localhost:8080/api/login', {
            Username: username,
            Password: password,
        }, {
            headers: {
                'Content-Type': 'application/json',
            },
            withCredentials: true
        })
```

### GET request

- This will send a GET request to the user endpoint
- The withCredentials: true says that cookies should be included in cross-origin requests.

```javascript
const response = await axios.get("http://localhost:8080/api/user", { withCredentials: true });
```

### access data

- response.data will give you the data that you returned with `Response`.
- You can also ask for the status with response.status...


