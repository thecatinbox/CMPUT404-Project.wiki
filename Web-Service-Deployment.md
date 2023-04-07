## URL to publicly available API endpoint

- App (ReactJS frontend): https://cmput404-project-app.herokuapp.com/ 

- Data (Django backend): https://cmput404-project-data.herokuapp.com/ 

## Valid account credentials for using your application

- Name: Mari, Username: username1, Password: 123 

- Name: Omori, Username: username2, Password: 321 

## Example CURL or HTTPIE command for authenticated get POSTS Get all public 

- POSTS: -X GET 'https://cmput404-project-data.herokuapp.com/server/posts/' -H 'Accept: application/json' 

- Get Mari's POSTS: curl -X GET 'https://cmput404-project-data.herokuapp.com/server/authors/4e886755-295b-4a9f-9251-3c71732e9f5e/posts/' -H 'Accept: application/json' 

- Get a single POST of Mari: curl -X GET 'https://cmput404-project-data.herokuapp.com/server/authors/4e886755-295b-4a9f-9251-3c71732e9f5e/posts/7057c24c-656e-4877-a35c-a750097b1a6e/' -H 'Accept: application/json' 

## URL to your web service API & documentation

- API documentation: https://cmput404-project-data.herokuapp.com/swagger/

## The team(s) that you have coordinated with and their endpoints

- Team 1: https://peer2pressure.herokuapp.com/ 

- Team 16: http://sd16-api.herokuapp.com/service/