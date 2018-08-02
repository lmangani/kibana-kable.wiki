## Random Examples
```
.index('heplify-*').top(NetSrcIP.keyword,10).search(SIP.Cseq.Method.keyword:'INVITE')
```

####
```
.index('heplify-*').search(SIP.Cseq.Method.keyword:'INVITE').top(NetSrcIP.keyword,20).top(NetDstIP.keyword,20)
```