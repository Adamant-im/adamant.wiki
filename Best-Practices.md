# Run own ADAMANT node

Though you can connect any ADAMANT node with API enabled, it is recommended to [run your own node](https://medium.com/adamant-im/how-to-run-your-adamant-node-on-ubuntu-990e391e8fcc):

* Support decentralization. More nodes—stronger network
* Robust performance. With your own node requests will be processed faster.
* High reliability. You can control API availability by yourself. If you are building service with ~100% uptime rate, run 3 or more ADAMANT nodes and implement Health check in your application, like [JS API](https://github.com/Adamant-im/adamant-api-jsclient/blob/master/helpers/healthCheck.js) or [ADAMANT Web app](https://github.com/Adamant-im/adamant-im/blob/master/src/lib/adamant-api-client.js) do.

ADAMANT has only secure API, and you cannot transfer passphrase to node to make any action with the wallet. Instead, ADAMANT node requires signed transaction to make any action. That is why no matter if you connect to locally installed node or remote one.

