                                          Mobile Assistant for Cryptocurrency Markets
                                             Berkay Çınar, Bilge Nas & Celal Şahin
               c1511013@student.cankaya.edu.tr, c1411042@student.cankaya.edu.tr, c1411056@student.cankaya.edu.tr

# **Literature Review for Mobile Assistant for Cryptocurrency Markets**

### **Abstract**

The goal of our project is to develop a mobile application to assist users to track about their favourite crypto coins. To do so, this application suggests best coins to invest in by giving the user details (prices, fees etc.) about crypto coins fetched from various cryptocurrency markets. In this paper, we’ve found information about crypto coins and crypto coin trading. Also, in the development side, APIs and artificial intelligence algorithms used in general market applications are reviewed. This review is finalized with information about similar mobile market applications.

## **1. Introduction**

Since blockchain technology evolved, people started to realize that crypto coins can be very profitable, and a ton of crypto coins are entered the scene of trading markets. As a result, more people started to invest in various crypto coins like Bitcoin, Ethereum, Ripple etc. This huge interest in crypto coins brought different markets for crypto coins. Since mobile applications got popular, people use mobile applications for nearly everything because of their practicality. As the scene of crypto coin trading gains more population, software companies discovered that there is a need of easy-to-use mobile applications for crypto coins, to compare prices and track detailed information from different cryptocurrency markets and developed different applications with features such as price comparing and tracking past prices of a crypto coins.

While people who are interested in economics can analyse values in graphs and numbers, others still search for "invest opportunities" that they can rely on to profit. In our project, the main feature is to analyse different crypto coin market data and assist the investors to find the best investment route which is the most profitable one among crypto coin markets for trading cryptocurrencies. This paper has information about crypto coins in general, how cryptocurrency markets introduced, cryptocurrency exchange(trading) and previous works about how artificial intelligence used for analysing stock prices in real money exchange markets.

## **2. Blockchain**

In 2008, Blockchain was invented by Satoshi Nakamoto. It created to serve as the public transaction ledger of the cryptocurrency bitcoin. [1] The design of Bitcoin has inspired other applications. In addition, blockchains which are readable by the public are used by cryptocurrencies.

The validity of the coins of each crypto currency is provided by a blockchain. A blockchain is a continuously growing list of records called blocks. Blocks are secured by using a cryptography and blockchain. [1] Each block usually contains a hash pointer as a link to the previous block, timestamp, and process data. Once saved, the data in any block cannot be changed retrospectively. Blockchains are safe with design.

## **3. Cryptocurrency**

The cryptocurrency or crypto currency is designed to work as a medium of exchange that uses cryptography to secure financial transactions, control the creation of additional units, and verify the transfer of assets. Cryptocurrency is a digital entity. [2] Cryptocurrencies are alternative of currency and digital currency. It is also a subset of the virtual currency. Cryptocurrencies use decentralized control. The centralized digital currency and central banking systems are separated from cryptocurrency in this aspect.

### **3.1 Types of cryptocurrency**

Every cryptocurrency's decentralized control works through the blockchain. In 2009, Bitcoin, created and it was the first decentralized cryptocurrency. Then, many other cryptocurrencies were created. They are often referred to as altcoins. [2]

Decentralized cryptocurrencies such as Bitcoin and other altcoins [3] have affected the people’s attention and interest. Many people would call this the rise of technological revolution, and the "wave of the future" [4]. Emerging altcoins like Ethereum and Counterparty expand Bitcoin by offering useful programming language for writing smart contracts. They are user-defined programs that defines rules governing transactions, and that are enforced by a network of peers.

### **3.1.1 Altcoin**

Altcoin has various but similar definitions. Stephanie Yang from the Wall Street Journal described altcoins as "alternative digital currencies". [5] Also, Paul Vigna from the Wall Street Journal described altcoins as alternative versions of bitcoin. [5] Aaron Hankins of MarketWatch defined to any cryptocurrencies other than bitcoins as altcoins. [5]

As of 19 August 2018, the number of cryptocurrencies existing over 1600 and it is increasing. [4] We've become able to create a new crypto currency at any time. [2] With market capitalization, Bitcoin is now the largest block chain network, then Ethereum, Bitcoin Cash, Ripple, Litecoin and EOS. [6]

