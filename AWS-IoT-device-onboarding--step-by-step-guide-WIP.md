# 1	Single Device Provisioning Architecture
For an automated way of onboarding devices we have developed an onboarding system which allows the devices to do the bear minimum to register themselves. This improves security, by giving the devices very limited permissions to the AWS services.   

For the purpose of fast testing we provide an example of all the parts of the AWS Device Provisioning. These Include:
1.	Simple Serial Number Registrator to DynamoDB.
2.	Lambda Server Script for Checking incoming registrations and finishing them.
3.	Our AWS IoT Device Provisioning program for usage with the UIC.

An overview of the system can be seen in the following sequence diagram:


2	Serial Number Registrator

This is a simple program example to be implemented with other systems that already scan device Serial Numbers so they can be registered in a Database for secure device Onboarding. We send 2 strings to the database: Serial Number and Timestamp. Time stamp will be used to check if device is registered in an allowed time frame which can be defined in the Lambda function (we currently use 10min).

2.1	Creating A DynamoDB Table

For the registrator to be able to send data to our DynamoDB we use a special User with its Credentials. To create this special user please follow these steps:

1.	First we create a DynamoDB table where we will store our serial numbers. Go to DynamoDB panel.
2.	Press “Create Table”
3.	Enter Table Name (We use “DeviceSerialNumbers”) and put “SerialNr” as primary key.
4.	Leave everything default and press create table.
5.	Wait until the table is created and once it is, save the tables` ARN code in the properties somewhere for later. It looks like this:
 

