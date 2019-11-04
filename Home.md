Assignment 10


 
![](https://github.com/NikhithaKolluri8563/Lab10/blob/master/Assisgnment10/0.png?raw=true)


Contributed by:
Nikhitha Kolluri – 12



Introduction

Objective:
•	Deploying the PUG application on Heroku.
Features:
•	Deploy the PUG application on Heroku.
•	Will be able to open the link of the Heroku app and perform the functionality.
Design:
1.	Technologies or languages used in this assignment are
•	Webstorm IDE
•	Npm
•	Angular CLI
•	JavaScript
•	CSS
•	PUG
•	Express
•	Node
•	HEROKU
2.	The following are the steps that should be followed to deploy our application on Heroku. 
a.	Open Heroku.com and create an account in it.
b.	Create a new app. After creating the app, open the newly created app and select the deploy section, select the GitHub icon, select the project you want to deploy and click on connect.
c.	After the GitHub got connected perform the following steps.
 ![](https://github.com/NikhithaKolluri8563/Lab10/blob/master/Assisgnment10/01.png?raw=true)
d.	First navigate to the path where your project is there in our local machine. 
e.	Give Heroku login.
![](https://github.com/NikhithaKolluri8563/Lab10/blob/master/Assisgnment10/1.png?raw=true)
 
f.	After giving this command you  will be prompted to login to the Heroku website.
![](https://github.com/NikhithaKolluri8563/Lab10/blob/master/Assisgnment10/2.png?raw=true)
 
g.	Login to Heroku. 
 ![](https://github.com/NikhithaKolluri8563/Lab10/blob/master/Assisgnment10/3.png?raw=true)
h.	After logging in the below screen appears and you will be able to view the email id with which you have logged in.
 ![](https://github.com/NikhithaKolluri8563/Lab10/blob/master/Assisgnment10/4.png?raw=true)
i.	Enter git init. After giving this command the existing git repository gets reinitialized.
 ![](https://github.com/NikhithaKolluri8563/Lab10/blob/master/Assisgnment10/5.png?raw=true)
j.	Give Heroku git:remote -a lab-assignment10, give the name of the app you have created in Heroku. 
 ![](https://github.com/NikhithaKolluri8563/Lab10/blob/master/Assisgnment10/6.png?raw=true)
k.	Execute the following commands which are shown in the screenshot.
 ![](https://github.com/NikhithaKolluri8563/Lab10/blob/master/Assisgnment10/7.png?raw=true)
l.	After giving the git push Heroku master, the project gets executed and a link will be displayed on the screen.
 ![](https://github.com/NikhithaKolluri8563/Lab10/blob/master/Assisgnment10/8.png?raw=true)
m.	Open the displayed link https://lab-assignment10.herokuapp.com/, the application will get opened.
 ![](https://github.com/NikhithaKolluri8563/Lab10/blob/master/Assisgnment10/9.png?raw=true)
n.	Login with the credentials.
 ![](https://github.com/NikhithaKolluri8563/Lab10/blob/master/Assisgnment10/10.png?raw=true)
o.	After logging in the get details page gets displayed, on click of which the user login details get displayed.
 ![](https://github.com/NikhithaKolluri8563/Lab10/blob/master/Assisgnment10/11.png?raw=true)
p.	The username and the password gets displayed on the screen which is being fetched from cookies.
 ![](https://github.com/NikhithaKolluri8563/Lab10/blob/master/Assisgnment10/12.png?raw=true)
q.	Add the port to our code in index.js
 ![](https://github.com/NikhithaKolluri8563/Lab10/blob/master/Assisgnment10/13.png?raw=true)
r.	Add a Procfile with specifying what is to be executed to run the application. In our case it is node index.js
 ![](https://github.com/NikhithaKolluri8563/Lab10/blob/master/Assisgnment10/14.png?raw=true)
s.	Add engines which contains npm and node versions into package.json.
![](https://github.com/NikhithaKolluri8563/Lab10/blob/master/Assisgnment10/15.png?raw=true) 


