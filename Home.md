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

`schematics.tfvars`

```
terraform init
terraform plan --var-file schematics.tfvars
terraform apply --var-file schematics.tfvars
```

```
## DEFAULT VALUES ARE SET ##
## Please change according to your configuratiom ##


# To enable ODF AddOn on your cluster
ibmcloud_api_key = "mXZ14dHromOJj31G3EUNRi0hpmI4SQ7CvRuEe9LODDWR"
cluster = "cjt2b7vd0bugsjl50h7g"
region = "us-south"
odfVersion = "4.13.0"


# To create the Ocscluster Custom Resource Definition, with the following specs
autoDiscoverDevices = "false"
billingType = "advanced"
clusterEncryption = "false"
hpcsBaseUrl = null
hpcsEncryption = "false"
hpcsInstanceId = null
hpcsSecretName = null
hpcsServiceName = null
hpcsTokenUrl = null
ignoreNoobaa = "false"
numOfOsd = "2"
ocsUpgrade = "true"
osdDevicePaths = null
osdSize = "1024Gi"
osdStorageClassName = "ibmc-vpc-block-metro-10iops-tier"
workerNodes =  "10.240.0.180,10.240.0.181,10.240.0.182,10.240.0.183,10.240.0.184,10.240.0.185"

```

`oc describe storagecluster -n openshift-storage`
`oc get ocscluster -o yaml`    