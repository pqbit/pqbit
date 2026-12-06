# Hi, I'm pqbit

I help maintain Qbitcoin Core and publish releases for people who run their own nodes. I also work on the browser wallet that generates QBIT receiving addresses and the block explorer that lets you look up a payment by its transaction ID. [Qbitcoin projects](https://github.com/postquantumbtc) · [Core releases](https://github.com/postquantumbtc/qbitcoin/releases)

## A first look at Aden

Aden is Qbitcoin's public test network. If you're connecting an app to it, one way to check which chain you're reading is to ask the explorer for block zero.

```sh
curl -fsS https://explorer.postquantumbtc.org/aden/api/v1/blocks/0
```

The `data.hash` field identifies Aden's genesis block. You can compare it with the output of `./qcli --network aden getblockhash 0` on your own node. [View the block](https://explorer.postquantumbtc.org/aden/block/0) · [Network identifiers](https://github.com/postquantumbtc/qbitcoin/blob/main/doc/qbitcoin-networks.md)
