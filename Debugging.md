# curl
To read the database with curl use
```bash
curl -X GET http://129.13.169.126:8084/SensorThingsService/v1.0/Things
curl -X GET http://129.13.169.126:8084/SensorThingsService/v1.0/Datastreams
```

To insert a new thing use
```bash
# Create new Thing:
curl -X POST -H "Content-Type: application/json" -d @./exampleThing.json http://129.13.169.126:8084/SensorThingsService/v1.0/Things

# Create new Thing with Datastream:
curl -X POST -H "Content-Type: application/json" -d @./exampleBoth.json http://129.13.169.126:8084/SensorThingsService/v1.0/Things

# Create Datastream for Thing:
curl -X POST -H "Content-Type: application/json" -d @./exampleDatastream.json "http://129.13.169.126:8084/SensorThingsService/v1.0/Things(id)/Datastreams"
```
