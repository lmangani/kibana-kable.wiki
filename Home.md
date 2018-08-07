## Random Examples
```
.index('heplify-*').top(NetSrcIP.keyword,10).search(SIP.Cseq.Method.keyword:'INVITE')
```

####
```
.index('heplify-*').search(SIP.Cseq.Method.keyword:'INVITE').top(NetSrcIP.keyword,20).top(NetDstIP.keyword,20)
```

## API
### `/api/kable/run`
#### Kable
```
curl -XPOST -H "Content-Type: application/json" -H "Accept: application/json, text/plain, */*" -H "kbn-xsrf: anything" -H "Connection: keep-alive" localhost:5601/api/kable/run -d '{"expression":".index(_all)","time":{"from":"now-15m","mode":"quick","timezone":"Europe/Berlin","to":"now"}}'
```
### `/api/timelion/run`
#### Timelion
```
curl -XPOST \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/plain, */*" \
-H "kbn-xsrf: anything" -H "Connection: keep-alive" \
localhost:5601/api/timelion/run \
-d '{"sheet":[".es(*).label(all)"],"time":{"from":"now-15m","interval":"auto","mode":"quick","timezone":"Europe/Berlin","to":"now"}}'
```