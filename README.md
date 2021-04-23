# Token price API

Return the price of tokens and uniswap pairs for a given address

## Setup

Install the required packages:

```
pip install -r requirements.txt
```

## 配置网络


查找网络:

```
brownie networks list
```

修改 app.py中的网络配置:

``` 
network.connect(os.environ.get('NETWORK', 'mainnet'))
```

其他网络可以使用 brownie 命令行添加. 

参考  [brownie 官方文档](https://eth-brownie.readthedocs.io/en/stable/toctree.html)

Copy `.env.example` to `.env` and put your Infura Project ID in it.

## Usage

Run the server with:

```
flask run
```

To get the current UNI price open 

http://127.0.0.1:5000/token_price/0x1f9840a85d5af5bf1d1762f925bdaddc4201f984

To get the current ETH/UNI Uniswap LP token price open 

http://127.0.0.1:5000/uniswap_pair_price/0xd3d2e2692501a5c9ca623199d38826e513033a17



```
有一个小坑，记录一下。
请求api时出现 Error code 400, code 400, message Bad request version，后面有一串乱码
原因是请求时用的https，然而flask服务没有配置ssl证书，所有报错了。
换成http请求即可。
```

