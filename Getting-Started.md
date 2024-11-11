# Getting Started and launch the project

## 1. Setting up AWS Credentials

### a. Register an account

Go to https://signin.aws.amazon.com/signup?request_type=register, the website page looks like this:

![image](https://github.com/user-attachments/assets/b996df12-bcd2-49dd-9b8f-1ea5e14f3a8b)

Enter your root user email address, and your AWS account name. Click "Verify email address".

Look at your email. There should be an email containing the verification code:

![image](https://github.com/user-attachments/assets/92ecf027-4d5b-467c-9d8b-309a33a6510b)

Enter the verification code and click "Verify".

![image](https://github.com/user-attachments/assets/db7a8b18-0e16-41d9-a0d4-2f7292065f63)

After you verify your email, amazon should take you to "Console Home". If it doesn't you can manually sign in.

The "Console Home" page looks like this:

![image](https://github.com/user-attachments/assets/405de1a0-24c1-4a92-9932-698857526746)

The root user is not secure enough because it has too many privileges than necessary. For that reason, we will create a sub-user for our facial recognition.



Click on IAM. If your console home doesn't list out IAM, use the search bar to search for IAM.

![image](https://github.com/user-attachments/assets/a26a8575-8f40-405a-8603-2d9b8ebbed5f)

You will arrive at the dashboard. On the left panel, click "Users".

![image](https://github.com/user-attachments/assets/2ecba9fb-cb4b-489b-86ea-b30cf8aa6b5e)

In the Users board, click "Create User".

![image](https://github.com/user-attachments/assets/28123870-aeca-425f-85a4-ba8bde89c343)

1. Give the User a name
2. Click "Next"



Amazon suggests that it's best practice to setup a group and attach permissions to a group instead. In out application, we only use the user as a medium to send images to amazon, and it's very likely that we only have that one user. We can directly attach policies to that user.

![image-20241108151112485](C:\Users\hln12\AppData\Roaming\Typora\typora-user-images\image-20241108151112485.png)

1. Select Attach policies directly
2. On "Permissions policies" search bar, type "Rekognition"
3. Select "AmazonRekognitionFullAccess" and click "Next".



On "Review and create" page, simply click "Create user".

![image](https://github.com/user-attachments/assets/f3f33d81-935b-4d58-9bb2-148cb808da35)

You should have a notification saying that the user is created successfully.

![image](https://github.com/user-attachments/assets/f5a50c82-3b7c-427a-a029-773320a807e9)

### b. Get Access Credentials

Click on the username of the user you just created.

![image](https://github.com/user-attachments/assets/225254d3-62ab-4749-b6e0-4f3f0f0095fb)

Click "Security credentials".

![image](https://github.com/user-attachments/assets/dead6a66-3df4-4e75-b8c3-d1adf68d7202)

Scroll down, you will find "Access Keys".

![image](https://github.com/user-attachments/assets/90d4fcb2-2104-474a-99f0-fb354033d9f8)

The user and the credentials we create are very likely stored in back-end server and are not frequently accessed by other people. We will create a long-term access key here. Simply click "Create access key".

For use case, choose "Application running outside AWS". Click "Next".

![image](https://github.com/user-attachments/assets/e2aa6c7c-6fca-4ebf-8e51-8cce8dd01ded)

Type a proper description tag name. Click "Create access key".

![image](https://github.com/user-attachments/assets/9516275e-8298-4e8e-9c7e-d843f1325e8c)

You will see your Access key below. Copy "Access key" and "Secret access key".

**Backup your Secret access key as soon as possible, because you will not be able to see them again.**

![image](https://github.com/user-attachments/assets/9951edbe-a30c-47bb-86f7-c735b6704bc7)

Download your access key. Your AWS credential is ready to go.

## 2. Create AWS facial recognition collection

Go to AWS CloudShell. You can access by: https://us-east-1.console.aws.amazon.com/cloudshell/home?region=us-east-1#

You should arrive at this page:

![image](https://github.com/user-attachments/assets/cc0246cf-e27e-484e-b25a-54b7a5b09cc0)

1. Run 

```shell
aws configure
```

2. It will prompt you for AWS Access Key ID. Use the access key ID you just created and saved.
3. Enter your AWS Secret Access Key.
4. Use "us-east-1" or "us-east-2" for region.
5. Simply press enter for output format.

Looks similar to this:

![image](https://github.com/user-attachments/assets/4481f44e-9f83-462d-9702-aee4726b64cb)

> [!NOTE]
>
> For default region name, if it shows [None] in the bracket, you have to manually enter your region name. Otherwise, you can simply press enter.



> [!NOTE]
>
> Amazon uses the word "Rekognition" instead of "Recognition". Be mindful.

After that, type

```shell
aws rekognition create-collection --collection-id <replace_with_your_collection_name>
```

Give your collection a name. The collection id is simply a string of its name.

For example:

> ```
> $ aws rekognition create-collection --collection-id faces
> {
>     "StatusCode": 200,
>     "CollectionArn": "aws:rekognition:us-east-1:084828595447:collection/faces",
>     "FaceModelVersion": "7.0"
> }
> ```

Once you see status code 200 with no error, you are successful.

You can verify your creation by using:

```shell
aws rekognition list-collections
```

Sample output:

> ```
> $ aws rekognition list-collections
> {
>     "CollectionIds": [
>         "faces"
>     ],
>     "FaceModelVersions": [
>         "7.0"
>     ]
> }
> ```

> [!IMPORTANT]
>
> For more commands, visit https://docs.aws.amazon.com/rekognition/latest/APIReference/API_Operations_Amazon_Rekognition.html.

Recall the collection-id you just typed. We will use this later.

## 3. Setting up node environment

> [!WARNING]
>
> Before starting, please download our project and extract the files in it. Our project is named **MPS_5900_Project**. This is also our root directory. This tutorial will assume that you had the code.

### a. Download and install NodeJS

Go to https://nodejs.org/.

Download NodeJS. Check the version. The version we are using is: **v22.11.0**

![image](https://github.com/user-attachments/assets/da9ae159-2ddc-4ea1-90c2-841ff41872b4)

Once you download it and opened the .msi installer:

1. Click Next.
2. Accept the terms and click next.
3. Change to your preferred install location.
4. Simply click next.
5. Click Next. No need to "Automatically install the necessary tools."
6. Click Install.
7. Allow if any privilege is asked. 
8. Wait until it finishes.
9. Once it finishes, click finish.

To check your NodeJS installation:

1. Open a **new** shell session.

2. Type

   ```cmd
   node --version
   ```

   You should see:

   > \> node --version
   > v22.11.0

### b. Install necessary packages

Open our project's root directory. You should now be at the root directory **MPS_5900_Project**.

Under root directory, type:

```cmd
npm install
```

Wait for it to run. It will add packages to a auto-created directory called **node_modules**. **Don't delete the directory or you will have to install them again**.

A sample output:

> \> npm install
>
> added 223 packages, and audited 224 packages in 3s
>
> 21 packages are looking for funding
>   run `npm fund` for details
>
> found 0 vulnerabilities

You should see **node_modules** created and populated.

> [!TIP]
>
> Since node_modules are usually big, we don't recommend uploading node_modules to git. Instead, manage package.json and package-lock.json. Run "npm install" command to download necessary dependencies.

## 4. Create your .env file

> [!WARNING]
>
> Please make sure you have the database information. You will need:
>
> - Database name
> - Database host address and port
> - Database username and password
>
> Before you can proceed with this section.

Under the root directory(MPS_5900_Project), create a file named ".env" (Don't miss the dot!).

We will need these information. Copy and paste these into your .env file.

```.env
DB_NAME=
DB_USER=
DB_PASSWORD=
DB_HOST=
DB_PORT=
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=us-east-1
COLLECTION_ID=


```

Fill in the values at the right hand side of the "=" sign. Please note that **There is no space around the equal sign**.

Simply type in the information. No quotation mark is needed.

1. DB_NAME: Your database name that will be used.
2. DB_USER: Your database login username.
3. DB_PASSWORD: Your database password.
4. DB_HOST: The address to your database. For example: my-example.us-east-2.rds.amazonaws.com.
5. DB_PORT: The port that your database is listening to.
6. AWS_ACCESS_KEY_ID: Your access key id.
7. AWS_SECRET_ACCESS_KEY: Your secret access key.
8. AWS_REGION: Define an AWS server that you will connect to. Usually it's us-east-1 or us-east-2.
9. COLLECTION_ID: The name of the collection.

A sample completed .env:

```.env
DB_NAME=UFP_Employee_Info
DB_USER=user
DB_PASSWORD=password
DB_HOST=my-example.us-east-2.rds.amazonaws.com
DB_PORT=3306
AWS_ACCESS_KEY_ID=MYACCESSKEYID
AWS_SECRET_ACCESS_KEY=MYSECRETACCESSKEY
AWS_REGION=us-east-1
COLLECTION_ID=faces
```

## 5. Launch our project

Once you have your .env setup, you can launch our project with:

```cmd
npm start
```

It should automatically run our project. If you see

> successful connect to database and sync the schemas

You are ready to go.

> [!IMPORTANT]
>
> By default, our application runs on port 3000. To change it, simply add:
>
> PORT=\<The port number you want\> into your .env.

