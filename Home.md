## Blockchain based Solar Energy Grid

### Design of the Smart Contract
Aspects of the Smart Contract that will feature in version 0.1

**Grid Owner:**
- For each kWh sold by the grid owner to be sold, he/she will issue a sale (transaction in ether)
- This sale/transaction will allocate the grid owner with some **_ether_** based on the kWh spot rate calculated by the Smart Contract.
- The rate (market rate) will vary by the amount of total energy produced (supply) and the bid (demand). [Basic market economics](http://www.investopedia.com/university/economics/economics3.asp) of supply and demand.

**Smart Contract**
- The contract will calculate this spot rate based on market demand (number of users on the platform) and supply (kWh produced by the grid owner).
- The contract will determine and allocate both the energy credits and the payment.

**Consumer**
- A consumer will purchase some kWh at the spot rate.
- The spot rate would vary based on market economics of supply and demand. 

