#AWS IoT device onboarding Step-By-Step Guide
## Contents
* 1	Single Device Provisioning Architecture	

* 2	Prerequisites	

* 3	Serial Number Registrator	
* 3.1	Creating A DynamoDB Table	
* 3.2	Serial Number Registrator User	
* 3.2.1	Creating AWS IAM Policy for the Registrator	
* 3.2.2	Creating a User for the Serial Number Registrator	
* 3.3	Compiling and Running Serial Number Registrator	

* 4	Lambda Registration Check	
* 4.1	Creating a Lambda function and a Role	
* 4.1.1	Creating a policy for the Role	
* 4.1.2	Creating a Role for the function	
* 4.1.3	Creating a Lambda function for the onboarding	

* 4.2	Enable Registry Events	
* 4.3	Create Lambda Trigger	
* 4.4	Create Thing Groups for the Lambda function	
* 4.5	Install AWS Extension for Visual Studio	
* 4.6	Upload Lambda function	

* 5	Device Onboarding Program	
* 5.1	A preliminary Onboarding User And Policy	
* 5.1.1	Creating a policy for the Onboarding user	
* 5.1.2	Creating a User for the Onboarding	
* 5.2	Add a Policy For Onboarded Devices in AWS IoT Core
* 5.3	Compiling and running Device Onboarding	


# 1	Single Device Provisioning Architecture
For an automated way of onboarding devices we have developed an onboarding system which allows the devices to do the bear minimum to register themselves. This improves security, by giving the devices very limited permissions to the AWS services. The rest of Device Onboarding is done by a Lambda function. 

For the purpose of fast testing we provide an example of all the parts for the AWS Device Provisioning. These Include:
1.	Simple serial number registrator program to register device serial numbers to a table on DynamoDB.
2.	Lambda Server Script for Checking incoming registrations and finishing them.
3.	AWS IoT Device Provisioning program for usage with the UIC.

An overview of the system can be seen in the following sequence diagram:
![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image1.png)



# 2	Prerequisites 
We assume an AWS user with rights to do anything is going to be used for the services on AWS, since we need a User who has the permission to create other users with custom policies, which gives the ability to create an user with all the permission for all the AWS services.
Narrowing down the exact needed permissions became very extensive work, especially when some AWS pages would not open without the permissions and would not tell which ones are needed exactly. 


This guide was made using Windows 10 on 11.02.2019. Other programs that have been used should be mentioned in the guide.


# 3	Serial Number Registrator


This is a simple program example to be implemented with other systems that already scan device Serial Numbers so they can be registered in a Database for secure device Onboarding. We send 2 strings to the database: Serial Number and Timestamp. Time stamp will be used to check if device is registered in an allowed time frame which can be defined in the Lambda function (we currently use 10min).

## 3.1	Creating A DynamoDB Table

For the registrator to be able to send data to our DynamoDB we use a special User with its Credentials. To create this special user please follow these steps:

1.	First we create a DynamoDB table where we will store our serial numbers. Go to DynamoDB panel (E.g. https://eu-central-1.console.aws.amazon.com/dynamodb/home ).
2.	Press “Create Table”
3.	Enter Table Name (We use “DeviceSerialNumbers”) and put “SerialNr” as primary key. 
4.	Leave everything default and press create table.
5.	Wait until the table is created and once it is, save the tables` ARN code in the properties somewhere for later. It looks like this:
![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image2.png)
Amazon Resource Name (ARN) : arn:aws:dynamodb:eu-central-1:<AccountSpecificID>:table/DeviceSerialNumbers

 

## 3.2	Serial Number Registrator User
Is a user used for registering serial numbers in our Dynamo DB.

### 3.2.1	Creating AWS IAM Policy for the Registrator
First we create a user Policy that will be used in the creation of the user itself.


1.	Go to IAM (Identity and Access Management) panel on AWS.
2.	Select “Policies” on the left.
3.	Now press on the “Create Policy” Button:  
![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image3.png)
4.	Select JSON and paste in the Following text into the text editor:
------------------------ 

{    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": "dynamodb:PutItem",
            "Resource": "arn:aws:dynamodb:eu-central-1:<AccountSpecificID>:table/DeviceSerialNumbers"      }]}

--------------------------------------- 

For the resource ARN please put your Table ARN.

5.	Press Review Policy.
6.	Enter a name for the policy. 
This policy should be used with a Serial Number Registrator program, to put Serial Numbers in the dynamo data base. (we use the name : „SerialNumberRegistratorPolicy“). Once filled out, press „Create Policy“.

### 3.2.2	Creating a User for the Serial Number Registrator


1.	Next step is creating a User for the Registrator. Press on Users on the left in the AWS IAM Panel.
2.	Press Add User.
3.	Type in the user name. We use “SerialNumberRegistrator” for our example.
4.	Select “Programmatic access“ for the Access Type. It should look something like this:
![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image4.png)  
5.	Press “Next:Permissions”
6.	Select “Attach existing policies directly”, now search and select for the policy we created for the Registrator program. (Tip: You can filter out for “Customer managed“ policies to have a shorter list.)  
![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image5.png)
7.	Press “Next:Tags”
8.	Press “Next:Review”
9.	Press “Next:Create User”
IMPORTANT: Download the .csv file or save the „Access key ID“ and “Secret access key“ somewhere for later. ( Same Secret access key is never showed again on the AWS IAM panel, so you`ll need to create a new ID and Key pair if you forget to save it now.)  
![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image6.png)

