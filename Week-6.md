# Deliveries

Processing deliveries have been finalised. 

## Selecting Deliveries
![Selecting Deliveries](https://cdn.discordapp.com/attachments/515582831603220503/553160935846445057/unknown.png)

## Viewing Deliveries
![Viewing Deliveries](https://media.discordapp.net/attachments/515582831603220503/553161024132349953/unknown.png?width=491&height=470)

## Email sent to area manager/warehouse manager
![Email sent to area manager/warehouse manager](https://cdn.discordapp.com/attachments/515582831603220503/553161128990212096/unknown.png)

Large deliveries were also tested. A delivery of 3000 was tested and seems to be running fine both on the app and the database.

# Transactions and restocking lists

The ability to create random, large transactions (200+ an hour) and the restocking list for those transactions has been added.

Like with orders, this is formatted as JSON. 

![JSON Example](https://cdn.discordapp.com/attachments/515582831603220503/553161584927834133/unknown.png)

# Next week

Fully implement processing restocking lists through the app. This will include a system that recommends alternative products if a certain product is not available.

If I have time, I will also try to implement the system that creates orders based on the transactions of the day and other factors. 

