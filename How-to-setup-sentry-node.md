From the opera version [1.1.2-rc.6](https://github.com/Fantom-foundation/go-opera/tree/release/1.1.2-rc.6), we introduce the command options to support the sentry node.

Basically, the sentry node will allow node operator to protect their private rpc/validator nodes from the external network, it only sync data via sentry node. We can understand that private rpc/validator nodes will only peer with one or more specific sentry nodes. This document will guide a simple steps to setup for one sentry node and one private RPC node.

1. Collect the IP address of the sentry nodes via cloud service or running this cmd `curl v4.ident.me` in the console, for instance `167.71.204.107`

2. Start the private RPC node normally and with `--iprestrict 167.71.204.107` cmd option to restrict it to peer only with the sentry node (**IP**: `167.71.204.107`) and other nodes cannot peer with the private RPC node as well.

3. Collect the `enode` of the RPC node on (2). For example: 
```
"enode://6ea680dccdfd7eedb3ca93f0f188447a3e7bf5b83eba546d6c6cf2df5fc2b3f902eb224906bd9a6e9478eb7e7e836d0b1716ecd4b3b9e009a479a756177b2541@167.71.200.17:5050"
```

4. Start the sentry node as normally with one more option like below 

```--privatenodes "enode://6ea680dccdfd7eedb3ca93f0f188447a3e7bf5b83eba546d6c6cf2df5fc2b3f902eb224906bd9a6e9478eb7e7e836d0b1716ecd4b3b9e009a479a756177b2541@167.71.200.17:5050"```

This will add private RPC node as static and trusted peer on sentry node. So sentry node always try to connect/peer to the private RPC node even when the sentry node's max peer limit is over and sentry node won't broadcast the private node information to it's peers to ensure that private RPC node is protected and always be connected with sentry node.









