# Bob + Ledger

Ledger hardware wallets are physical devices that can store private keys for various wallets.  
With version 0.8.0, Bob Wallet adds support for Ledger devices.

@pinheadmz has a detailed walk-through of using Ledger devices with all features of Bob:  
[Ledger hardware wallet integration into Bob Wallet for Handshake](https://www.youtube.com/watch?v=CJCCE7enL2E)

# Table of Contents
- [Requirements](#requirements)
- [Install the Handshake app](#install-the-handshake-app)
- [Create Ledger wallet](#create-ledger-wallet)
- [Approve transactions](#approve-transactions)
  * [Participate in auctions](#participate-in-auctions)
  * [Send HNS to an address](#send-hns-to-an-address)
- [Support](#support)

# Requirements

- A [Ledger hardware wallet](https://shop.ledger.com/pages/hardware-wallets-comparison) (Nano S or Nano X)
- [Ledger Live](https://www.ledger.com/ledger-live/download) installed and set up
- Latest device [firmware](https://support.ledgerwallet.com/hc/en-us/articles/360002731113-Update-Ledger-Nano-S-firmware)
- Latest Bob Wallet [release](https://github.com/kyokan/bob-wallet/releases) (0.8.0 or newer)

# Install the Handshake app

> Until the latest version of the Handshake app is publicly released, enable developer mode before installing the app:  
[https://gist.github.com/pinheadmz/500df1a882399fd5c41543739c95d13e](https://gist.github.com/pinheadmz/500df1a882399fd5c41543739c95d13e)

In Ledger Live, open **Manager** and search for the Handshake app and install it.

[[https://user-images.githubusercontent.com/5113343/125634536-222615d5-259a-4ae9-bc3c-722badbdc619.png|width=400px]]

To confirm that the app is installed, open the app on the device and the display should read **Application is ready**.

![app-is-ready](https://user-images.githubusercontent.com/5113343/125634853-5613acc3-ae1d-4036-a7f6-7566a7c962fe.png)

# Create Ledger wallet

In the account selection page, click on **Create new wallet** and then **Connect Ledger**.  
Like a normal wallet, give it a name and set a password to reach the **Connect your Ledger** page.

[[https://user-images.githubusercontent.com/5113343/125635084-695f7c49-aa74-4bc1-952d-9112f9e9a701.png|height=400px]]
[[https://user-images.githubusercontent.com/5113343/125635095-80c276b8-7873-4ab4-a097-1619d9083ed6.png|height=400px]]

Connect the Ledger device to the computer with a USB cable and open the Handshake app on it.

In Bob, click on **Connect to Ledger** to create the wallet.

If the device is already set up with another Bob Wallet instance (say another computer),  
then re-scan the wallet with `Settings -> Wallet -> Rescan Wallet`.  
Since this is a new wallet, the balance is zero:

[[https://user-images.githubusercontent.com/5113343/125635424-d4daf3b1-b573-44f2-ab8c-788103fcad88.png|width=600px]]

# Approve transactions

## Participate in auctions

Opening auctions, bidding, revealing and all actions are performed like a regular wallet.  
The only difference is instead of unlocking the wallet with a passphrase, a pop-up asks to connect with the Ledger device:

[[https://user-images.githubusercontent.com/5113343/125635665-41b20d5a-fcb5-4b83-b1bf-b7d2d7f5c06c.png|width=600px]]

Click **Connect** and pick up the Ledger device. It will show the transaction details including the name, action (covenant), and fees.  
Use the buttons to move between pages.

Make sure the details match up with the action that you are performing, the name in question, and value.  
If everything looks good, select **Accept**, else **Reject** it.

![legder-screen-1](https://user-images.githubusercontent.com/5113343/125636142-ce5a626f-7ae3-47ae-8b61-365e2d39bf16.png)
![ledger-screen-2](https://user-images.githubusercontent.com/5113343/125636250-311eeb14-0aa7-4d5b-b5bd-849256e7575c.png)
![ledger-screen-3](https://user-images.githubusercontent.com/5113343/125636501-26c54573-03d5-41f7-9d76-45a9797a0ada.png)
![ledger-screen-4](https://user-images.githubusercontent.com/5113343/125636567-8a842ddb-3aab-42c8-9004-783fbdf847e8.png)
![ledger-screen-5](https://user-images.githubusercontent.com/5113343/125636578-986bd637-1f55-439b-aea4-6fddec4bf4dd.png)
![ledger-screen-6](https://user-images.githubusercontent.com/5113343/125636597-e03acbd3-e8f5-4dd5-98a7-f3498839ed10.png)

Once the outputs and fees are accepted, the action is complete and Bob says:

[[https://user-images.githubusercontent.com/5113343/125636797-0adb6ae6-fb9b-4edb-91c9-aa92ff13ad64.png|width=600px]]

Similarly, while placing bids,

[[https://user-images.githubusercontent.com/5113343/125636906-bac06eb9-1aa3-4fa0-99c0-b795a143aa0e.png|width=600px]]

Verify that the value displayed on the device matches the **Total Lockup** shown in Bob.

![ledger-screen-7](https://user-images.githubusercontent.com/5113343/125637011-b979ed13-ca2f-40b0-ad7c-1b81cad36eef.png)
![ledger-screen-8](https://user-images.githubusercontent.com/5113343/125637024-6904eb83-a0a5-4a51-b1cb-8c23a59dce22.png)

When revealing, the value is the true bid value:

![ledger-screen-9](https://user-images.githubusercontent.com/5113343/125637044-97bd2307-cc24-4257-8ba6-4475897338ef.png)

Registers, redeems, and transfers have similar flows with the same pop-up.

## Send HNS to an address

When sending HNS to an external wallet, the same Ledger Connect popup appears.

[[https://user-images.githubusercontent.com/5113343/125637330-da895c7f-e10a-4687-967f-1661827570b2.png|width=600px]]

Make sure that the value and fees match with what is displayed in Bob.

![ledger-screen-10](https://user-images.githubusercontent.com/5113343/125637457-4f189248-b16a-4a0f-8076-0969271d55c1.png)
![ledger-screen-11](https://user-images.githubusercontent.com/5113343/125637476-a0bcfef8-a8bf-45ea-98fc-4faeaeba6f96.png)
![ledger-screen-12](https://user-images.githubusercontent.com/5113343/125637483-9145f3f4-5697-4bc0-aa10-05dfdaa4c8e2.png)
![ledger-screen-13](https://user-images.githubusercontent.com/5113343/125637507-769f62e5-52e4-4dd3-8b97-6606c1e511d6.png)
![ledger-screen-14](https://user-images.githubusercontent.com/5113343/125637529-ac30a9b6-7265-4708-a411-5f2d02eaf7b4.png)

![ledger-screen-15](https://user-images.githubusercontent.com/5113343/125637860-b44091fa-8364-4e8b-95cc-9f64007914fb.png)
![ledger-screen-16](https://user-images.githubusercontent.com/5113343/125637888-8e21746f-c544-4663-bf2b-f892edc2e9f4.png)

Once the outputs and fees are accepted, the transaction is sent and Bob says:

[[https://user-images.githubusercontent.com/5113343/125637901-6b20276d-de65-4a6f-bad1-803c30be5ea1.png|width=400px]]

# Support

For reporting problems, please [file a new issue](https://github.com/kyokan/bob-wallet/issues/new/choose). For any queries or help, feel free to join and ask on [Discord](https://discord.gg/qtpmPCgrCB) or in the [Telegram](https://t.me/bobwallet) group.