# Issue

Some wallets have lookahead value that's non-BIP32 compliant (larger than 20) due this [this issue](https://github.com/kyokan/bob-wallet/issues/307). Wallets with this problem will see incomplete account history and balance after import.

# Pre-requisite for the fix
This solution requires:
- Bob Wallet 0.7.0-rc.2 (**unreleased**) or above
- `hs-client` (can be installed by `npm install -g hs-client`)
- `hsd` (can be installed by `npm install -g hsd`)
- Node.js v10 or higher


# Steps

1. Save the file [scan-and-fill-gap.js](https://gist.github.com/chikeichan/75a20a29db99e1eaf2d2577c13080f5e) to a new directory.

2. Enter your API key from Bob Wallet to line 13.

3. Enter the wallet id you want to fix to line 14.

4. Execute the script by entering `node {NEW_DIRECTORY}/scan-and-fill-gap.js`. The script will scan your wallet for account gaps larger than 20, and then generate keys for your account gap in wallet db. It will also trigger a `deepclean` + `rescan` to temporarily fix your wallet.

5. After you wallet is finished rescanning, you will find a file containing empty outputs in `{NEW_DIRECTORY}/empty-outputs.json`. This file contains outputs to all account addresses that needs to be filled in order to fix your wallet.

6. **Your wallet should now be restored after rescan is done. If you do not want to repeat these steps in future import, proceed to steps 7 - 10.**

7. Select your wallet in cli by running: `hsw-rpc selectwallet {walletid} --api-key={API_KEY}`

8. Unlock your wallet for 1 minute by running: `hsw-cli unlock --id={walletid} --api-key={API_KEY} {password} 60000`

9. Edit `{NEW_DIRECTORY}/empty-outputs.json` and add the amount of HNS you want to transfer next to each address. We recommend using an amount as high as possible (your balance divided by total number of empty outputs).

10. Transfer HNS to each of the empty outputs by running: `hsw-rpc sendmany {walletid} `cat {NEW_DIRECTORY}/empty-outputs.json` --api-key={API_KEY}`. 

11. Wait for the tx to be mined (~15 minutes)

# After the fix
You wallet should be fixed and importable again after the steps above. Since the account depth indices are out of order, your wallet will need more than one `rescan` in order to capture all transactions next time your import. We recommend backing up your wallet, and then use the `Deep Clean + Rescan` function to make sure your walletdb state is cleared every time.