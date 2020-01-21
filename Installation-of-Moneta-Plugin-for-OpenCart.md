## Introduction
This manual is for the installation, configuration and the use of the payment module for Opencart 3.x and Moneta Payments. Before installing ensure you have the required details for setup. You will need:

* OpenCart version 3.x

* Moneta payment plugin for OpenCart

* OpenCart administrator login details.

* Moneta Payments Merchant ID / password

## Installation
1.	Download the extension zip file: moneta.ocmod.zip **N.B. ensure the name of the zip file is correct.**
2.	Log into the OpenCart’s back office, Navigate to Extensions > Installer . Then click on the Upload button to choose the zip file, when finished the Moneta plugin will appear under Install History, see the screenshot:
![image](https://user-images.githubusercontent.com/20408449/72735363-97b9f800-3b93-11ea-92db-82a980a84c75.png)

## Configuration
1. Next go to Extensions > Extensions , Choose Payments as the extension type.
![image](https://user-images.githubusercontent.com/20408449/72735465-c6d06980-3b93-11ea-9174-838188724124.png)

2. Scroll down to the Moneta settings , click on the Install button,  then click on Edit button, you will see the configuration page here: 
![image](https://user-images.githubusercontent.com/20408449/72735540-ebc4dc80-3b93-11ea-9c3f-28cd8f37bf53.png)

## Capture
For authorized transactions you can create capture directly to IPG back office from OpenCart. To do this open an order and choose the Moneta tab button under Order History field,  you will see the Capture button shown like the screenshot below:
![image](https://user-images.githubusercontent.com/20408449/72738368-52002e00-3b99-11ea-96f2-1d45593c5ebf.png)

## Void
For authorized transactions you can void directly to IPG back office from OpenCart. To do this open an order and choose the Moneta tab button under Order History field,  you will see the Void button shown like the screenshot below:
![image](https://user-images.githubusercontent.com/20408449/72738446-7eb44580-3b99-11ea-9618-65f08b47ecf4.png)

## Refunds
For paid transactions you can create refunds and send them automatically to IPG back office from OpenCart. To do this open an order and choose the Moneta tab button under Order History field,  you will see the Refund button shown like the screenshot below:
![image](https://user-images.githubusercontent.com/20408449/72738525-ab685d00-3b99-11ea-9024-a2db18abb743.png)

## Security
1.	Do I need to use SSL/TLS on my payment pages?

Yes, for a couple of reasons:
* It's more secure. In particular, it significantly reduces your risk of being exposed to a man-in-the-middle attack.
* Users correctly feel more comfortable sharing their payment information on pages visibly served over HTTPS. Your conversion rate is likely to be higher if your pages are served over SSL/TLS, too.
2.	What if I don't want to set up SSL/TLS yet?
* You can test your page--but not live transactions--before installing your SSL/TLS certificate. You don't need to enable HTTPS until you're ready to go live.
* To test live transactions without your own SSL/TLS certificate, you could host your site with a provider that provides a secure subdomain.
