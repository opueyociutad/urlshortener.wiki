**{DOCUMENTATION IN PROGRESS}**

# Metrics
[]

You can check the list of available metrics by accessing `/actuator/metrics`.

Then you can access a specific metric by appending it's name to the previous endpoint. For example:
- **Uptime:** `actuator/metrics/process.uptime`
- **Memory Used:** `/actuator/metrics/jvm.memory.used`
- **Memory Total:** `http://0.0.0.0:8080/actuator/metrics/jvm.memory.max`
- **Total redirection Time:** `/actuator/metrics/redirection.time`


## Prometheus
Special formats for Prometheus metrics are provided through `/actuator/prometheus`.

In order to use Prometheus for monitoring, first download the latest Prometheus release from their [download page](https://prometheus.io/download/). Then, configure Prometheus so it scrapes the data from the url shortner service. To do this, change the configuration in `prometheus.yml` by adding a scrape_configuration that targets the corresponding address and endpoint.
In  short, your final `prometheus.yml` should include a scrape job similar to this:
```yml
scrape_configs:
  - job_name: "spring boot scrape"
    metrics_path: "actuator/prometheus"
    scrape_interval: 5s
    static_configs:
      - targets: ["localhost:8080"] # Replace with corresponding address and port
```

### System uptime
### Memory Used
### Memory Free
### Redirection Time
