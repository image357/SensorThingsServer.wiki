```bash
git clone https://github.com/image357/SensorThingsServer.git
git -C ./SensorThingsServer checkout setUserDefinedID
git -C ./SensorThingsServer checkout 8376c01d5bbf0e1ac65a0bf83f43ac945519171e
sudo docker-compose -f ./SensorThingsServer/docker-compose.yaml up --build -d
docker exec -it `docker container ls | grep postgis | cut -d " " -f1` psql -U sensorthings -d sensorthings -c 'CREATE EXTENSION "uuid-ossp"'
```