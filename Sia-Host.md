# Sia Host
This script exports various metrics of the sia host.

## Script
```sh
curl -Ssf -A "Sia-Agent" "http://sia-host:9980/hostdb/hosts/$1" | jq -r '.entry as $entry|(.entry|to_entries)+(.scorebreakdown|to_entries|map(.key="scorebreakdown_"+.key))|map(.value=(try (.value|tonumber) catch null)|select(.value!=null)|"sia_hostdb_\(.key){netaddress=\"\($entry.netaddress)\"} \(.value)")[]'
```

## Docker Stack
```yml
version: '3.7'

services:
  sia-host-exporter:
    image: ghcr.io/lolhens/prometheus-bash-exporter
    environment:
      SCRIPT_METRICS_SIAHOST: 'curl -Ssf -A "Sia-Agent" "http://sia-host:9980/hostdb/hosts/$$1" | jq -r ''.entry as $$entry|(.entry|to_entries)+(.scorebreakdown|to_entries|map(.key="scorebreakdown_"+.key))|map(.value=(try (.value|tonumber) catch null)|select(.value!=null)|"sia_hostdb_\(.key){netaddress=\"\($$entry.netaddress)\"} \(.value)")[]'''
      SCRIPT_METRICS: 'bash -c "$$SCRIPT_METRICS_SIAHOST" "" "ed25519:<key>"'
```