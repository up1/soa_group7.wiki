# Install Grafana using Docker
```sh
docker run -d -p 3000:3000 grafana/grafana
```

# Add Prometheus data sources
1. Login using username: `admin` password: `admin`
2. Open the side menu by clicking the `Grafana` icon in the top header.
3. In the side menu under the `Dashboards` link you should find a link named `Data Sources`.
4. Click the `Add new` link in the top header.
5. Select `Prometheus` from the dropdown.
![Imgur](http://i.imgur.com/LO2QOUT.png)

|Name    |Description |
|--------|------------|
|Name    |The data source name, important that this is the same as in Grafana v1.x if you plan to import old dashboards.|
|Default|Default data source means that it will be pre-selected for new panels.|
|Url	|The http protocol, ip and port of you Prometheus server (default port is usually 9090)|
|Access	|Proxy = access via Grafana backend, Direct = access directly from browser.|
|Basic Auth	|Enable basic authentication to the Prometheus datasource.|
|User	|Name of your Prometheus user|
|Password	|Database user’s password|