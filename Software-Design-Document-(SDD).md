                                          Mobile Assistant for Cryptocurrency Markets
                                             Berkay Çınar, Bilge Nas & Celal Şahin
               c1511013@student.cankaya.edu.tr, c1411042@student.cankaya.edu.tr, c1411056@student.cankaya.edu.tr

# Software Design Document

**Table of Contents**

1. [Introduction](#intro)

1.1. [Purpose](#prp)

1.2. [Scope](#scp)

1.3. [Glossary](#glo)

1.4. [Overview](#ovw)

1.5. [Motivation](#mot)

2. [Architecture Design](#arcd)

2.1. [Class Diagram](#cd)

2.2. [Architecture Design of Mobile Assistant](#adma)

2.2.1. [Start Menu](#start)

2.2.2. [Market List Menu](#market)

2.2.3. [Coin List Menu](#coin)

2.2.4. [Assistant Menu](#ass)

2.3. [Activity Diagram](#act)

2.4. [Work Load](#wwl)

3. [Use Case Realizations](#ucr)

3.1. [Brief Description of Block Diagram](#diagb)

3.1.1. [GUI](#ugui)

3.1.2. [Data Source](#udata)

3.1.3. [Assistant Structure](#ustrc)

3.1.4. [User](#uuser)

4. [Graphical Interface Design](#guib)

4.1. [Overview of Interface](#govw)

4.2. [Main Menu Design](#gmmenu)

4.3. [Assistant Design](#gassist)

5. [References](#ref)

#  **1. Introduction <a name="intro"></a>**

##  **1.1. Purpose <a name="prp"></a>**

The purpose of this document is to describe "Mobile Assistant for Cryptocurrency Markets" application.

The target audience is people who have interest in economy, stock markets, cryptocurrencies etc.

Our application provide assistance by showing the concurrent values of crypto coins from various digital stock markets, give insights by comparing different cryptocurrencies and visualizing their specific data and help the users by finding the most profitable exchange among cryptocurrencies and stock markets by evaluating distinct stock markets’ prices and transaction fee policies of markets.

Our environment for doing this application is mobile phones that working with Android operating system because every person has a mobile phone and it is practical to follow different stock markets and their momentary values anytime you want with the help of your phone.

This SDD also has activity diagram, UML diagram and block diagram to simplify and visualize the components of the project.

## **1.2. Scope <a name="scp"></a>**

This document is describing design of the "Mobile Assistant for Cryptocurrency Markets" Document includes all necessary information for the design of this application.

With the interest to cryptocurrencies growing day by day, more people started to ponder about how to make significant profit by trading those virtual currencies using stock market websites which are being used to buy/sell cryptocurrencies, like how people trade foreign exchange using real money. Unlike the people who knows "tricks" and methodologies to profit using those currencies, there are still a lot of people who are interested in trading, but don’t know what to do and which to learn for earning money.

This project’s aim is to assist people who have interest to track down and trade cryptocurrencies. With the help of the stock markets’ API modules, the application can correlate prices and amount of transaction fees after the user selects from multiple stock markets to show users the best chain to follow for earnings. Also, if there isn’t a possible direct exchange (a coin is not supported by market) between two cryptocurrencies in a specific market, the application can suggest a trading path which includes more than one market. 

We will use React Native to build the graphical user interface (GUI) of the applications supported by iOS and Android. React Native is a mobile application rendering framework which is written in JavaScript. React Native is based on React, a JavaScript library developed by Facebook to build user interfaces [1]. 

In the backend side, we will use NodeJS to develop necessary things such as AI algorithms and exchange chain finding. Also, with NodeJS we can pull data from various stock markets using their API modules. NodeJS is a JavaScript run-time environment which is built on Google Chrome’s V8 JavaScript engine. NodeJS is used in web programming and web applications [2].

##  **1.3. Glossary <a name="glo"></a>**

<table>
  <tr>
    <td>TERMS</td>
    <td>DEFINITONS</td>
  </tr>
  <tr>
    <td>API</td>
    <td>API is an interface that utilizes communication between two clients.</td>
  </tr>
  <tr>
    <td>Cryptocurrency
</td>
    <td>Blocks of cryptographic digital information that designed to replace normal currencies. </td>
  </tr>
  <tr>
    <td>Stock Market</td>
    <td>Stock markets are places where people can buy/sell in a collection of exchanges.</td>
  </tr>
  <tr>
    <td>Android</td>
    <td>Android is a mobile operating system which is based on a derived Linux kernel.</td>
  </tr>
  <tr>
    <td>GUI

SDD</td>
    <td>The main user interface module consists of graphical icons and indicators.
Software Design Document</td>
  </tr>
  <tr>
    <td>
React Native

JavaScript

iOS</td>
    <td>
A framework used in building user interfaces.

An interpreted programming language used mainly in web development.
Mobile operating system for Apple devices.</td>
  </tr>
</table>


Table 1 – Glossary

## **1.4. Overview <a name="ovw"></a>**

The SDD is divided into subparts with corresponding numbers. Below is their content and explanation.

Section 2 is the "Architectural Design" part that explains the architecture of the application with class diagram, activity diagram and describes use cases.

Section 3 is the "Use Case Realizations" part that contains block diagram of the application and explanation of it.

Section 4 is the "Graphical Interface Design" which describes the design of the application which the user uses.

Section 5 is the "References" that are used in the document.

## **1.5. Motivation <a name="mot"></a>**

As computer engineer students who have interest in cryptocurrencies, our aim is to develop a mobile application that tracks various markets to obtain values of different crypto coins from different crypto markets. As enthusiasts of cryptocurrency, we want to assist people with the help of this project by showing users best pathway to profit. Also, with the development of mobile applications becoming more "popular", a project which includes mobile development can make us enthusiastic about new solutions for mobile development.

# **2. Architecture Design <a name="arcd"></a>**

## **2.1. Class Diagram <a name="cd"></a>**

![image alt text](https://files.catbox.moe/yr5glg.png)

Figure 1 - Class Diagram

Figure 1 shows the class diagram of the Cryptocurrency Assistant application. GUI class represents all objects that a user interacts when using the product, thus it’s defined as to help the user to have total control through the application with ease. Coin class holds the attributes of a coin while Market class has the information of a crypto market, both are extracted within APIs of those markets. Assistant class is to find the most profitable exchange among coins and markets. Pathway class is the class which holds those exchange chains generated by the Assistant class.

## **2.2. Architecture Design of Mobile Assistant <a name="adma"></a>**

This system is a simple and powerful cryptocurrency portfolio application, in which you can track bitcoin and many altcoin market prices. Users do not have any registration process. It has an easy view to see your cryptocurrency investments on the Android platform and to have more details. Using stock markets’ API modules, we can check latest status of stock markets and currencies. We expect users to encounter a stock market list at first. Users select a market from the market list and according to this, the application gives a list under the name of the currency list. This list has an up-to-date price list that can be easily seen, and the list can be sorted according to the market value of the currency. It also includes the information section of the market they choose. Features such as current and past pricing, fee prices, volume and exchange info are available. The user has an option under the time-range name to see the performance of the currency in different time periods. In short, the system can help users determine the trend direction and see what the current market situation

### **2.2.1. Start Menu <a name="start"></a>**

Summary: This is the system which a user is greeted after starting the application. The user can see various predefined currencies’ prices and changes through a day. The user can navigate through Coins, Markets or Assistant menus in the start menu. 

Actor: User

Precondition: User is to run the application to see the menu.

Basic Sequence:

1. User shall track predefined coins’ information. User should change this coin list from the menu.

2. User shall choose the menu that he/she desired to operate through the start menu by tapping appropriate tabs in the menu.

3. User shall exit the program by pressing "back" button on his/her mobile device.

Exception: None

Post Conditions: None

Priority: Low

### **2.2.2.** **Market List Menu <a name="market"></a>**

Summary: This system is what user must use to see the cryptocurrency markets. User can scroll through a list of markets supported by the application, and user can sort markets by their attributes. If desired, the user can also select a market to learn about the selected markets’ policies such as transfer fees and supported coins by the market.

Actor: Participant

Precondition: User must enter Markets menu.

Basic Sequence:

1. User shall see a list of markets which are supported by the application.

2. User shall sort markets by their attributes by tapping filter button, then selecting sort conditions. User can see a market list sorted by appropriate conditions after using filter option.

3. User shall select a market by tapping on it to acquire information related to selected market and coins supported by it.

4. User shall go back by pressing "back" button on his/her mobile device.

Exception: None

Post Conditions: None

Priority: High

### **2.2.3.** **Coin List Menu <a name="coin"></a>**

**Summary: **This system is what user must use to see a list of crypto coins which is pulled from an API which supports most coins. User can scroll through this list and sort them by desired attributes by using filter option. User can also select a coin by tapping on it to see detailed information and supported markets for selected coin.

Actor: Participant

Precondition: User must enter Coins menu.

Priority: High

Basic Sequence:

1. User shall see a list of coins pulled from an API.

2. User shall sort coins by their attributes by tapping filter button, then selecting sort conditions. User can see a list of coins sorted by selected attributes after using the filter option.

3. User shall select a coin by tapping on it to see information such as current price, price history, volume etc. and the markets which support selected coin.

4. User can go back by pressing back button on his/her mobile device.

Exception: None

Post Conditions: None

Priority: High

### **2.2.4.** **Assistant Menu <a name="ass"></a>**

Summary: This system is what user must use to acquire pathways which are the most profitable exchange chains.

Actor: Participant

Precondition: None

Basic Sequence: 

1. User shall select an input coin or currency to be traded with other coins or currencies.

2. User shall select an output coin or currency to be traded with selected input coin.

3. User shall select one or multiple markets that he/she wants to trade in from a market list. Sorting methods also can be used in this menu.

4. User shall see a list of exchange chains generated by the application.

5. User can go back by pressing back button on his/her mobile device.

Exception: None

Post Conditions: None

Priority: High

## **2.3. Activity Diagram <a name="act"></a>**

![image alt text](https://files.catbox.moe/rvoo1i.png)

Figure 2 - Activity Diagram

Figure 2 shows the activities can be triggered by the user. After the application is executed, the user shall have three different activities, which are opening markets menu, opening coins menu and opening assistant menu to choose from the start menu.

If the user selects to enter market list, he/she shall be greeted by a list of cryptocurrency markets which is in a database that holds supported markets by the application. If user wants to sort these items, he/she uses filter option with various attributes to sort by, and the list shall be sorted by selections. User can tap on a stock market to select. If so, then user shall see details and tradable coins for the selected market and follow prices of cryptocurrencies in this market. 

If the user wants to see coin list, he/she shall be greeted by a list of various cryptocurrencies which is generated from several stock market’s API modules to pull data about the cryptocurrencies these markets support. If user wants to sort coins, he/she uses filter option to select attributes. Then, user shall be granted with a list of coins sorted by these attributes. User can tap on a coin to learn more information about it. If so, then user shall be granted with a list of supported markets and price information with price history.

If the user selects to find profitable exchange chains, he/she shall be greeted by an assistant menu. In this menu, user shall select an input and an output currency that he/she wants to exchange and shall select the markets that user wants to operate on. Then, user shall be granted with a list of possible exchange paths which are most profitable in selected attributes.
## **2.4. Work Load <a name="wwl">**

![image alt text](https://files.catbox.moe/pzv87p.png)

Table 2 - Gantt Chart of Work Plan

As seen in the Gantt chart, there is a process in which all members are responsible (Table 1). In this process, the issues related to our project will be investigated. When developing a project, the division of labour and working iteratively are very important to prevent problems in a short time. For best result, we decided to distribute the workload equally to all members of the project.

<table>
  <tr>
    <td>Work Package</td>
    <td>Brief Description</td>
    <td>Assignee(s)</td>
  </tr>
  <tr>
    <td>Project Proposal Form</td>
    <td>To submit a project proposal to get the project from the advisor.</td>
    <td>TEAM</td>
  </tr>
  <tr>
    <td>Project Selection Form/GitHub</td>
    <td>After the advisor accepts the project proposal, a formalization document is given to the project. Similar projects and applications in our project are searched and a GitHub page is created.</td>
    <td>TEAM</td>
  </tr>
  <tr>
    <td>Project Work Plan</td>
    <td>Shows all topics and flow of the project.</td>
    <td>TEAM</td>
  </tr>
  <tr>
    <td>Literature Review</td>
    <td>Identifying, reading and comparing articles related to the project.</td>
    <td>TEAM</td>
  </tr>
  <tr>
    <td>Software Requirements Specification</td>
    <td>Determination, research and documentation of what the project will do.</td>
    <td>TEAM</td>
  </tr>
  <tr>
    <td>Project Webpage</td>
    <td>Designing, writing and publishing a Project Web Page.</td>
    <td>TEAM</td>
  </tr>
  <tr>
    <td>Software Design Description</td>
    <td>Specifying and documenting how to perform the required actions in the Software Requirement Specification.</td>
    <td>TEAM</td>
  </tr>
  <tr>
    <td>Project Report</td>
    <td>Collecting the researches and works that have been prepared so far in a single document.</td>
    <td>TEAM</td>
  </tr>
  <tr>
    <td>Presentation</td>
    <td>Design and preparation of the presentation</td>
    <td>TEAM</td>
  </tr>
</table>

Table 3 - Gantt Chart of Work Plan Glossary

# **3. Use Case Realizations <a name="ucr"></a>**

![image alt text](https://files.catbox.moe/ylhmrr.png)

Figure 3 – Block Diagram

## **3.1. Brief Description of Block Diagram <a name="diagb"></a>**

Components of the Mobile Assistant for Cryptocurrency Markets are denoted in the figure 3. There are four main components of the system. These main components have sub-components of their own.

### **3.1.1.** **GUI <a name="ugui"></a>**

Model of the GUI is necessary for actors to interact within the system’s functions. There are four sub-components for GUI which are Main Menu, Market List, Coin List and Assistant. Main menu is the initial page of the system, popular cryptocurrencies such as Bitcoin, Litecoin will be shown here with their momentary values. In Main Menu, user can select for markets section to see a list of markets, can select for coin list to see a list of coins and user can select assistant. In Market List, user will see a list of stock markets. User can choose a stock market by tapping desired market to see information about market which can be market capitalization, volume, transaction fee and prices of the crypto coins available to that market etc. In Coin List, user will see a list of crypto coins. User can choose a crypto coin by tapping desired coin to see detailed information about that coin which can be market capitalization, price, volume etc. In Assistant, user will see a section that requires input and output coin and user will see a list of markets with corresponding checkboxes to them. After user selects input and output coin, again user checks the desired checkboxes of stock markets and taps "Show" button to see the most profitable Exchange route.

### **3.1.2.** **Data Source <a name="udata"></a>**

Data source module consists the data that pulled with the help of APIs. These data can be whether stock markets information or information about specific crypto coin. Also, their submodule objects are the contents of the data which can be market capitalization for example.

### **3.1.3.** **Assistant Structure <a name="ustrc"></a>**

Assistant Structure module consists the functions necessary for calculating the most profitable pathway. It gets input and output coin and desired markets chosen by user and then shows user the best route to profit. Primary algorithmic of the assistant as follows: Program takes input and output coins as inputs. Then, these coins' current prices get pulled from selected markets' API modules. After that, an AI algorithm calculates the most profitable chains by comparing these coins' price information and fee prices of desired markets. Finally, the program outputs the chains which are the most profitable ones (least expensive ones, perhaps) detected by the algorithm.

### **3.1.4. User <a name="uuser"></a>**

User module is the abilities that user can do within the system. User can interact with the system by tapping what he/she desires. After these interactions, user gets the information from the system.

# **4. Graphical Interface Design <a name="guib"></a>**

In this project, we will use React Native to build the graphical user interface (GUI) of the applications supported by iOS and Android.

## **4.1. Overview of Interface <a name="govw"></a>**

User enters to the system by tapping the application’s icon. After the entrance, main menu will be introduced to the user with two sections. Coins and Markets divided to two for simplicity. Also, participant can select market or coin to see specified details. Lastly, application has an Assistant section which is described below.

## **4.2. Main Menu Design <a name="gmmenu"></a>**

User can select between coins and markets section to see various coins and markets which is supported by the application. By default, popular coins will be displayed here with their concurrent prices and percentage change. There will be a search engine to find the specific coin or market by entering from keyboard. Also, in the search engine, if no letter is entered, all coins and markets will be displayed. User can select coin from there and add it to the coin list on the main menu if he/she wants. Example images are below.

![image alt text](https://files.catbox.moe/ia9qoo.png) 
 
Figure 4 – Main Menu Screen Image 1  
                            
![image alt text](https://files.catbox.moe/74lj9m.png)   
                                 
Figure 5 – Main Menu Screen Image 2

If specific coin is selected by user, its detailed information will be displayed to the user which are coin’s current price, volume, lowest and highest values within the last 24 hours. There is an option which user can choose any of the given time interval to see its value at that time. Lastly, markets that supporting that coin will be displayed there. Example image is below.

![image alt text](https://files.catbox.moe/95qoyc.png)

Figure 6 – Coin Detailed Information Image

## **4.3. Assistant Design <a name="gassist"></a>**

If user entered to the Assistant, application ask participant to enter input and output currency and a list of markets will be shown which are supported by the system with the corresponding checkboxes to them. After user enters input and output currency, user selects desired markets by checking the checkboxes. After the selections, participant taps the "Find Possible Chains" button to see possible paths to profit. Example images are below.

![image alt text](https://files.catbox.moe/eef5i7.png)

Figure 7 – Assistant Screen Image
                                       
![image alt text](https://files.catbox.moe/eof41c.png) 
                        
Figure 8 – Assistant Page After Calculations Image

# **5. References <a name="ref"></a>**

[1] What is React Native?, O’Reilly (online) https://www.oreilly.com/library/view/learning-react-native/9781491929049/ch01.html

(accessed at 12.12.2018)

[2] NodeJS, TutorialsPoint (online), https://www.tutorialspoint.com/nodejs/index.htm (accessed at 12.12.2018)
