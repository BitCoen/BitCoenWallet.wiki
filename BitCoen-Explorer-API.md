
Explorer API provides some public exploring methods.

Base API endpoint:
**http://explorer.bitcoen.io/api_v1/**

## /?method=getInfo
Returns main info about network


## /?method=getWalletInfo&wallet=WALLET_ADDRESS
WALLET_ADDRESS - Tiny or full wallet address

Returns info about address and balance


## /?method=getWalletTransactions&wallet=WALLET_ADDRESS
WALLET_ADDRESS - Tiny or full wallet address

Returns income and outcome wallet transactions


## /?method=getTransactionByHash&hash=HASH
HASH - Transaction hash

Returns info about transaction


## /?method=getTransactionsByBlockIndex&id=INDEX
INDEX - Block index

Returns all transactions in block

