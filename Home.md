## *Using Hardhat*


## *Overview*


Hardhat is an Ethereum development environment that provides an easy way to deploy contracts, run tests and debug Solidity code locally.

## *What you will learn*


In this tutorial, you will learn how to set up Hardhat and use it to build, test and deploy a simple smart contract.

## *What you will do*


* Set up Hardhat
* Create a simple smart contract
* Compile contract
* Test contract




## *Creating a project*


**Sample project**


To create a sample project, run npx hardhat in your project folder. You should see the following prompt:


![hardhart](https://user-images.githubusercontent.com/52127829/190066944-12ff9762-7267-4bcc-b48c-800dbbb6638d.jpeg)


## *Setting up hardhat*

Go to the terminal then write down the following code :-

```Npm install –save-dev hardhat```

![image](https://user-images.githubusercontent.com/52127829/189983165-fb8ffd8c-5cfc-4ecf-b650-64342434329b.png)


## *Compiling Contracts*

  Now in the same terminal to compile the contracts type
  
  1) Go to the contracts file by using command 
  
    cd contracts

  2) After that compile it

    npx hardhat compile

![image](https://user-images.githubusercontent.com/52127829/189983603-c9e7e48d-f31f-4a8a-8066-2a3364d0225c.png)


Check this msg on your terminal to check the completion

![image](https://user-images.githubusercontent.com/52127829/189983779-59198b4a-41fc-475e-9e1f-134893f9e887.png)

Compiled 1 solidity file successfully 


## *Test Contract*
  To test this contract we need to run this command in 


``` Npx hardhat test```

![image](https://user-images.githubusercontent.com/52127829/189984099-b522b327-b50a-4ce7-83a8-3d5e970d1aa2.png)

Now  check each and every function to be tested and passed or not.

![image](https://user-images.githubusercontent.com/52127829/189984133-9ed9e323-2dfb-4757-becb-21929a4a82ed.png)

In this case only 4 cases passed not all the cases , check the error and fix it .

![image](https://user-images.githubusercontent.com/52127829/189984182-8e098313-3055-4aef-a9b4-cac67d9b27b8.png)

**Now it's all fixed. Time to deploy it **

But before deploying it we need a wallet to store some faucet and then deploy it on testnet.


## *Setting up my XDCPay wallet*

Now we are going to create xdc wallet account
1) Go to google chrome and then download xdcpay from google chrome extension

![image](https://user-images.githubusercontent.com/52127829/189984714-ef4fe1db-54a6-4ed6-9e0f-61c829d8c296.png)


2) Then accept the terms and condition,

![image](https://user-images.githubusercontent.com/52127829/189984755-09809ecd-d509-4dc7-9bf5-d024e36add35.png)



3) Now set up a password for you wallet

![image](https://user-images.githubusercontent.com/52127829/189984809-051aba77-e18d-4a1f-b26b-0f8eb874b252.png)


4) Now get tokens in your account by using xdc faucet 
![image](https://user-images.githubusercontent.com/52127829/189984854-0e524c21-5f64-4e8b-96d1-4f0b7d048942.png)



## *Deploying*

`npx hardhat run scripts/deploy.js`

The contact will be deployed on XDC mainnet



## *Smart Contracts photos*


![image](https://user-images.githubusercontent.com/52127829/189986611-9b5ca72c-1524-4596-906b-02300c124319.png)


![image](https://user-images.githubusercontent.com/52127829/189986627-85e612b8-81e5-4202-82d5-c84ba57edb33.png)


![image](https://user-images.githubusercontent.com/52127829/189986640-8e593250-f559-45f7-8c23-96c467a78589.png)


 
## *Token.js*

![image](https://user-images.githubusercontent.com/52127829/189986649-61261fe2-da14-4ffe-996f-958f21f9d3a9.png)




