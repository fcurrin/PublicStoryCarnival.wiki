All the variables are **Session Variables**! This means that all these variables are saved inside **req.session**, and the variables are only saved during this session. After the user logout, all the session variables will be reset the next time when the user login.

## Variable "viewSurvey"

* This variable is used to count how many times the user visited the home page after login
* It is used in the home.html to check if viewSurvey is equals to 1. If the variable is equals to 1, then that means this is the first time that the user visit the home page after login, so the survey will pop out in the home page. If the variable is bigger than 1, that means this is not the first time that the user visit the home page after login, so the survey will not pop out as we only want to pop out the survey once after they login.
* Init the variable whenever the user login, it will set req.session.viewSurvey = 0
* Everytime the user visit the "/" home page, we will increase the variable by 1.
* Everytime the user logout and login back again, the viewSurvey variable will set to 0 again.

## Variable "surveyCheck"

* This variable stores the most important survey that needs to be pop out at the home page
* It is checked in the function "loginTime()" and then passed into the home.html
* The "loginTime()" will be called right after the user login
* The function will first set req.session.surveyCheck = "none", which means that the user doesn't have unfinished survey
* Then it will check if there is any survey that the user need to take, and set the variable to the name of the survey
* Everytime the user logout and login back again, the surveyCheck variable will be changed by the loginTime function

## Variable "surveysToTake"

* This variable stores an array of survey that the user needs to complete
* It is used in the "Survey" page
* Whenever the user click on the Survey page, the algorithm for the Survey page will push all the possible Survey that the user needs to finish, and the array will be passed into the Survey page and render the button with each Survey.
* Everytime the user click into the Survey page, the array will reset to an empty array.