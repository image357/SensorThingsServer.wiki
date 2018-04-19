# User Defined ID
This will create a FROST-Server instance with user defined ids for things and datastreams via the **"properties"** field **"@iot.id"**.

## Install
```bash
rm -rf docker-setup && \
git clone https://github.com/image357/docker-SensorThingsServer.git docker-setup && \
docker-compose -f ./docker-setup/docker-compose.yml up --build -d
```

## Config
```bash
docker-compose -f ./docker-setup/docker-compose.yml exec database psql -U sensorthings -d sensorthings -c 'CREATE EXTENSION IF NOT EXISTS "postgis"' && \
docker-compose -f ./docker-setup/docker-compose.yml exec database psql -U sensorthings -d sensorthings -c 'CREATE EXTENSION IF NOT EXISTS "uuid-ossp"' && \
curl -X POST http://localhost:8080/FROST-Server/DatabaseStatus
```

## Test
```bash
curl -X GET "http://localhost:8080/FROST-Server/v1.0/Things"
```
