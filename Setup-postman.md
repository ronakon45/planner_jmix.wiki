Welcome to the planner_jmix wiki!

[download Postman](https://www.postman.com/downloads/)

login to postman
and create ENV



**login and get token**

curl --location --request POST 'http://localhost:8080/oauth/token' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--header 'Authorization: Basic Y2xpZW50OnNlY3JldA==' \
--header 'Cookie: JSESSIONID=84A1C1E70BD130029BA77C7B76893B3E; UI_THEME_MODE_ROOT=dark; UI_THEME_SIZE_ROOT=medium' \
--data-urlencode 'grant_type=password' \
--data-urlencode 'username=admin' \
--data-urlencode 'password=admin' \
--data-urlencode '=-4vhcGWapAMamK1pTKmhCY1bHTA'

**go to tab test **
pm.test("Status test", function () {
    pm.response.to.have.status(200);
});

let a = pm.response.toJSON
pm.environment.set("token", pm.response.json().access_token);



