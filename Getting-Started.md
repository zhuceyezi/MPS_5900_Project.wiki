# Setting up AWS Credentials

## 1. Register an account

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

![image-20241108125903934](C:\Users\hln12\AppData\Roaming\Typora\typora-user-images\image-20241108125903934.png)

1. Select Attach policies directly
2. On "Permissions policies" search bar, type "Rekognition"
3. Select "AmazonRekognitionFullAccess" and click "Next".



On "Review and create" page, simply click "Create user".

![image](https://github.com/user-attachments/assets/f3f33d81-935b-4d58-9bb2-148cb808da35)

You should have a notification saying that the user is created successfully.

![image](https://github.com/user-attachments/assets/f5a50c82-3b7c-427a-a029-773320a807e9)

## 2. Get Access Credentials

Click on the username of the user you just created.

![image](https://github.com/user-attachments/assets/225254d3-62ab-4749-b6e0-4f3f0f0095fb)

Click "Security credentials".

![image](https://github.com/user-attachments/assets/dead6a66-3df4-4e75-b8c3-d1adf68d7202)

Scroll down, you will find "Access Keys".

![image-20241108131001847](C:\Users\hln12\AppData\Roaming\Typora\typora-user-images\image-20241108131001847.png)

The user and the credentials we create are very likely stored in back-end server and are not frequently accessed by other people. We will create a long-term access key here. Simply click "Create access key".

For use case, choose "Application running outside AWS". Click "Next".

![image](https://github.com/user-attachments/assets/e2aa6c7c-6fca-4ebf-8e51-8cce8dd01ded)

Type a proper description tag name. Click "Create access key".

![image](https://github.com/user-attachments/assets/9516275e-8298-4e8e-9c7e-d843f1325e8c)

You will see your Access key below. Copy "Access key" and "Secret access key".

**Backup your Secret access key as soon as possible, because you will not be able to see them again.**

![image](https://github.com/user-attachments/assets/9951edbe-a30c-47bb-86f7-c735b6704bc7)

![image-20241108132132562](C:\Users\hln12\AppData\Roaming\Typora\typora-user-images\image-20241108132132562.png)