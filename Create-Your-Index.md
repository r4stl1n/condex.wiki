Condex uses BTC pairs to trade between different currencies. You'll need to identify which coins *other than* BTC you'd like to include in your index. Next, you'll need to determine what percentage of your portfolio each coin should be.

Example: 
* BCH at 40%
* ETH at 10%

After starting Condex `python main.py` you'll need to add your coins
```
index add BCH 40 false
index add ETH 10 false
```

You can also configure a coin to be locked so Condex won't trade it.

Example:
* XRP at 50% locked
```
index add XRP 50 true
```

You can check on your progress during this stage at any time by running `show stats` Condex will output a table showing which coins are in the index.