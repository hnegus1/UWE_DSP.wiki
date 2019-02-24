# Week 4
This week, efforts will be spent on the store logic part of the project.

_A new NFC reader has been ordered that can be given a unique serial number. This should arrive this week._

## Sunday 24th 
Some progress was made setting up the planned REST service. The objective of setting up this service is to allow a mobile application to gain access to the Django database. The app will be able to update stock values from restocking lists and deliveries as well as retrieve delivery and restocking lists.

Currently, you are able to GET orders from the Django database. Like with most REST services, it sends it in a JSON format. 

![Json Formatted GET request](https://cdn.discordapp.com/attachments/515582831603220503/549342535701626885/unknown.png)

Work has also begun on the mobile app itself. This will be developed using [flutter](flutter.io). So far, the app is fairly basic. It gets a set delivery report from the Django database and displays it in a nice looking format. You can also scan for products and the product will be recognised. 

![Phone App](https://media.discordapp.net/attachments/515582831603220503/549344305081483266/Screenshot_20190224-213746.png?width=263&height=468)

_Using a phone's barcode scanner is not the ideal setup, but barcode scanners cost money!_

Next time, I will add the ability to actually modify the delivery list by removing the scanned items from the database. 