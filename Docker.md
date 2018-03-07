```bash
git clone https://github.com/image357/SensorThingsServer.git
git -C ./SensorThingsServer checkout setUserDefinedID
git -C ./SensorThingsServer checkout 0bcd2edd8b9928868e904ee755d900d2e1a72cbb
sudo docker-compose -f ./SensorThingsServer/docker-compose.yaml up --build -d
sudo docker-compose -f ./SensorThingsServer/docker-compose.yaml exec database psql -U sensorthings -d sensorthings -c 'CREATE EXTENSION "uuid-ossp"'
```