```bash
git clone https://github.com/image357/SensorThingsServer.git
git -C ./SensorThingsServer checkout setUserDefinedID
git -C ./SensorThingsServer checkout 13897ecb47d383ce46fca5222e16ce4d02cba5d9
sudo docker-compose -f ./SensorThingsServer/docker-compose.yaml up --build -d
docker exec -it `docker container ls | grep postgis | cut -d " " -f1` psql -U sensorthings -d sensorthings -c 'CREATE EXTENSION "uuid-ossp"'
```