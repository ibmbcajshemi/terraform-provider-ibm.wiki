Welcome to the terraform-provider-ibm wiki!
```
I finally figured it out. Target total storage is 24TIB, osdSize is 4TiB. The total storage capacity of my ODF cluster is equivalent to the osdSize multiplied by the numOfOsd. In my case the numOfOsd is 6. So in my case I need to specify 2 because
---
ODF creates three times the specified number. For example, if I enter 1, ODF creates 3 OSDs, if I enter 2, ODF creates 6 OSDs. etc.
---


```


```
oc edit ocscluster ocscluster-auto
```