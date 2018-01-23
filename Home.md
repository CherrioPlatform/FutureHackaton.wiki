# Installation guide

**Prerequisites:

Install GIT client and clone FutureHackaton repository:

`git clone https://github.com/CherrioPlatform/FutureHackaton.git`

## DATABASE

Requirements: 

MySQL database server (tested with MariaDB 10.1.24)

Installation: 

### Checkout **database** branch:
`git checkout https://github.com/CherrioPlatform/FutureHackaton.git`
1.2 Execute databaseMPV.sql to deploy all required tables. Tables are already populated with demo data.

2. PLATFORM

Requirements: 

Apache server that supports PHP (tested with PHP version 5.6.3)

Installation: 

2.1 Checkout **platform** branch:
`git checkout https://github.com/CherrioPlatform/FutureHackaton.git`
2.2 Move all data to path, where you want to be located.
2.3 Update config file (application/config/database.php) with connections string and authentication data from your database server. If used on same machine, you can use localhost.
2.4 Update Twitter and Facebook authorization tokens (application/config/constants.php):
> TWITTER_CONSUMER_KEY
> TWITTER_CONSUMER_SECRET
> FACEBOOK_ID

3. SMART-CONTRACT

Requirements: 

All smart contracts should be deployed on Rinkeby Ethereum testnet (Solidity v.0.4.19 used)

Installation:

3.1 Checkout **smart-contracts** branch:
`git checkout https://github.com/CherrioPlatform/FutureHackaton.git`
3.2 Deploy campaignToken.sol using environment of your choice (e.g. Online Solidity Browser 0.4.20 commit)
3.3 Check on Etherscan.io for smart contract's address.