## Tech Stack

- Frontend: Ionic with angular
- Backend: AWS with python
- Auth: AWS Cognito
  -> Angular integration: https://rodrigokamada.medium.com/authentication-using-the-amazon-cognito-to-an-angular-application-591eea4f4275



## Planned Views & corresponding Requests
- SignUp/Login
  - GET /users/exists?username=test -> check if a user exists
  - POST /users
- Feed
  - GET /location-riddles
  - POST /location-riddles/{{id}}/ratings 
  - POST /location-riddles/{{id}}/comments
  - POST /location-riddles/{{id}}/guesses
    - Response contains location riddle solution
    - Check with auth that a user can only guess once 
    - Service makes a call on the score service to calculate a score for a guess 
    - Score is saved in the score service 
  - GET /location-riddles/{{id}}/guesses 
    - Get the latest guesses that were made on a location riddle 
- Profile
  - UPDATE /users
  - GET /users/{{username}}
  - DELETE /location-riddle/{{location_riddle_id}}
  - TO BE RESEARCHED: Follow requests
  - POST /users/{{username}}/follow-request
  - PUT /users/username/follow
  - DELETE /users/{{username}}/follow
- User Search
  - GET /users?username=test
- Post Location Riddle
  - POST /location-riddle


## Planned Services 
- User Service -> Manage User Profile Data
- LocationRiddle Service -> Manage posted Location Riddles -> post location riddles, get feed, ...
- Score Service -> Manage the score a user gets for a specific location riddle and the score a user has overall.
  - PUT /scores/location-riddles/{{riddle_id}}/users/{{user_id}}
  - GET /scores/location-riddle?username=test&locationriddle=test
  - GET /scores/users/{{username}}


