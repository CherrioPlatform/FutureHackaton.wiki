# How donation process works?

Every registered user can donate from ETH address created on Rinkeby Ethereum Network.

Campaigns currenlty ends when all funds have been raised. After that organization gets 40% of all funds directly withdrawn to campaign's address. Then organization needs to provide documents, proving how they spent these funds. 

## For organization:
- Organization can login as normal user and can upload documents under campaign details for each finished campaign. (form for uploading documents visible!)

## For donor:
- Donor can only vote for credibility of documents for campaigns, where documents were uploaded (Vote button becomes visible!)

To get other 60% of funds, organization needs to provide documents and half of donors from this campaign need to confirm credibility - vote as Yes. 

If more than half od donors vote as Yes, 60% of funds are automatically withdrawn to campaign's address.

If more than half of donors vote as No, 60% of funds are automatically withdrawn to emergency pool. http://futurehack.cherr.io/en/emergency-pool

**IMPORTANT:** Voting currently works only with MetaMask. Every donor should import address that was used for donation. Address for donation should be same as address used with registration.

# Instructions for testing

Please, follow the steps below.

Rinkeby Testnet Addresses
https://www.myetherwallet.com/
Network: Rinkeby (etherscan.io)

1. Register new account on the platform and enter one of the following ETH addresses below during registration process. We have sent 5 test ETHs to each address.

```bash
DONOR 1
Address:
0xC3bb9CFcA47D19022148FFd0B55b83d5f20BEd5E
Private key:
860f096df0d4d28d42e97805a52c846d9704afd6150cfd15083f866083051761
```
```bash
DONOR 2
Address:
0x39628fe34EfbeD9A019Ded5585306862F410A3E0
Private key:
121ee3c0486a463cae4d32890a20e0cd4c6a4ea0aaae201cd5bf97bf71c1b3ba
```

```bash
DONOR 3
Address:
0xe93d6d493EF491DaBB22E652d2D9224A190edAe9
Private key:
97ed10735c87b2239a373adf6764168f4efa8fac27468aa2f8786319a2b05fe3
```

```bash
DONOR 4
Address:
0xc01C2026CFf3b3e1b95e52ff12c715542D3d89E6
Private key:
6cfac08e2299af43a9434cca7547f2f99c27cdf627d6ff66ebbf7b876d6adf2e
```

```bash
DONOR 5
Address:
0x055aFeCe0dEb2b0d3688617ce4325B3ce5eD0aa2
Private key:
43a1aa7a8b015bfd1d86f7b98f83854af2e230007b256a8384a65c85929c0bcc
```

2. Choose a campaign on homepage and donate some Ethers from MyEtherWallet or MetaMask to fill up 100% funds. Network must be always set to testnet Rinkeby (etherscan.io).

3. With demo organization login details you can log in and upload documents (images only) on campaigns that are finished and belongs to organization that is logged in.

```bash
DEMO ORGANIZATION LOGIN 1
Amnesty International
Username: contactus@amnesty.org
Password: ISMK
```

```bash
DEMO ORGANIZATION LOGIN 2
Red Cross
Username: info@redcross.org
Password: N9P4
```

```bash
DEMO ORGANIZATION LOGIN 3
UNICEF
Username: info@unicef.org
Password: NG4U
```

```bash
DEMO ORGANIZATION LOGIN 4
CHARITY WATER
Username: info@charitywater.org
Password: 4CN7
```

4. When documents are uploaded, logout from organization’s account.

5. Log in with account that donated for successful campaign. Go to campaign details and there you will see uploaded documents and vote buttons that appeared (GOOD and BAD).

6. Click on vote button GOOD or BAD and MetaMask popup should appear. Next send your vote. If your vote was successfull, you should see text: "You already voted"!

