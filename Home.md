Example config:

```
BHD:
  pledgeTo: 3LxNj4jkU251oKqaSxLxRLgcTBNu58maWf
  walletUrls:
  - url: http://someuser:somepass@127.0.0.1:8732
    walletPassphrase: for encrypted wallets
  pledgeThreshold: 1
  moveOtherPledges: false
BOOM:
  pledgeTo: BOOM-2RKG-UQW9-UKEV-D9HVN
  accountIdToPassPhrase:
    '1234567890': my secret passphrase here
  walletUrl: http://127.0.0.1:9925
  pledgeThreshold: 5
  moveOtherPledges: true
DISC:
  pledgeTo: ['1LLB4uVBUEgr9ERGoHV2tLaYFnQjfak7K3', 70]
  sendTo: ['1F9nVpiA7iKcrpyHCGw6AeqMdU9EebZmrw', 30]
  walletUrls:
  - http://someuser:somepass@127.0.0.1:63336
  pledgeThreshold: 5
  sendThreshold: 5
  moveOtherPledges: true
LHD:
  pledgeTo: 37vyzxepZ2foekG9ih7MzUy5HhDa61fDCy
  walletUrls:
  - http://someuser:somepass@127.0.0.1:9832
  pledgeThreshold: 1
  moveOtherPledges: true
HDD:
  pledgeTo: 37p248EE7vozR2bk69yT5MXkM71c65JZv8
  walletUrls:
  - http://hddcash:aWJGS22RctmT9Wh8uptX@127.0.0.1:6332
  pledgeThreshold: 1
  moveOtherPledges: true
XHD:
  pledgeTo: 3BavJsWWGmDd1ZBzNGQV8ejkqXLXntdMsy
  walletUrls:
  - http://someuser:somepass@127.0.0.1:8032
  pledgeThreshold: 1
  moveOtherPledges: true
  lockingPeriod: '9 months'
```
