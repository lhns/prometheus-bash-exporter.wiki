This script exports the ceph mds perf dump metrics for the mds_cache json object.

# Script
```sh
while IFS= read -r socket; do docker run --rm -v /var/run/ceph:/var/run/ceph 127.0.0.1:5000/ceph/ceph:v15.2.8 ceph daemon "$socket" perf dump | jq -r --arg socket "$socket" '($socket|capture(".*/(?<cluster_id>.*?)/ceph-mds\\.(?<daemon_id>(?<fs>.*?)\\.(?<node>.*?)\\..*?)\\.asok")) as $labels|.mds_cache//{}|to_entries|map(.value=(try (.value|tonumber) catch null)|select(.value!=null)|"ceph_mds_cache_\(.key|ascii_downcase){\($labels|to_entries|map("\(.key)=\"\(.value)\"")|join(", "))} \(.value)")[]'; done < <(ls -1 /var/run/ceph/*/ceph-mds.*.asok)
```
