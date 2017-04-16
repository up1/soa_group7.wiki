# Setting up Dockerfile
```
FROM prom/prometheus
ADD prometheus.yml /etc/prometheus/
```

# Editing prometheus.yml
Add Prometheus URL to `scrape_configs`
![Imgur](http://i.imgur.com/EzYxqEy.png)

# Build image
```sh
docker build prometheus/ -t shenzhentagram-prometheus
```
# Run image 
```sh
docker run -p 9090:9090 --name prometheus -d shenzhentagram-prometheus
```
# Check service connection 
Click `status` > `target`
![Imgur](http://i.imgur.com/0Yu10uT.png)