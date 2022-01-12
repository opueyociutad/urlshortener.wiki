# Metrics
The service provides an endpoint to access the metrics of the service. You can check the list of available metrics by accessing `/actuator/metrics`.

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

If you've done this correctly, you should be able to see that the process is us up in the prometheus targets through the dashboard:
![Prometheus Dashboard targerts](https://raw.githubusercontent.com/iksopo/urlshortener/doc/img/targets.png)


### System uptime
You can get the current system uptime by doing the query `process_uptime_seconds`
![Process Uptime](https://raw.githubusercontent.com/iksopo/urlshortener/doc/img/uptime.png)

### Memory Used
You can get the current total memory used by doing the query `sum(jvm_memory_used_bytes)`
![Memory Used](https://raw.githubusercontent.com/iksopo/urlshortener/doc/img/memoryUsed.png)

### Memory Free
You can get the current total free memory by doing a query that subtracts the current memory used by the total available memory `sum(jvm_memory_max_bytes)-sum(jvm_memory_used_bytes)`
![Memory Free](https://raw.githubusercontent.com/iksopo/urlshortener/d1c320cf38423a5fd763c62a4fd20a8a9fa90ec0/img/memoryFree.png)

### Redirection Time
You can get the total redirection time in a specific time range by doing `rate(redirection_time_seconds_sum[15s])`. This will get the total redirection time of all redirections that occured in a range of 15 seconds, you can change the time but keep in mind that if it's lower than the scrape interval the results will be limited by the scrape interval.
![Redirection Time](https://raw.githubusercontent.com/iksopo/urlshortener/doc/img/redirectionTime.png)