## 3.3	Compiling and Running Serial Number Registrator

1.	Open the UIC Project in Visual Studio.
2.	Find “SerialNumberRegistrator” in AWS/Onboarding. Right click on it and select “Build”:  
![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image7.png)
3.	This will open a notepad editor where you will have to enter your Access Id and secret key:
![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image8.png)  
Enter them, save the file and close it.

Note: Rebuilding this project will delete these credentials. To change that go to : SerialNumberRegistrator→Properties→Build Events→ Post-build event command line.

4.	Right Click on SerialNumberRegistrator again and Select “Open Folder in File Explorer”…  
![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image9.png)
5.	Go to \bin\Debug and start “SerialNumberRegistrator_Example.exe”
6.	Now enter a serial Number and it will be sent and saved in our DynamoDB table.  
![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image10.png)
7.	You can check if it is really working by going to dynamo db (https://eu-central-1.console.aws.amazon.com/dynamodb/) →Tables→DeviceSerialNumbers→Items tab
![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image11.png)
 

# 4	Lambda Registration Check
The Lambda service will be checking our incoming Device Registration and finishing it by attaching the necessary Policies to the Device in the IoT Core Things Registry.

## 4.1	Creating a Lambda function and a Role
A Lambda function will be used to finish the onboarding process. We create a function and attach a newly created role to it, so that the onboarding manager can upload the function later.

### 4.1.1	Creating a policy for the Role
1.	Go to IAM (Identity and Access Management) panel on AWS.
2.	Select “Policies” on the left.
3.	Now press on the “Create Policy” Button:  

4.	Select JSON and paste in the Following text into the text editor:


{    "Version": "2012-10-17",
    "Statement": [
        {   "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "iot:AttachPolicy",
                "iot:AttachThingPrincipal",
                "iot:AddThingToThingGroup"
            ],            "Resource": "*"
        },        {
            "Sid": "VisualEditor1",
            "Effect": "Allow",
            "Action": [
                "dynamodb:PutItem",
                "dynamodb:GetItem"
            ],
            "Resource": "arn:aws:dynamodb:eu-central-1:<AccountSpecificID>:table/DeviceSerialNumbers"
        }   
 ]}



5.	Change the “Resource” ARN for the Dynamodb table according to yours. (This can be found in the Table Overview in the AWS Dynamo Panel.)
6.	Press Review Policy.
7.	Enter a name for the policy.  We use “uic_onboarding_lambda_role”
8.	Press “Create Policy”



### 4.1.2	Creating a Role for the function
Firstly we create a Role that will be attached in the function creation process.

9.	Go to AWS IAM service panel → Roles and press “Create Role”
 ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image12.png)
10.	On the “Create Role” Page select “Lambda” and press “Next:Permission”
 ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image13.png)

11.	Find and select previously created policy for the role. Than press “Next: Tags”.
![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image14.png) 

12.	Add Tags if necessary and press “Next: Review”
13.	Enter a role name (we use “uic_onboarding_lambda_role”) and press “Create Role”

### 4.1.3	Creating a Lambda function for the onboarding
Finally, we create a Lambda function for the onboarding.

