This project has two main parts to it. 

The mobile app, and the Restful application


# Mobile App

In order for the mobile app to work it needs to make requests to the back-end. The mobile app is powered by the QT framework which allows us to deploy pretty much anywhere, and most of the work is handled by the QT Kits. One item of note, is that Android does not have SSL on it, so the openSSL is included inside the Android App Bundle. 

Additionally, Android supports SQLite3 natively, so we're able to tie into that in order to use it to store our cart. However, Sqlite has to be installed when running on a window platform. 

Lastly, the Android App Bundle, has to target Android SDK 29+ in order to be deployed on google play. 

# Restful Application

The restful application is running off of a Python Flask app hosted on Heroku. It attaches to a PostgreSQL database, which allows us to save persistent data. Additionally, the mobile application only has a driver for SQLite, which makes it difficult to do direct SQL calls for other databases. Therefore, the APIs are necessary to save user data.