### **3.1.2 Bitcoin**

In 2009, Bitcoin was offered as open source software. In general, it is considered first distributed cryptocurrency. Since the Bitcoin, more than 4,000 altcoins have been created. When Satoshi Nakamoto mobilized the Bitcoin block chain for the first time, he was simultaneously bringing two radical concepts, and they had not been untested before. Bitcoin, a decentralized peer-to-peer online currency. He gathered public attention in terms of both the political aspects of a currency that was not a central bank and extreme up and down volatility in price. [7] 

Bitcoin is a decentralized currency that uses peer-to-peer technology to collectively perform all functions such as currency issuance, validation, and transaction processing by the network. Bitcoins are digitally generated by complex algorithms of powerful computers and by a mining process.

### **3.1.3 Ethereum**

Ethereum blockchain shows similarity with Bitcoin blockchain. While many Bitcoins and Ethereum are examples of cryptocurrency, there are subtle differences about what they can be used for and how they work. Ethereum is a public, blockchain based, open source distributed computing platform and smart contract functionality. [4]

### **3.1.4 Litecoin**

Litecoin is different from Bitcoin. The Litecoin Network goals to execute a block every 2.5 minutes. This number is 10 in Bitcoin. Developers think that this give Litecoin has a faster transaction confirmation. [8]

Litecoin use the Scrypt algorithm, FPGA and ASIC devices produced for mining Litecoin are more expensive and more complex to produce than for Bitcoin using SHA-256. [9]

## **4. Cryptocurrency Mining**

Cryptocurrency mining or cryptography. Cryptocurrency mining is a process in which transactions for various forms of cryptocurrency are verified and the blockchain is added to the digital ledger. Cryptocurrency mining, Bitcoin mining or altcoin mining has increased both as an activity and topic in the last few years. A cryptocurrency miner is responsible for ensuring the reliability of information and updating the block chain with the process. The mining process itself involves competing with other cryptomes to solve complex mathematical problems with cryptographic hash functions associated with a block that contains transaction data.

## **5. Cryptocurrency Wallet**

A crypto currency wallet can be used to receive or spend the crypto currency and stores it in the public and private "keys" or "addresses". It is possible to write with a private key in the public ledger if we want to spend the associated cryptocurrency effectively. It is possible to send currency to others' wallets with the public key. [10]

A cryptocurrency wallet is a software program that interacts with various blockchains, so users can watch their balances, send money and do other things. If you want to use a Bitcoin or other cryptocurrency, you need to get a digital wallet. All these are the records of the processes stored in the blockchain.

Coins are transferred to your wallet's address when a person sends you bitcoin or another digital currency. To spend this money and open funds, private key stored in wallet must then match the public address to which the currency is assigned. If the public and private keys match, the balance in your digital wallet increases. In addition, the senders will be reduced accordingly. There is no real exchange of real money. [10] The operation is a transaction record in the block chain, which is expressed by the change in the balance in your wallet with cryptocurrency.

## **6. Cryptocurrency Markets**

With the emerge of the crypto coins like Bitcoin, new type of currency has been entered to the market. More than 500 cryptocurrencies are traded in several markets. Most popular one among them is Bitcoin and it has the largest market cap above all cryptocurrencies. According to the stats at year 2015, Bitcoin’s value is $291 per unit and has a market cap of $4.05 billion. Bitcoin is followed by some other coins like Ethereum and Ripple. For the other cryptocurrencies which they called "altcoins", had a market cap about $619 million (2015). In recent years, altcoins are gaining value quickly, more than Bitcoin itself. At year 2013, Bitcoin had a market cap about $1.2 billion. At that time, Bitcoin was covered all the cryptocurrency market by 95%, with the help of blockchain and data mining, new altcoins started to show up and market cap percentage of Bitcoin started to decrease. [11]

A coin called Auroracoin is introduced. This cryptocurrency is a technically modified version of Litecoin and it is official crypto coin of Iceland. Auroracoin had reached market cap of 500 million USD at some point. [12]

Various cryptocurrencies are entered the market, and this arises a competition between crypto coins. Crypto coins are not only a currency, it is also having a financial aspect. According to the article "Competition in the Currency Markets" cryptocurrencies involve roles in market with multiple effects. [13,14]