1.	Go to Lambda service panel and press on function
![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image15.png)
2.	Press “Create Function”
3.	Select “Author From Scratch”
4.	Enter a name for the function. (We use “uic_onboarding_check_and_finish”).
5.	Select “.NET Core 2.1 (C#/PowerShell)” for the Runtime.
6.	For Role choose “Choose an existing role” and for Existing role select the role we created earlier.  (We used “uic_onboarding_lambda_role”).
 ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image16.png)
7.	Press “Create function”
8.	Function is created. It will be managed later, you can close the page.



## 4.2	Enable Registry Events
AWS Documentation about Registry events: https://docs.aws.amazon.com/iot/latest/developerguide/registry-events.html


1.	Go to AWS IoT Core
2.	Go to “Settings” on the bottom Left corner of the panel.
3.	Find “Event-based messages” and press “Edit”
4.	Select “Thing: created, updated, deleted”.
5.	Press Save.

 ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image18.png)



Alternatively, it can be done through AWS CLI:

You can download it from here: https://aws.amazon.com/cli/

Follow the steps on the site for installing. Once installed log in with the nr1. and enable Thing events in the registry with Nr.2.

1.	aws configure
2.	aws iot update-event-configurations --cli-input-json '{ \"eventConfigurations\": { \"THING\": { \"Enabled\":true   }}}'



## 4.3		Create Lambda Trigger
1.	Got to AWS IoT Act screen
![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image19.png)
2.	Press Create.
3.	Give the rule a Name, we use “LambdaRegistration”.
4.	Press “Add action” and select “Send a message to a Lambda function”.  
![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image20.png)
5.	Now press “Select” and select the function that has been created for this purpose. It should Look something like this:  
![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image21.png)
6.	Press “Add action”. It should bring us back to “Create a rule” screen.
7.	In the Rule query statement enter: SELECT * FROM "$aws/events/thing/+/created". 
![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image22.png)
This will make our rule react whenever a new device in the IoT Core registry is created and an AWS event is sent to the stream. 
 ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image23.png)
8.	Press “Create Rule”

## 4.4	Create Thing Groups for the Lambda function
1.	Go to AWS IoT Core
2.	Go to Things Group Panel. 
 ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image23.png)
3.	Press On “Create”  
 ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image24.png)
4.	Select “Create Thing Group”
5.	Give the name “OnboardedDevices“
6.	Press “Create thing group”.
7.	Now create another new group in the same way with the name “OnboardingFailed“.
Important: if you name the groups differently, it will have to be changed in the lambda function accordingly!

## 4.5	Install AWS Extension for Visual Studio

1.	Now open Our “UIC” project with “Visual Studio 2017”. Go to “Tools → Extensions and Updates…” 
  ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image25.png)
2.	Select “Online” on the left, and enter “AWS” in the Search box on the right. Press download for “AWS Toolkit for Visual Studio 2017”.  
 ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image26.png)
3.	Reopen “Visual Studio 2017” with our project to finish installing our new toolkit. (this will open an installation program, allow OS to finish it.)

## 4.6	Upload Lambda function
1.	Once you have the project open once again, find and right click on  “ Lambda_registration_finishing”. Select “Publish to AWS Lambda…” 
 ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image27.png)
2.	Select or Add a Account profile that has the permissions to publish to aws lambda.  
 ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image28.png)
3.	Select the correct Region, our created Lambda Function (We used “LambdaRegistrationFunction”) and Press “Upload” 
 ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image29.png)

# 5	Device Onboarding Program
UIC has a separate program that should be run to register the device (onboard) and download necessary files from AWS IoT. It should be run with User Credentials that a created just for this purpose which will be deleted once the Onboarding is done. The credentials can be reused for many devices onboarding, but must not be distrubuted with the device for security reasons.

## 5.1	A preliminary Onboarding User And Policy
We use a preliminary User for onboarding with very limited permissions for the initial Devices communication with AWS in the Onboarding process. After the onboarding is done, this is replaced by the unique device Certificate and private Key pair. 

### 5.1.1	Creating a policy for the Onboarding user
1.	We go to AWS IAM Panel and select “Policies”.
2.	Press “Create policy”  
 ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image30.png)
3.	Select Json and copy paste the following text instead of existing one: 

{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "",
            "Effect": "Allow",
            "Action": "iot:CreateThing",
            "Resource": "arn:aws:iot:*:*:thing/*"
        },
        {
            "Sid": "VisualEditor1",
            "Effect": "Allow",
            "Action": "iot:CreateKeysAndCertificate",
            "Resource": "*"
        }
    ]
}
4.	Press “Review Policy”  
 ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image31.png)
