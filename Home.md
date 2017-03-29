1)Developed a litter reporting Android app for city residents and city officials, wherein the residents could report a complaint if they come across any litter across the city. 

2) Both residents and officials could signin using OAuth2 based Authentication provided by both Facebook and Google. Used Firebase server for authenticating the users.

3)The residents were provided with a form, wherein they had to fill details like severity of litter, litter size, etc along with a facility to capture the site photo. These details along with the user's current location and date and time were uploaded to the app server.

4)The report had statuses which indicated whether the complaint was resolved or still going on. Upon submission of the complaint report and change of report status, an email was automatically to the registered resident email address with the help of Node Mailer along with a push notification using Firebase from the app server.

5) Residents could view their reports and detailed summary of their reports in lists and in map views.

6) Officials were provided with a feature to view all the reports submitted by all of the city residents in lists and on the city map. Also provided a search facility for the official. 

7)Heat Map was generated based on the city data and was available to view by the official. 

8) Developed our server using NodeJS which responded to requests made by the Android application. 

9)Made use of Cloudinary platform to store and retrieve images from our application.

10) Amazon EC2 instance was used to deploy the server code of our application.