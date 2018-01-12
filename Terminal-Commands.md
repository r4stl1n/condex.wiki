Start the application 
```
$ python main.py
```

If you have not run the celery tasks and you want to check out these commands you may need to issue the following statements first or you'll likely run into application issues

```
$ debug coin_update
$ debug wallet_update
```
## Show Commands

### show coins
Display all available coin pairs on the exchange.

### show stats
Display text representation of the current value of the index and the individual percentage distributions and values of any coins held in the index.

### show index
Display visual representation of the current value of the index and the individual percentage distributions and values of any coins held in the index.

## Index Commands

### index export

Export the current coin settings in the index as a JSON file. It will write this to index.json

### index import

Destructively import prior coin settings as a JSON file. File must be named index.json and be in the root of the project. It is not recommended to hand-edit or create this file.

### index marketcap (num_coins)
Generate an index.json file based on current market cap. This will include the top number of coins specified (if supported by Bittrex) and they will be automatically weighted based on market cap. After running this command you can import the new index by running `index import`

Parameters
* num_coins - the number of coins you'd like to include in your index

### index add (coin) (percentage) (lock)
Add a new coin into the index

Parameters
* coin - the desired coin symbol to add  
* percentage - the desired percentage (as a number) of the index the new coin should be allocated  
* lock (Optional) - boolean (true/false) value to lock the desired % of a coin and prevent it being adjusted when other coins are added/updated. If not specified defaults to False

### index update (coin) (percentage) (lock)
Update a coin within the index  

Parameters
* coin - the desired coin symbol to update  
* percentage - the new desired percentage of the index the coin should be allocated  
* lock - boolean (true/false) value to lock the desired % of a coin and prevent it being adjusted when other coins are added/updated  

### index lock (coin)
Lock a coin to prevent it being adjusted

Parameters
* coin - the desired coin symbol to update

### index unlock (coin)
Unlock a coin to allow it to be adjusted

Parameters
* coin - the desired coin symbol to update

### index remove (coin)
Remove a coin from the index. You **cannot** remove BTC from the index

Parameters
* coin - the desired coin symbol to update

### index threshhold (percentage)
Change the re-balance threshold percentage within the index

Parameters
* percentage - the new percentage a coin can move from it's desired percentage before it becomes eligible to be re-balanced

### index rtime (tickcount)
Change the frequency the index performs a rebalance 

Parameters
* tickcount - number (in minutes) between each rebalance

### index start now

Start the index process and buy all the required amounts of coins to match the desired percentages

### index equalweight
Equally distribute the unlocked allocation across the unlocked coins.  (ie. If existing coins are BTC, ETH, LTC, BCH will set each to 25%)

### index bulkadd (coins)
Add multiple coins to the index, will set minimum necessary allocation to each.  Afterwards can update each or use index equalweight to set the necessary allocation.
Parameters
* coins - enter the coins to add the index separated by comma.  (ie. index bulkadd ETH,LTC,XRP)

## Debug Commands
The below functions are run automatically within the Celery task processes and are not required during normal usage of the index.

### debug coin_update

Run an API call to request the current values of coins from the exchange

### debug wallet_update

Run an API call to request the current amounts of owned coins from the exchange and update the index with those values

### debug perform_algo

Run the function to calculate and create the list of coins which have exceeded the threshold are are due for re-balancing and pass them into the re-balance function to be purchased and sold.

### debug perform_rebalance (coin1) (amount1) (coin2) (amount2)

Run the function to sell a coin above the threshold percentage and buy one below it

Parameters
* coin1 - the coin to sell
* amount1 - the amount of coin1 to sell
* coin2 - the coin to buy
* amount2 - the amount of coin2 to buy