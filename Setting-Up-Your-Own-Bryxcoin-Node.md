# Setting Up Your Own Bryxcoin Node

Bryxcoin technically functions like a private blockchain, however the design principles that go into the actual development of bryxcoin mirror those of a public blockchain-- as such, it is reasonable to assume that users of the network may want to deploy their own copy of the ledger.

The bryxcoin masternodes are deployed with both Kuberenets (k8s), as well as via a traditional Virtual Private Server (vps).

## k8s

### Prerequisites:
  1. Access to a k8s cluster, with `kubectl` installed
  2. `helm` installed
  3. `git` installed

### Steps

1. Clone the bryxcoin repo with `$ git clone https://github.com/bagelbotdev/coin.git && cd coin/`
2. Create a namespace for the chart with `kubectl create namespace bryxcoin`
2. Deploy the helm chart. Note that `<chart_name>` and `<target_url>` can be customized. `<chart_name>` is simply the name for the deployment within the specified namespace, and `<target_url>` is the url host for the ingress to use.

```
$ helm install <chart_name> chart \
   --namespace bryxcoin \
   --values chart/values.yaml \
   --set ingress.hosts[0].host=<target_url>
```

For example, to create a bryxcoin deployment called `my-bryxcoin` hosted at `my-bryxcoin.erwijet.com`, you would first create a DNS record pointing `my-bryxcoin.erwijet.com` at the IP address of your k8s cluster, then run
```
$ helm install my-bryxcoin chart \
   --namespace bryxcoin \
   --values chart/values.yaml \
   --set ingress.hosts[0].host=my-bryxcoin.erwijet.com
```


## vps

Deployment on a vps is arguably more simple, and requires less prerequisites. You do, of course, lose the clout of using k8s but eh, cest la vie or something like that...

Although technically this set up does not require the use of a process manager, this walkthrough will go over the steps of getting bryxcoin running on a vps with [pm2](https://pm2.keymetrics.io/).

Additionally, for this example we will assume that we have a vps running at `http://my-bryxcoin.erwijet.com`.

Prerequisites:
  - `nodejs >= 8`, but preferably the latest version.
  - `git` installed

1. Connect to the remote machine and clone the coin repo
```
$ ssh root@my-bryxcoin.erwijet.com
$ git clone https://github.com/bagelbotdev/coin.git && cd coin/
```

2. Install `pm2` with `npm`
```
$ npm install -g pm2
```

3. Daemonize the deployment
```sh
# pwd: ~/coin

# create startup script
$ pm2 startup

# start bryxcoin with pm2
$ pm2 start 'npm start'

# push current process list to startup list (i.e. restart bryxcoin on machine reboot)
$ pm2 save
```

---

### Connecting your node to the bryxcoin network

Say, for example, that we had a new node running at bryxcoin-node01.erwijet.com. To add this node to the bryxcoin network we would have to add a bryxcoin masternode as a peer.

```
$ curl -X POST \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json' \
  -d '{"url": "bryxcoin-master01.erwijet.com"}' \
  'http://bryxcoin-node01.erwijet.com/node/peers'
```

Then, navigate to the [bryxcoin node registrar](https://bryxcoin-registrar.erwijet.com) and create a new host `bryxcoin-node01.erwijet.com`. Adding the host to the registrar will subscribe the node to new blocked created throughout the network.

Then, navigate to `http://bryxcoin-node01.erwijet.com/blockchain` to check the blockchain. You should see that the blocks themselves mirror that of the masternodes. Additionally, on the registrar page you can view information about the node status, as well as if it is up to date with the current blockchain.