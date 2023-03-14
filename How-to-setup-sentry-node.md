From the opera version [1.1.2-rc.6](https://github.com/Fantom-foundation/go-opera/tree/release/1.1.2-rc.6), we introduce the two new command options to support the sentry node.

Basically, the sentry node will allow node operator to protect the private rpc/validator node from the external network, it only sync the data via public sentry node. We can understand that the private rpc/validator node will only peer with one or more specific sentry node. This document will guide a simple steps to setup for one sentry node and one rpc node.


1. Collect the IP address of the sentry nodes via cloud service or running this cmd `curl v4.ident.me` in the console, for instance `167.71.204.107`

2. Collect the enode of the rpc node, for instance `"enode://6ea680dccdfd7eedb3ca93f0f188447a3e7bf5b83eba546d6c6cf2df5fc2b3f902eb224906bd9a6e9478eb7e7e836d0b1716ecd4b3b9e009a479a756177b2541@167.71.200.17:5050"` by starting the rpc node as your desire node with `--iprestrict 167.71.204.107` option. The `--iprestrict` mean restrict the rpc node only can dial to that IP address, so the rpc node can only peer with the sentry node. For more stable connection, we can also peer the rpc node with multiple sentry nodes by separating the sentry nodes IP by comma like `--iprestrict 167.71.204.107,113.190.44.5,15.158.13.16`

3. Now, we can start the sentry node as normally with one more option like `--privatenodes "enode://6ea680dccdfd7eedb3ca93f0f188447a3e7bf5b83eba546d6c6cf2df5fc2b3f902eb224906bd9a6e9478eb7e7e836d0b1716ecd4b3b9e009a479a756177b2541@167.71.200.17:5050"`. This will take sentry node that the rpc node is private, so don't public rpc node connect information to other node. So basically, other nodes cannot know the connection info of the private rpc node.

4. Due to it's hard to rpc node and sentry node can peer together by node discovery so we still need to add peer manually for the moment. We can do it by using `Lachesis JavaScript console!`; on sentry node, attach the js console then run `admin.addPeer("enode://6ea680dccdfd7eedb3ca93f0f188447a3e7bf5b83eba546d6c6cf2df5fc2b3f902eb224906bd9a6e9478eb7e7e836d0b1716ecd4b3b9e009a479a756177b2541@167.71.200.17:5050")` to add rpc node as sentry node's peer. If the sentry node peers is full, we need to call `admin.removePeer()` first.


Voila! Now we already install private rpc node succesfully!