5.	Add a Name. We use “OnboardingUserPolicy”
6.	Press Create Policy

### 5.1.2	Creating a User for the Onboarding
1.	Press “Add User” in the AWS IAM “Users” Panel.
  ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image32.png)
2.	Give user name. We use “OnboardingUser”.
3.	Select “Programmatic access” for Access type and press “Next: Permissions”.  
 ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image33.png)
4.	Select “Attach existing Policies directly”. 
5.	Filter Policies for Cusomer managed  
 ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image34.png)
6.	Select our created Policy in the previous step. We used “OnboardingPolicy” as a name. Then press Next: Tags.  
 ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image35.png)
7.	On the “Add tags” screen, press “Next: Review”
8.	On the “Review” screen, review our User and press “Create User”  
 ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image36.png)
9.	On the next screen you will be given the ”Access key ID” and “Secret access key” save them for later use in step 3, or download the .csv file. This is the only time you can save the “Secret access key”. Forget to do that, you will have to go back to Users panel and make a new ID and Key pair.
10.	Once you securely stored your ID and key pair, press “close”.



## 5.2	Add a Policy For Onboarded Devices in AWS IoT Core
We need to add a Policy that will be attached to a Devices during Onboarding.

1.	Go to AWS IoT Core Service Panel
2.	Open on the right side Panel:
Secure→ Policies
3.	 Press “Create” on the right side:
 ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image37.png)
 

4.	Enter a name : “OnboardedDevice” for the Policy. If you use a different Name or Policy, you will have to change it accordingly in the Lambda Function.
5.	Press on “Advanced mode”
6.	Now instead of existing text please enter the following:

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "iot:Connect",
      "Resource": "arn:aws:iot:eu-central-1:<AccuntSpecificID>:client/OnboardedDevice*"
    },
    {
      "Effect": "Allow",
      "Action": "iot:Publish",
      "Resource": "arn:aws:iot:eu-central-1:<AccuntSpecificID>:topic/myProject/push"
    },
    {
      "Effect": "Allow",
      "Action": "iot:Subscribe",
      "Resource": "arn:aws:iot:eu-central-1:<AccuntSpecificID>:topicfilter/myProject/init"
    },
    {
      "Effect": "Allow",
      "Action": "iot:Subscribe",
      "Resource": "arn:aws:iot:eu-central-1:<AccuntSpecificID>:topicfilter/myProject/back"
    }
  ]
}	

Note: This Policy is tailored to our current UIC CA tests and the topics could be different for you. Please make sure the policy enables the onboarded devices to communicate with the necessary resources of your specific needs. Use this policy as an example only. More documentation about iot policies can be found here:

https://docs.aws.amazon.com/iot/latest/developerguide/iot-policies.html

7.	Press “Create”. And we are done with this step.

## 5.3	Compiling and running Device Onboarding
1.	Open and find “UIC.Communication.AWS.Onboarding.Device”. Right click on it.  
 ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image38.png)
2.	Press “Build”.
3.	This will open a notepad where you have to enter the Onboarding User Credentials. Make sure the name in [ ] fits the name you have used for the user.  
 ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image39.png)
a.	If you want to use a different User name for the onboarding you have to change it accordingly also in the “App.config” file for the Device Project.
  ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image40.png)
4.	Save and close the notpad after you enter your codes.
5.	Once again right click on  “UIC.Communication.AWS.Onboarding.Device” and select “open Folder in File Explorer”.
 ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image41.png)

6.	Go to bin/Debug/ and open “UIC.AWS.Onboarding.Device.Exe.config”
 
 ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image42.png)

7.	The “DeviceSerialNumber” has to be already registered in the dynamo db table, for the onboarding to be successful. 

 ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image43.png)
Note: If the serial number is not in the Database, or it has been used already for onboarding, the Onboarding will still finish successfully, but the device will have not usable certificates.
 

8.	Run “UIC.AWS.Onboarding.Device.exe”. 

Note: credentials file will be deleted after the onboarding is done!

9.	Device has sent its information and downloaded the Certificate and Key for communication with AWS IoT.
10.	Certificate and Key are saved in the Files folder.  

 ![](https://github.com/sgetuic/AWS_CA/raw/AWS_Onboarding2/readme_images/Onboarding_wiki/image44.png)
