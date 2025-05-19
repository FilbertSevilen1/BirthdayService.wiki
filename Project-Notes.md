# Using node-cron
![image](https://github.com/user-attachments/assets/ff8f1b49-cb6f-40df-8f39-33decf738ec1)

In this project, node-cron is used to schedule the birthday message that will send to user at 9AM of their birthday.

# Birthday Message Logic
## functions/sendBirthdayMessage.js
![image](https://github.com/user-attachments/assets/e77eaa83-43a0-459f-8874-f11b78dcfa5b)

To determine if any user is birthday, it filters users to check if in range of 1 day before and after from current time in GMT to prevent the function to read all users data, then the user’s birthday from the data will be converted based on their time zone to time in GMT.  The message will be send using console.log with this message below at 9AM on their birthday:

`Happy birthday to Filbert ([sevilenfilbert@gmail.com](mailto:sevilenfilbert@gmail.com))`

# Project Structure
## Config/index.js
![image](https://github.com/user-attachments/assets/695bf438-a1fb-4655-b4e8-b59e0e5eac36)

This file contains connection to MongoDB.
## Index.js
![image](https://github.com/user-attachments/assets/634aecd4-feff-4c26-969f-cd0c4f2330b9)

Entry point of the API, for setup database, express, and router.

## routers/index.js
![image](https://github.com/user-attachments/assets/72f80671-abf9-4e83-96f0-a7227e9b53eb)

Collecting the routers in the folder.

## routers/users-routers.js
![image](https://github.com/user-attachments/assets/6e32dcf3-a546-41c5-9831-72349508fd72)

Maps the controller that will be run when hitting the certain endpoint.

## controllers/index.js
![image](https://github.com/user-attachments/assets/cb2f8f7a-ce2b-4e3e-aaea-3cbeb8dafeea)

Collecting controllers in the folder.

## controllers/users-controllers.js
![image](https://github.com/user-attachments/assets/7598d4b8-7e0d-4744-8dc3-4cdf26e14f0c)

For the Users API, it is using models to interact with MongoDB users collection. I’m also using response templates to make it more modular and maintainable.

## helpers/schema-validation.js
![image](https://github.com/user-attachments/assets/739c917d-79dd-4083-af2f-46497da3fc3d)

This file contains the validation schema for the controllers in users-controllers.

# Jest for Testing
In this project, jest is used for unit testing of the API, it works by mocking the data the check the responses by the data given.

### controllers/user-controllers.test.js
![image](https://github.com/user-attachments/assets/1e3449e3-9040-4088-8b6a-6e92ff7ee5fd)

### Functions/sendBirthdayMessage.test.js
![image](https://github.com/user-attachments/assets/ec53e975-8047-4b8a-9807-f9d71b523d0d)
![image](https://github.com/user-attachments/assets/b713de6e-d436-4418-ae08-850d6aebbcce)

# MongoDB Users Collection
![image](https://github.com/user-attachments/assets/b439f017-5e41-43e9-a072-b17a6f518d3d)
