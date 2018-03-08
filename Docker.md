# Install
```bash
git clone https://github.com/image357/SensorThingsServer.git && \
git -C ./SensorThingsServer checkout 3c73ab3400338fbba1b8ab611a25ce26775e01b3 && \
sudo docker-compose -f ./SensorThingsServer/docker-compose.yaml up --build -d
```

# Config
```bash
docker-compose -f ./SensorThingsServer/docker-compose.yaml exec database psql -U sensorthings -d sensorthings -c 'CREATE EXTENSION IF NOT EXISTS "postgis"' && \
docker-compose -f ./SensorThingsServer/docker-compose.yaml exec database psql -U sensorthings -d sensorthings -c 'CREATE EXTENSION IF NOT EXISTS "uuid-ossp"' && \
curl -X POST http://localhost:8080/FROST/DatabaseStatus
```