## Example
Get all documents from index `heplify-*`, select the top 10 `NetSrcIP.keyword` and filter by `INVITE`
```
.index('heplify-*').top(NetSrcIP.keyword,10).search(SIP.Cseq.Method.keyword:'INVITE')
```