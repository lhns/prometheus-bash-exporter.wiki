This script exports the ceph mds perf dump metrics for the mds_cache json object.

# Script
```sh
while IFS= read -r socket; do docker run --rm -v /var/run/ceph:/var/run/ceph ceph/ceph:v15.2.8 ceph daemon "$socket" perf dump | jq -r --arg socket "$socket" '($socket|capture(".*/(?<cluster_id>.*?)/ceph-mds\\.(?<daemon_id>(?<fs>.*?)\\.(?<node>.*?)\\..*?)\\.asok")) as $labels|(. as $root|[paths(scalars)]|map({key: ["ceph", .[]]|join("_")|ascii_downcase|gsub("[^a-z0-9_]+"; "_"), value: (. as $path|$root|getpath($path)|try (tonumber) catch null)}))|map(select(.value!=null)|"\(.key){\($labels|to_entries|map("\(.key)=\"\(.value)\"")|join(", "))} \(.value)")[]'; done < <(ls -1 /var/run/ceph/*/ceph-mds.*.asok)
```
