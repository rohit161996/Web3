# Web 3 Introduction
## Scope in the Web3 Domain
- Wallets (Backpack, Phantom and Metamask)
- Exchanges (Binance)
- Gambling Websites(Stake)

## Repositories to keep an Eye on during Cohort
- [By Harkirat Singh Gambling website](https://github.com/code100x/stake)
- [By Chaitanya, Tiplink](https://github.com/code100x/tiplink).

## Why Blockchain?
- The motivation to build block chain came in 2008.
- There was no concept  of Blockchain, Tokens, Bitcoin and Etherium before 2008.
- In 2008, the crypto researchers were highly motivated to build the Bitcoin.
- Currencies will bloat in few years, currency is only a few years old previously barter system was used.
- Previously gold was used to trade.

## What happens if the government prints a lot of currency to make everyone rich?
- People will have a lot of money to spend, prices will go up, the money will keep rotating in the market.
- This will result in Inflation.
- If the money which everyone has is doubled, then the price of everything will also be doubled.
- If someone has a lot of inflated gold it can be sold out for a very cheaper price.
- The government controls who to bail out and whom not to bail out.

### Inflated Currency
- Government has been `printing` currencies `left right and center`.
- This leads to `increasing inflation`, price of `everything goes up`.
- Holding on to cash is a losers bet in the long run. Holding on to any asset (Gold, Stock, real estate) is better compared to currencies like USD, INR.
<img src="images/image.png" width=700px>

### Fractional reserve Banking
- Banks work on the `Fractional reserve Banking`.
- They don't have your money.
- They lend out most of it.
- If there is a bank run (everyone goes to the bank to withdraw their money), banks won't be able to pay everyone.

<img src="images/image-1.png" width=700px>

- Silicon valley collapsed in 2022, Most Y Combinator companies had their funds in SVB. 

- They were bailed out because govt. did'nt want the financial system to collapse, but if not, we would’ve seen a lot of startups die.

- SVB was bailed out for $50 billion from the tax payer's money.

- The govt. has the power to decide whom to bail out from gambling, people did'nt trust the currencies after this.

- This is the reason we wanted `Block Chain`, to get a new currency.

### Bailouts
- The 2008 Financial crisis was triggered by a financial instrument called mortgage-backed securities. 

- Even though the banks at Wall Street were at fault, the government ended up bailing them out using Taxpayer money.

<img src="images/image-2.png" width=700px>

- 💡A great movie to look at is Big Short. 

<img src="images/image-3.png" width=700px>

### INR Depreciation (even worse in countries like Japan)
1. USD
- If someone is earning in Dollars($), it does not mean the money is increasing in Rupee(Rs) equally, it means that the currency is also decreasing its value.

<img src="images/image-4.png" width=700px>

2. JPY

<img src="images/image-5.png" width=700px>

- Currencies are not backed by assets anymore, previously it was backed by the gold reserve which is not the case anymore.

- Now the government can print the currency anytime it wants.

<img src="images/image-6.png" width=700px>

## How you cannot create your own Currency?
- Right now the currencies can only be issued by the central governments. You can't create your own `Rohit Coin` and ask user to use it.

- Even if we create the currency no one will use it because of the following reasons:
  1. Rohit can print any number of coins and make himself richer.
  2. Rohit becomes the central mint and verification authority for the coin.
  3. No one would (or should) trust me.

<img src="images/image-7.png" width=700px>

## How to create a new Currency?
- We can create a new currency with the help of the Bitcoin.
- This is the best use of bitcoin till date.

## Intro to hashing
<img src="images/image-8.png" width=700px>

- Hashing is a process in which the `input data(of any size)` is transformed into a `fixed size string of characters`.

- Hash functions have several important properties:
  1. `Deterministic`: The same input will always produce the same output.
  
  2. `Fast computation`: The hash value can be quickly computed for any given data.
  
  3. `Pre-image resistance`: It should be computationally infeasible to reverse the hash function (i.e., find the original input given its hash output).
  
  4. `Small changes in input produce large changes in output`: Even a tiny change in the input should drastically change the hash output.
  
  5. `Collision resistance`: It should be computationally infeasible to find two different inputs that produce the same hash output.

### Is this a hashing algorithm?
- What if I try “hashing” a string by increasing each alphabet’s value by one? Do you think this follows all the rules we’ve written above?
- No, it will not be considered as hashing, there is a `big difference` in the `encryption-decryption` and `hashing`.

<img src="images/image-9.png" width=700px>

### SHA-256
- Let's try out a famous hash function, SHA-256 here-
- [SHA 256 Tool](https://emn178.github.io/online-tools/sha256.html)

<img src="images/image-10.png" width=700px>

### Node.js code for generating SHA-256
```js
  const crypto = require('crypto');

  const input = "100xdevs";
  const hash = crypto.createHash('sha256').update(input).digest('hex');

  console.log(hash)
```

<img src="images/image-11.png" width=700px>

### How to run the Node.js code online?
- To execute the Node.js code online use the online compiler `Replit.com`.
- The above code can be run on the `Replit` platform.

## Intro to Proof of Work
### Assignment #1
- What if I ask you the following question :-
  - Give me an input string that outputs a `SHA-256` hash that starts with `00000`. How will you do it?
  - `HINT:` You will have to brute force until you find a value that starts with `00000`.
```js
  /* Crypto Library will be required */
  const crypto = require('crypto');

  /* Function to find the input string that produces a hash starting with '00000' */
  function findHashWithPrefix(prefix){
    /* counter variable to check the hashing value */
    let input = 0;
    while(true){
      let inputStr = input.toString();
      let hash = crypto.createHash('sha256').update(inputStr).digest('hex');
      if(hash.startWith(prefix)){
        return{
          input : inputStr,
          hash : hash
        }
      }
      input++;
    }
  }


  const result = findHashWithPrefix('00000');
  console.log(`Input: ${result.input}`)
  console.log(`Hash: ${result.hash}`)

```

<img src="images/image-12.png" width=700px>



### Assignment #2
- What if I ask you that the `input string` should start with `100xdevs`? How would the code change?
- We want to calculate the `nonce` which is mentioned in the image given below.

<img src="images/image-13.png" width=700px>

```js
  const crypto = require('crypto');

  function findHashWithPrefix(prefix){
    let input = 0;
    while(true){
      /* Change the input string in the compute */
      let inputStr = "100xdevs" + input.toString();
      let hash = crypto.createHash(256).update(inputStr).digest('hex');
      if(hash.startWith(prefix)){
        return {
          input : inputStr,
          hash : hash
        }
      }
      input++;
    }
  }


  const result = findHashWithPrefix('00000');
  console.log(`Input : ${result.input}`);
  console.log(`Hash : ${result.hash}`);
```

### Assignment #3
- What if I ask you to `find` a nonce for the following input -
```text
  harkirat => Raman | Rs 100
  Ram => Ankit | Rs 10
```

```js
  const crypto = require('crypto');

  function findHashWithInput(prefix){
    let input = 0;
    while(true){
      let inputStr = `harkirat => Raman | Rs 100
                      Ram => Ankit | Rs 10` + input.toString();
      let hash = crypto.createHash('SHA-256').update(inputStr).digest('hex');
      if(hash.startWith(prefix)){
        return {
          input : input,
          hash : hash
        }
      }
      input++;
    }
  }

  const result = findHashWithInput('00000');
  console.log(`Input: ${result.input}`)
  console.log(`Hash: ${result.hash}`)
```

<img src="images/image-14.png" width=700px>

### Assignment #4
- Lets explore [Blockchain Demo](https://andersbrownworth.com/blockchain/)

<img src="images/image-23.png" width=700px>

- In **Blockchain**:
1. There is a transaction data in string, which is hashed with the `Block Number + Nonce + Data + Hash Value of the previous Block` :
    ```text
      harkirat => Raman | Rs 100
      Ram => Ankit | Rs 10
    ```
  
2. This string is given to a block to find a `Nonce`, which should start with the couple of 0s:
    ```text
      Nonce = 123123123
    ```
    
3. This computation to find the string with the number of 0s is called `Mining`.

4. If we change a single node in a block chain all the blocks change, which is what is the DLDR of block chain.

## Intro to Bitcoin
Bitcoin white paper was released in 2008 - [Reference to Bitcoin Paper](https://bitcoin.org/bitcoin.pdf)

### 1. Introduction
<img src="images/image-15.png" width=700px>

<img src="images/image-16.png" width=700px>

### 2. Transactions
<img src="images/image-21.png" width=700px>

<img src="images/image-22.png" width=700px>

### 3. Timestamp server
<img src="images/image-20.png" width=700px>

### 4. Proof of work
<img src="images/image-19.png" width=700px>

### 5. Network
<img src="images/image-18.png" width=700px>

### 6. Incentive
<img src="images/image-17.png" width=700px>
