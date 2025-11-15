# Inri-Chain-Mining

INRI CHAIN is an open-source, fair secure network empowering people with transparency, inclusion, and decentralized innovation.

X          : https://x.com/inrichain

Website    : https://inri.life

Explorer   : https://explorer.inri.life


### A Step-by-Step Guide to Mining INRI-Chain Coin with Docker on Ubuntu



## 1. Create Wallet (If you don't have one)


```
docker run -it --rm \
  -v /inri:/root/.ethereum \
  ethereum/client-go:v1.10.26 \
  account new --password <(echo -n "your-strong-password")
```

→ Copy the address: 0x...

## 2. Download Genesis

```
curl -fSLo "$HOME/genesis.json" https://rpc.inri.life/genesis.json
```

## 3. Init Chain

```
docker rm -f inri-miner
docker run --rm -v /inri:/root/.ethereum -v "$HOME/genesis.json":/genesis.json:ro \
  ethereum/client-go:v1.10.26 init /genesis.json
```

## 4. Run Miner (FIXED)

```
docker run -d --name inri-miner --restart unless-stopped \
  -v /inri:/root/.ethereum \
  -p 30303:30303/tcp -p 30303:30303/udp \
  -p 8545:8545 -p 8546:8546 \
  ethereum/client-go:v1.10.26 \
  --networkid 3777 --port 30303 \
  --syncmode full --cache 1024 \
  --http --http.addr 0.0.0.0 --http.port 8545 \
  --http.api eth,net,web3,miner,txpool,admin --http.corsdomain "*" --http.vhosts "*" \
  --ws --ws.addr 0.0.0.0 --ws.port 8546 --ws.api eth,net,web3 \
  --bootnodes "enode://5c7c744a9ac53fdb9e529743208ebd123f11c73d973aa2cf653f3ac1bdf460b6f2a9b2aec23b8f2b9d692d8c898fe0e93dac8d7533db8926924e770969f3a46a@134.199.203.8:30303" \
  --mine --miner.threads 4 --miner.etherbase 0xYourWalletHere
```

- You'll need to wait for your node to fully synchronize with the network, a process that can take hours. 

- Correct operation is confirmed when you see logs indicating `a new block has been sealed`. 

- `The mined potential block` message shows your node has proposed a new block, and Successfully sealed new block confirms it has been finalized and permanently added to the chain.


## Docker Commands

See logs
```
docker logs -f inri-miner
```
Attach Console
```
docker exec -it inri-miner geth attach /root/.ethereum/geth.ipc
```
Stop Miner
```
docker stop inri-miner
```

Start Miner
```
docker start inri-miner
```
Stop & Delete Miner
```
docker rm -f inri-miner
```
