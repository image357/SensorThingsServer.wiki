# User Defined ID
This will create a FROST-Server instance with user defined ids for things and datastreams via the **"properties"** field **"@iot.id"**.

## Install
```bash
git clone https://github.com/image357/SensorThingsServer.git && \
git -C ./SensorThingsServer checkout 3c73ab3400338fbba1b8ab611a25ce26775e01b3 && \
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
