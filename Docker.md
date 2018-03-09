# User Defined ID
This will create a FROST-Server instance with user defined ids for things and datastreams via the **"properties"** field **"@iot.id"**.

## Install
```bash
git clone https://github.com/image357/SensorThingsServer.git && \
git -C ./SensorThingsServer checkout 9d798845656d9ba05a02db5b044fbed1d5aef7d4 && \
docker-compose -f ./SensorThingsServer/docker-compose.yaml up --build -d
```

## Config
```bash
docker-compose -f ./SensorThingsServer/docker-compose.yaml exec database psql -U sensorthings -d sensorthings -c 'CREATE EXTENSION IF NOT EXISTS "postgis"' && \
docker-compose -f ./SensorThingsServer/docker-compose.yaml exec database psql -U sensorthings -d sensorthings -c 'CREATE EXTENSION IF NOT EXISTS "uuid-ossp"' && \
curl -X POST http://localhost:8080/FROST/DatabaseStatus
```

## Test
```bash
curl -X GET "http://localhost:8080/FROST/v1.0/Things"
```
