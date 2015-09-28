We always design and implement restful APIs which is accessed by client only, but isomorphic app is not. It needs a way to access APIs from client and server both and just write once is good.

## Extension for API Request
With API Request Extension provided, you can send request to server and access APIs with simple method. It was attached on `Fluky` instance, so you can use it everywhere.

In fact, this extension is based on `superagent`, the most of superagent methods can be used directly. All of methods will return a `thunk`, you have to call with `yield` in generator function.

### GET
```fs
var res = yield Fluky.request
    .get('/apis/article/1')
    .query();
```

### POST
```fs
var res = yield Fluky.request
    .post('/apis/article')
    .send({
        title: 'Hello',
        text: 'Good'
    });
```

### PUT
```fs
var res = yield Fluky.request
    .put('/apis/article')
    .send({
        title: 'Hello',
        text: 'Good'
    });
```

### DELETE
```fs
var res = yield Fluky.request
    .del('/apis/article/1')
    .query();
```