
### docker-compose.yaml


```yaml
version: "3"
services:
  prometheus:
    image: "prom/prometheus"
    ports:
      - "9090:9090"
    volumes:
      - "./prometheus.yaml:/etc/prometheus/prometheus.yml"
      - "./prometheus_data:/prometheus"

  grafana:
    image: "grafana/grafana"
    ports:
      - "3000:3000"

  mysql_exporter:
    image: "prom/mysqld-exporter"
    ports:
      - "9104:9104"
    environment: 
      - DATA_SOURCE_NAME=root:Qweasd123@(192.168.251.60:3306)/
```



### prometheus.yaml
```yaml
version: "3"
services:
  prometheus:
    image: "prom/prometheus"
    ports:
      - "9090:9090"
    volumes:
      - "./prometheus.yaml:/etc/prometheus/prometheus.yml"
      - "./prometheus_data:/prometheus"

  grafana:
    image: "grafana/grafana"
    ports:
      - "3000:3000"

  mysql_exporter:
    image: "prom/mysqld-exporter"
    ports:
      - "9104:9104"
    environment: 
      - DATA_SOURCE_NAME=root:Qweasd123@(192.168.251.60:3306)/

```


