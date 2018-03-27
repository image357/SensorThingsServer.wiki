# curl
To read the database with curl use
```bash
curl -X GET "http://192.168.56.101:8084/FROST-Server/v1.0/Things"
curl -X GET "http://192.168.56.101:8084/FROST-Server/v1.0/Datastreams"
```

To insert a new thing use
```bash
# Create new Thing:
curl -X POST -H "Content-Type: application/json" -d @./exampleThing1.json "http://192.168.56.101:8084/FROST-Server/v1.0/Things"

# Create new Thing with Datastream:
curl -X POST -H "Content-Type: application/json" -d @./exampleBoth1.json "http://192.168.56.101:8084/FROST-Server/v1.0/Things"

# Create Datastream for Thing:
curl -X POST -H "Content-Type: application/json" -d @./exampleDatastream1.json "http://192.168.56.101:8084/FROST-Server/v1.0/Things('<PUT ID HERE>')/Datastreams"
```
