This script exports two metrics to monitor the dockerhub rate limit usage.

https://about.gitlab.com/blog/2020/11/18/docker-hub-rate-limit-monitoring/

## Metrics
```
dockerhub_ratelimit_limit 100
dockerhub_ratelimit_remaining 5
```

## Script
```sh
IMAGE="ratelimitpreview/test"; curl -sSf --head -H "Authorization: Bearer $(curl -Ssf "https://auth.docker.io/token?service=registry.docker.io&scope=repository:$IMAGE:pull" | jq -r .token)" https://registry-1.docker.io/v2/$IMAGE/manifests/latest | jq -Rsr 'split("\n")|map(select(test("^RateLimit"))|split(";")[0]|split(": *"; "")|"dockerhub_\(.[0]|ascii_downcase|gsub("[^a-z]"; "_")) \(.[1])")[]'
```

## Docker Stack
```yml
version: '3.7'

services:
  dockerhub-exporter:
    image: ghcr.io/lolhens/prometheus-bash-exporter
    environment:
      SCRIPT_METRICS: 'IMAGE="ratelimitpreview/test"; curl -sSf --head -H "Authorization: Bearer $$(curl -Ssf "https://auth.docker.io/token?service=registry.docker.io&scope=repository:$$IMAGE:pull" | jq -r .token)" https://registry-1.docker.io/v2/$$IMAGE/manifests/latest | jq -Rsr ''split("\n")|map(select(test("^RateLimit"))|split(";")[0]|split(": *"; "")|"dockerhub_\(.[0]|ascii_downcase|gsub("[^a-z]"; "_")) \(.[1])")[]'''
      CACHE_METRICS: '2min'
```