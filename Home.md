Welcome to the wiki for Acme Air!

### Prerequisites
* Find the following
  * host for cluster (ie. apps.acmeair45.cp.fyre.ibm.com)
* Update files with hard-coded hostname:  
  * .appsody-config.yaml > `stack` in each service
  * app-deploy.yaml > `route.host` in each service
* NOTE: Some labels and annotations in app-deploy.yaml may include hostnames, but those will not affect the application. They may be deleted if not desired.

### Set-up Documentation
[CP4A and Stackhub Setup](https://github.com/acmeair-svt/acmeair-mainservice-java/wiki/CP4A-and-Stackhub-Setup-for-Cluster) NOTE: Custom setup required

[MongoDB Setup](https://github.com/acmeair-svt/acmeair-mainservice-java/wiki/MongoDB-Setup)

[Eventing Setup](https://github.com/acmeair-svt/acmeair-mainservice-java/wiki/Eventing-Setup)

[jMeter Setup](https://github.com/acmeair-svt/acmeair-mainservice-java/wiki/jMeter-Setup)

### Miscellaneous

[Routing](https://github.com/acmeair-svt/acmeair-mainservice-java/wiki/Routing)