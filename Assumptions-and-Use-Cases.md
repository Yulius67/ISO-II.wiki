# Assumptions

Besides the general assumptions provided to us in Moodle, we have made other assumptions related to various aspects of the project, like staff, or implementation assumptions. These are:

* **A.1:** The team is formed of 4 skilled people.
* **A.2:** [Rates](https://github.com/Yulius67/ISO-II/blob/master/Images/rates.png) 
* **A.3:** 40h / week
* **A.4:** The project begins at 9.11.2017
* **A.5:** Client/Server architecture
* **A.6:** Application can be used both on mobile and desktop versions.
* **A.7:** The same account is used in all devices.
* **A.8:** Mobile version has the features that the desktop versions has.
* **A.9:** 2 Types of user: Regular User and Premium User. Out of those, there is a System Administrator. 
* **A.10:** Administrator does not need to login for access.
* **A.11:** Missing to do (salary table)
* **A.12:** Distributed NoSQL Database (for both desktop and mobile versions): Apache Cassandra
* **A.13:** We will map one Functional Requirement into one Use Case
* **A.14:** Supported payment methods are credit card (VISA, MasterCard, etc) and PayPal.

# Use Cases

We have mapped one functional requirement into one use case. They are divided into Use Cases for the server and Use Cases for the Client.

### Server Use Cases:

* **SFR.01 - UC.01:** addSong()
* **SFR.02 - UC.02:** updateLibrary()
* **SFR.03 - UC.03:** deleteLibrary()
* **SFR.04 - UC.04:** search()
* **SFR.05 - UC.05:** createUser()
* **SFR.06 - UC.06:** managePurchase()
* **SFR.07 - UC.07:** deleteUser()
* **SFR.08 - UC.08:** messageUser()

### Client Use Cases:

* **CFR.1 - UC.1:** createAccount(): description
* **CFR.2 - UC.2:** buyProduct()
* **CFR.3 - UC.3:** playMusic()
* **CFR.4 - UC.4:** updatePlaylist()

### Use case diagrams
![Client Use Cases](https://github.com/Yulius67/ISO-II/blob/master/Images/client_uc.png)
![Server Use Cases](https://github.com/Yulius67/ISO-II/blob/master/Images/server_uc.png)


