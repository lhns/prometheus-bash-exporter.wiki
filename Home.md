# Welcome to the prometheus-bash-exporter wiki!

This wiki contains a collection of scripts to monitor various things. Feel free to contribute your own monitoring scripts!

## Collection
- [Docker Hub Rate Limit](https://github.com/LolHens/prometheus-bash-exporter/wiki/Docker-Hub-Rate-Limit)
- [Sia Host](https://github.com/LolHens/prometheus-bash-exporter/wiki/Sia-Host)
- [SiaStats.info](https://github.com/LolHens/prometheus-bash-exporter/wiki/SiaStats.info)
- [Tasmota Energy Usage](https://github.com/LolHens/prometheus-bash-exporter/wiki/Tasmota-Energy-Usage)

## JSON to Metrics with JQ
```jq
def metrics(prefix; labels): . as $root|prefix as $prefix|labels as $labels|([paths(scalars)]|map({key: [$prefix[], .[]]|join("_")|ascii_downcase|gsub("[^a-z0-9_]+"; "_"), value: (. as $path|$root|getpath($path)|if tostring|test("^([+-]?(?:\\d+\\.?|\\d*\\.\\d+))(?:[Ee][+-]?\\d+)?$") then tonumber else null end)}))|map(select(.value!=null)|"\(.key){\($labels|to_entries|map("\(.key)=\"\(.value)\"")|join(", "))} \(.value)");
```
