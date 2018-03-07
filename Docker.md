```bash
git clone https://github.com/image357/SensorThingsServer.git . && \
git checkout setUserDefinedID && \
sudo docker-compose up --build -d && \
sleep 30 && \
docker exec -it `docker container ls | grep postgis | cut -d " " -f1` psql -U sensorthings -d sensorthings -c 'CREATE EXTENSION "uuid-ossp"'
```