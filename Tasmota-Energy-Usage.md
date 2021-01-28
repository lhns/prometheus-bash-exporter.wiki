This script exports [Tasmota](https://github.com/arendst/Tasmota) power sensor metrics.

## Metrics
```
tasmota_power_total{netaddress="1.2.3.4"} 0.001
tasmota_power_yesterday{netaddress="1.2.3.4"} 0.001
tasmota_power_today{netaddress="1.2.3.4"} 0.001
tasmota_power_power{netaddress="1.2.3.4"} 160
tasmota_power_apparentpower{netaddress="1.2.3.4"} 200
tasmota_power_reactivepower{netaddress="1.2.3.4"} 80
tasmota_power_factor{netaddress="1.2.3.4"} 1.00
tasmota_power_voltage{netaddress="1.2.3.4"} 230
tasmota_power_current{netaddress="1.2.3.4"} 0.8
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