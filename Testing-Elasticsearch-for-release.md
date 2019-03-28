- Test deploy without `SCALE_ELASTICSEARCH_URLS` set. Elasticsearch 6 should be deployed.
- Test deploy with `SCALE_ELASTICSEARCH_URLS` set to previously created. Use VIP.
- Update Elasticsearch to enforce auth. Test deploy with `SCALE_ELASTICSEARCH_URLS` set to previously created. Use VIP.

Environment on the container:
```
xpack.security.enabled=true
```

Inside the container, to enable trial and generate passwords:
```
curl -XPOST localhost:9200/_xpack/license/start_trial?acknowledge=true
bin/elasticsearch-setup-passwords auto -b
```

