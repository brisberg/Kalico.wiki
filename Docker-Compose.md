This app is a combined container app. I'm using Docker Compose 1.9 to orchestrate launching the containers.

There are three containers in this app:
- Frontend: A simple nodejs server that simply serves up the `bundle.js` file to any request.
- Backend: A Nodejs/Express server to handle API requests and interact with the database.
- DB: Stock `mongodb:3.0` image from DockerHub.

The `docker-compose.yml` has been distributed into three files in the `.docker-compose` directory. These yml files are `common.yml`, which contains generalized app configuration for any environment, and `development.yml` and `production.yml`, which extend `common.yml` with specific configuration for each environment.

You can launch the fleet with the following command:
`docker-compose -f .docker-compose/development.yml up`

Which will produce a interleaved console output of all the services.


### Database Connection

To make sure the database container is running and initialized before the backend tries to connect, use the callback on the `mongoose.connect` call like this:

```
mongoose.connect(connectionString, function () {
    var db = mongoose.connection;
    db.on('error', console.error.bind(console, 'connection error'));
    db.once('open', function callbck() {
        console.log('Mongoose connected at: ', connectionString);
    });
  });
```


Additional Reading:
* https://blog.docker.com/2015/04/easily-configure-apps-for-multiple-environments-with-compose-1-2-and-much-more/
* https://docs.docker.com/compose/networking/