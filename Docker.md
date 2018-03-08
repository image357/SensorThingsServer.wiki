```bash
git clone https://github.com/image357/SensorThingsServer.git && \
git -C ./SensorThingsServer checkout 3c73ab3400338fbba1b8ab611a25ce26775e01b3 && \
sudo docker-compose -f ./SensorThingsServer/docker-compose.yaml up --build -d
```