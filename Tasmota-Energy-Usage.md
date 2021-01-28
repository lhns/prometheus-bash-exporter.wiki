This script exports [Tasmota](https://github.com/arendst/Tasmota) power sensor metrics.

## Metrics
```
dockerhub_ratelimit_limit 100
dockerhub_ratelimit_remaining 5
```

## Script
```sh
curl -Ssf "http://$1/cm?cmnd=Status%208" | jq -r --arg netaddress "$1" '.StatusSNS.ENERGY|to_entries|map(.value=(try (.value|tonumber) catch null)|select(.value!=null)|"tasmota_power_\(.key|ascii_downcase){netaddress=\"\($netaddress)\"} \(.value)")[]'
```

## Docker Stack
```yml
version: '3.7'

services:
  dockerhub-exporter:
    image: ghcr.io/lolhens/prometheus-bash-exporter
    environment:
      SCRIPT_METRICS_POWER: 'curl -Ssf "http://$$1/cm?cmnd=Status%208" | jq -r --arg netaddress "$$1" ''.StatusSNS.ENERGY|to_entries|map(.value=(try (.value|tonumber) catch null)|select(.value!=null)|"tasmota_power_\(.key|ascii_downcase){netaddress=\"\($$netaddress)\"} \(.value)")[]'''
      SCRIPT_METRICS: 'bash -c "$$SCRIPT_METRICS_POWER" -- 1.2.3.4'
```