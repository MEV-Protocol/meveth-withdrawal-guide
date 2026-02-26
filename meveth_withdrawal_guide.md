# How to Withdraw mevETH from Etherscan

Since we are winding down the mevETH service, you will need to withdraw your mevETH directly through the Etherscan contract interface. Please follow the instructions below carefully.

## 1. Check Your Balance

First, you need to find out exactly how much mevETH you have.

1. Open the [Read Contract page on Etherscan](https://etherscan.io/address/0x24ae2da0f361aa4be46b48eb19c91e02c5e4f27e#readContract).
2. Scroll down and click to expand the **9. balanceOf** section.
3. Input your wallet address in the field.
4. Click the **Query** button to get the amount.
   *(Note: This amount is in Wei, which is a very large number you will need for the next step).*

![balanceOf screenshot](./balanceOf.png)

## 2. Submit Your Withdrawal Request

Now that you know your exact balance in Wei, you can submit a withdrawal request.

1. Navigate to the [Write Contract page on Etherscan](https://etherscan.io/address/0x24ae2da0f361aa4be46b48eb19c91e02c5e4f27e#writeContract).
2. Click the **Connect to Web3** button (with the red dot) at the top of the contract section and connect your wallet (e.g., MetaMask). Once connected, the dot will turn green.
3. Scroll down and expand the **29. withdrawQueue** section.
4. Fill in the required fields:
   * **assets**: Paste the exact amount you copied from step 1 (your balance in Wei).
   * **receiver**: Input your wallet address.
   * **owner**: Input your wallet address again.
5. Click **Write** and confirm the transaction in your wallet.

![withdrawQueue screenshot](./withdrawQueue.png)

## 3. Wait for Processing

Wait until the protocol processes the withdrawal queue. This usually takes about a week.
