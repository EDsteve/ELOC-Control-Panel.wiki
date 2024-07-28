Welcome to the ELOC-Control-Panel wiki!


# Lockout Feature (Version protocoll Firebase)

App and Firestore have a protocol version which must be the same number.
The way it works is if we change the schema of firestore data that has breaking changes, the app will fail to upload and instead tell a user to update the app first.

Setting [this version](https://github.com/EDsteve/ELOC_management/blob/main/public/api/protocol_version.json) to a higher number will cause the app to stop uploading and instead show a notification to install a new app which fits the new Firebase scheme.