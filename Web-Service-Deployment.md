## URL to publicly available API endpoint

- App (ReactJS frontend): https://cmput404-project-app.herokuapp.com/ 

- Data (Django backend): https://cmput404-project-data.herokuapp.com/ 

## Valid account credentials for using your application

- Name: Aubrey, Username: newuser1, Password: 123 

- Name: Hero, Username: newuser2, Password: 321 

## Example CURL or HTTPIE command for authenticated get POSTS Get all public 

- Get all public POSTS: curl -u username1:123 -X GET "https://cmput404-project-data.herokuapp.com/service/posts/" -H "Accept: application/json"

- Get all Aubrey's POSTS: curl -u username1:123 -X GET "https://cmput404-project-data.herokuapp.com/service/authors/18f4722f-cfa4-40ae-a31f-30ef7e36a5ae/posts/" -H "Accept: application/json"

- Get a single POST from Aubrey: curl -u username1:123 -X GET "https://cmput404-project-data.herokuapp.com/service/authors/18f4722f-cfa4-40ae-a31f-30ef7e36a5ae/posts/a1acce9d-360b-48d8-ba38-07d96278dcd8/" -H "Accept: application/json"

## URL to web service API & documentation

- API documentation: https://cmput404-project-data.herokuapp.com/swagger/

## The team coordinated with and their endpoints

- Team 1: https://p2psd.herokuapp.com/

- Team 12: https://social-distribution-app.herokuapp.com/ 

- Team 16: http://sd16-api.herokuapp.com/service/

## URL to video demon

https://drive.google.com/drive/folders/1YEZ_ENQ0-UtRI-Fz9lu1YmcMTGiDDR1E?usp=share_link 