One of the effects is called reinforcement effect. This means that, if specific cryptocurrency is becoming famous, then more investors will have faith in it. This results that, that specific cryptocurrency is gaining more reputation among other cryptocurrencies. Another effect is called substitution effect. Investors invest in other cryptocurrencies because people fear the volatility of a popular crypto coin like Bitcoin. [13,14]

By the date 05 November 2018, according to the coinmarketcap.com, Bitcoin has the most market capitalization among other cryptocurrencies with percentage of 31.01%. Below there is a figure.

![image alt text](https://lh4.googleusercontent.com/9SCPoCBe08SyF7wK-rRVmUWQmnzqKaavWs7Qxvaav_wHeLUl7QT7cB_WQKp7C-kzKOta_yEw4Pj4LdOUgGJjPFx7-Xmt-K3PgW1_=w1920-h980)

*Figure 1 – Volume of Bitcoin from coinmarketcap.com (05.11.2018)*

## **7. Cryptocurrency Exchange**

There is a huge cryptocurrency exchange called Cryptsy opened on May 20, 2013 and closed in January 2016. Over 230,000 users had registered to this exchange. At the last recorded day in Cryptsy, its trading volume was 106,950 USD, which have an accolade of tenth biggest cryptocurrency exchange in trade volume. At that time, Cryptsy had 541 trading pairs i.e. Bitcoin, Ripple, Litecoin. These stats make Cryptsy the third greatest exchange according to its size in the market. Cryptsy become famous as more and more different altcoins are available for the trade. [12]

At early stage, there is a consideration about the trading of cryptocurrencies like Bitcoin directed to speculative trading. [16,17] Speculative trading movements like investing without any rational ideas has a crucial aspect of digital currency exchanges. Volatility of the market drives people to trade speculatively. [15]

The importance of decent currency exchange is crucial for cryptocurrency trading among digital currencies. The exchange market of digital currencies has grown fast over time. It is understandable that, this growth is not yet to end. Mt. Gox was one of the popular exchange until mid-2013. At that time, FBI closed an account belongs to Mt. Gox which includes about $2.9 million. This operation drained the exchange, which means that, it is now difficult to access by U.S customers. In February 2014, Mt. Gox has a security breach and there was a big loss of Bitcoins. At late 2013, the biggest Bitcoin exchange is BTC China with 35% of all the trades. For trades between USD and BTC, in early 2014, there were three big exchanges: BTC-e, Bitstamp and Bitfinex. BTC-e is the first one and has a volume about %25. Bitstamp is only trades BTC/USD and has a volume about 50% in the currency pair. Bitfinex is a later exchange and has a 25% of the exchange market. [14]

Bitcoin’s value can be considered as its exchange rate comparing to other digital currencies. Most users of Bitcoin do not interest in data mining. They are buying Bitcoins from other users with their "local currencies". Exchange across different exchanges has its own ecology. This trading results in connecting Bitcoin and real economy. [15]

After the accident at Mt. Gox, many altcoins appeared out of nowhere. This results in more and more cryptocurrency exchanges entered in the market. The competition between cryptocurrencies is getting bigger and bigger as well as currency exchanges got much more bitter. Different from USD, only global currency is Chinese Yuan in the cryptocurrency exchange market. There are two major cryptocurrency exchanges between BTC/CNY, BTCChina and OKCoin. BTCChina works only with Chinese Yuan while OKCoin allows both Chinese Yuan and USD. Also, BTC/EUR exchange is considered as well. However, Euro does not have a role as big as USD and CNY but, there is still has a remarkable percentage of trade. The biggest exchange which allows Euro as a currency is Kraken. Kraken has a volume about 3.3%. [13]

![image alt text](https://lh6.googleusercontent.com/OYH6Y3iy3rndAqBTCOp6yiMkV2K81HEF7pL6IwtEZxa0Qf6zJJnfiY0V6l1Eo20ZQgT1ehLvkO7gMHCx7sNsPOrOwM6v0n1pqhGk=w1920-h980-rw)

*Figure 2 – Most popular cryptocurrency markets from cryptocoincharts.info (05.11.2018)*

The price of same cryptocurrency can differ in different exchanges. This results in some trading opportunities between exchanges. There are some tests for these opportunities, which monitors potential trades concerning USD/BTC and compare the exchange rate between USD and BTC on different exchanges i.e. Bitstamp, BTC-e. After these tests, whole data shows that trades across exchanges are more profitable than trades within exchange. [13,14]

## **8. Using AI Algorithms to Foresee Changes in Trading**

There are a lot of researches about using artificial intelligence algorithms in terms of forecasting changes of a stock price. Most of the researches have indicated that using ANNs (artificial neural networks) are unable to detect prior patterns, primarily because of that changes in stock prices don’t have meaningful patterns. Besides the complexity of alterations in stock prices, also there are strong chance that the obtained data can have huge noise which complicates the process of determining appropriate patterns. [18]

### **8.1 Algorithms Used for Guessing Stock Market Prices**

In first studies about using artificial intelligence algorithms, Kimoto et al. have intended to predict the most profitable time for selling or buying a stock with help of the modular neural networking. These neural networks are supposed to be able to understand the relationship between patterns in economical indexes and operations done prior to buying and selling. [19]

Artificial neural networks are based on human brain structure. Neurons in brain work as a transmitter – they take signals as input and fire signals as output. This indicates that neurons’ outputs will be based on inputs they’ve taken. [20] Recurrent neural network is a model that consists of three different layers named as input layer, hidden layer and output layer. Input layer takes observed data whereas hidden layer scales the input data and fires the output layer the scaled data. Finally, output layer divides the data by their likeliness and clusters them. [21]

Later, Hassan and Nath developed a new approach using a finite state machine named as Hidden Markov Model to analyse stock prices of some airline companies. The reason behind their choice using Hidden Markov Model is told by them as this model is good at continuous data flow and strong in terms of foreseeing similar patterns. They used a stock’s highest and lowest value with daily opening and closing values as inputs to predict the next day’s closing price. [22]

Kim and Han proposed a hybrid model of genetic algorithms and artificial neural networks to detect patterns in stock prices. Their approach suggests that combining genetic algorithms with ANN can help to find patterns in a noise prone dataset such as stock prices. The reasoning behind that is ANNs are not well-fit to process datasets with huge noise besides being swift while classifying the data. Using generic algorithms help ANNs for processing of these data in a good way since genetic algorithms can discrete big amounts of continuous data, which is a weakness of ANN algorithms. [18]

## **9. Previous Work Done About Market Mobile Apps**

While smart mobile device technology is evolving, they are also getting a strong place in people’s lives day by day. Being so, using these devices’ advancing computational power to create powerful tools for almost everything is inevitable.

In earlier days, Kargupta et al. [23] studied about creating a mobile application called MobiMine to monitor stock markets for PDAs (Personal Data Assistants) which is one of the earlier versions of smart mobile devices. Their purpose is to keep data relevant to stocks, manage portfolios, and monitor specified stock markets. Besides Kargupta et. al. had no intentions to predict a stock’s price, they still utilized some data computing algorithms such as clustering and Bayesian networks for promised features above.

Later, with introduction of cryptocurrencies, mobile applications for cryptocurrencies are also introduced. One of the featured mobile application is called Blockfolio. Blockfolio [24] is a cryptocurrency portfolio application that utilizes mainly coin trading. By using this application, users can track more than 80 cryptocurrencies, and read latest information about them. Also, it utilizes order books using APIs from several coin markets to give user an insight. It also visualizes the data with graphs for easier tracking and comparing to help users analyse their profit and loss.  Being a cryptocurrency tracking application, users can also track several global currencies such as USD, EUR and so on. Like MobiMine, this application is also yet to assist users about what to buy or sell.

## **10. Conclusion**

After the introduction of Blockchain technology, more cryptocurrencies are developed, and people started to realize that they can trade crypto coins like they used to (still) trade foreign real money exchanges and stocks. This idea brought cryptocurrency markets to life. By the time going, the number of these markets is increased. Since every market has different pricing for different coins, people are looking ways to trade their cryptocurrency with maximum profit. There are studies regarding finding a pattern of stock values in the stock market. Besides these studies, finding appropriate crypto coins to trade, along with utilizing cryptocurrency markets’ policies (since they differ in terms of pricing and service fees) to find the most profitable trade can help investors to act regarding acquired information.    

## **References**

[1] Nakamoto, S. (2008). Bitcoin: A peer-to-peer electronic cash system.

[2] Chohan, U. W. (2017). Cryptocurrencies: A Brief Thematic Review.

[3] Clark, J., Ryan, P., Wallach, D., Brenner, M., & Rohloff, K. (2016). Financial Cryptography and Data Security-FC 2016 International Workshops, BITCOIN, VOTING, and WAHC.

[4] Delmolino, K., Arnett, M., Kosba, A., Miller, A., & Shi, E. (2016, February). Step by step towards creating a safe smart contract: Lessons and insights from a cryptocurrency lab. In International Conference on Financial Cryptography and Data Security (pp. 79-94). Springer, Berlin, Heidelberg.

[5] Ciaian, P., & Rajcaniova, M. (2018). Virtual relationships: Short-and long-run evidence from BitCoin and altcoin markets. Journal of International Financial Markets, Institutions and Money, 52, 173-195.

[6] Schueffel, P. (2017). The Concise Fintech Compendium. School of Management Fribourg/Switzerland.

[7] Buterin, V. (2014). A next-generation smart contract and decentralized application platform. white paper.

[8] Percival, C. (2009). Stronger key derivation via sequential memory-hard functions. Self-published, 1-16.

[9] Ahamad, S., Nair, M., & Varghese, B. (2013, May). A survey on crypto currencies. In 4th International Conference on Advances in Computer Science, AETACS (pp. 42-48). Citeseer.

 [10] Liu, Y., Li, R., Liu, X., Wang, J., Zhang, L., Tang, C., & Kang, H. (2017, October). An efficient method to enhance Bitcoin wallet security. In *Anti-counterfeiting, Security, and Identification (ASID), 2017 11th IEEE International Conference on* (pp. 26-29). IEEE. 11

[11] White, L. H. (2015). The market for cryptocurrencies. *Cato J.*, *35*, 383.

[12] Krafft, P. M., Della Penna, N., & Pentland, A. S. (2018, April). An experimental study of cryptocurrency market dynamics. In *Proceedings of the 2018 CHI Conference on Human Factors in Computing Systems* (p. 605). ACM.

[13] Zhao, Y. (2015). Cryptocurrency Brings New Battles into the Currency Market. *Future Internet (FI) and Innovative Internet Technologies and Mobile Communications (IITM)*, *91*.

[14] Gandal, N., & Halaburda, H. (2014). Competition in the cryptocurrency market.

[15] Li, X., & Wang, C. A. (2017). The technology and economic determinants of cryptocurrency exchange rates: The case of Bitcoin. *Decision Support Systems*, *95*, 49-60.

[16] Vitale, P. (2000). Speculative noise trading and manipulation in the foreign exchange market. *Journal of International Money and Finance*, *19*(5), 689-712.

[17] Bouoiyour, J., & Selmi, R. (2015). What does Bitcoin look like?. *Annals of Economics & Finance*, *16*(2).

[18] Kim, K. J., & Han, I. (2000). Genetic algorithms approach to feature discretization in artificial neural networks for the prediction of stock price index. *Expert systems with Applications*, *19*(2), 125-132.

[19] Kimoto, T., Asakawa, K., Yoda, M., & Takeoka, M. (1990, June). Stock market prediction system with modular neural networks. In *Neural Networks, 1990., 1990 IJCNN International Joint Conference on* (pp. 1-6). IEEE.

[20] Drew, P. J., & Monson, J. R. (2000). Artificial neural networks. *Surgery*, *127*(1), 3-11.

[21] Dover, K. (2017). Pattern Recognition in Stock Data.

[22] Hassan, M. R., & Nath, B. (2005, September). Stock market forecasting using hidden Markov model: a new approach. In *Intelligent Systems Design and Applications, 2005. ISDA'05. Proceedings. 5th International Conference on* (pp. 192-196). IEEE.

[23] Kargupta, H., Park, B. H., Pittie, S., Liu, L., Kushraj, D., & Sarkar, K. (2002). MobiMine: Monitoring the stock market from a PDA. *ACM SIGKDD Explorations Newsletter*, *3*(2), 37-46.

[24] Blockfolio Website | [https://blockfolio.com/#/value](https://blockfolio.com/#/value) (accessed at 05.11.2018)

