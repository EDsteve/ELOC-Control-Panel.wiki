Welcome to the ELOC-Control-Panel wiki!


# Status uploads

How a status reaches the dashboard, what the upload notification means, and what happens
when the phone has no connection: [[Status-Uploads]]

# Lockout Feature (Version protocol with Firebase)

App and Firestore have a protocol version which must be the same number.
The way it works is if we change the schema of firestore data that has breaking changes, the app will fail to upload and instead tell a user to update the app first.

Setting [this version](https://github.com/EDsteve/ELOC_management/blob/main/public/api/protocol_version.json) to a higher number will cause the app to stop uploading and instead show a notification to install a new app which fits the new Firebase scheme.

# User management (manualy)
First you need to get the user's id in firebase auth, then match that id to a profile id in firestore and add fields as shown in the picture

![image](https://github.com/user-attachments/assets/58252752-fcaa-499f-a208-cd7ea1bd8ffd)

At the end it should show like this:
![image](https://github.com/user-attachments/assets/81c3e256-61d3-4fe3-a712-2a4e25811000)

