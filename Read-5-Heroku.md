Heroku CLI requires Git, you can download heroku on mac and windows, https://devcenter.heroku.com/articles/getting-started-with-nodejs#set-up
go through the steps on this think step by step to improve chances of success. When you have installed  you will be able to use heroku in your terminal. If you have a windows like me start the command prompt cmd.exe pr [owershell to access the command shell, then you will use the heroku login command to log in to the heroku cli 
```heroku login
heroku: Press any key to open up the browser to login or q to exit
 ›   Warning: If browser does not open, visit
 ›   https://cli-auth.heroku.com/auth/browser/***
heroku: Waiting for login...
Logging in... done
Logged in as me@example.com```


clone 
git clone https://github.com/heroku/node-js-getting-started.git
cd node-js-getting-started

deploy 
heroku create
Creating sharp-rain-871... done, stack is heroku-18
http://sharp-rain-871.herokuapp.com/ | https://git.heroku.com/sharp-rain-871.git
Git remote heroku added



after this you will then deploy your code by doing git push heroku master once you do this you will need to make sure your app is running, then you will visit the app.

Lastly you will view logs.