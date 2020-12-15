# SiaStats.info
This script exports metrics from [SiaStats.info](https://siastats.info)

## Script
```sh
curl -Ssf "https://siastats.info:3510/hosts-api/host/$1" | jq -r '. as $entry|(del(.id,.ip)|to_entries)+(.benchmarks|to_entries|map(.key="benchmarks_"+.key))|map(.value=(try (.value|tonumber) catch null)|select(.value!=null)|"siastats_\(.key){netaddress=\"\($entry.ip)\",id=\"\($entry.id)\"} \(.value)")[]'
```

## Docker Stack
```
version: '3.7'

services:
  siastats-prometheus-exporter:
    image: ghcr.io/lolhens/prometheus-bash-exporter
    environment:
      SCRIPT_METRICS_SIASTATS: 'curl -Ssf "https://siastats.info:3510/hosts-api/host/$$1" | jq -r ''. as $$entry|(del(.id,.ip)|to_entries)+(.benchmarks|to_entries|map(.key="benchmarks_"+.key))|map(.value=(try (.value|tonumber) catch null)|select(.value!=null)|"siastats_\(.key){netaddress=\"\($$entry.ip)\",id=\"\($$entry.id)\"} \(.value)")[]'''
      SCRIPT_METRICS: 'bash -c "$$SCRIPT_METRICS_SIASTATS" "" <sia host id>'
      CACHE_METRICS: '5min'
```