# Postman testing guide
Postman is a very powerful tool used by DeX to do integration tests. We made this guide to help you understand how this process works.

## Setup

### Postman interface tool
1. Download and install Postman from the link below

https://www.postman.com/downloads/

2. Disable SSL certificate verification for local testing
Click on the cogwheel in the topright corner of the Postman interface --> Settings.

![](https://i.gyazo.com/bcfc6b3e2ef7483bb26db9b4b0b7f1cc.png)

In the general tab disable SSL certificate verification.

3. Import environment and collection

--> Click on import on the top left corner in the Postman interface.

--> Click on the folder tab

--> Select the Postman folder in the repository root directory.

--> Confirm import

Collection should show up in the left panel: 

![](https://i.gyazo.com/a85ed607727efedf7994551bcd4fcc4e.png)

Environment should show up in the top right corner drop down menu.

![](https://i.gyazo.com/e23d88533266c0f939eb30445f7551d4.png)

### Postman newman CLI
Newman is a tool used in the CI/CD of our project. It is also required to use on your local machine to run file related tests.
1. Install npm. https://www.npmjs.com/get-npm
2. Install newman: ````npm install -g newman````

## Collection

The collection is a .json file. In this JSON file all requests and tests are stored.
Each request executes one endpoint of the API.
Each request can contain multiple tests. Examples of common tests are:
1. Test response status 
2. Test response time
3. Compare expected and actual data

Beneath some explanation about requests.

![](https://i.gyazo.com/aee82ba933f3beb2cf03229f967e3ef1.png)

1. A environment variable in the body or URL is called this way.
2. This is how to get the value of a environment variable in the tests.
3. This is how to set the value of a environment variable in the tests.
4. This is how to execute a test. In this case the test checks if the response returns the same username value as the send value.

## Environment
The environment is a .json file. In this JSON file all environment variables are stored.
The variables are used in the requests. Without the environment, you can not run the collection.
Example of variables is:
apiUrl: this variable is used in every request as the base of the URL. 

### Adding a new variable

A new environment variable can be added by:
1. Click the eye next to the environment (make sure the right environment is selected).

![](https://i.gyazo.com/e23d88533266c0f939eb30445f7551d4.png)

2. Click the "Edit" button.
3. Scroll down to the last variable
4. Insert new variable name, initial value and current value if necessary.
5. Press update.

## Steps to add a tests

To practice a bit with Postman testing we writed this guide. This guide will help you to make a Postman integration tests for creating a new user.

1. On the left side click collection DEV -> ACL -> Administrator -> User -> Right mouse button.
2. Click Add request.
3. This needs to follow a naming scheme.
We will call it User-CreateUser-Administrator2
4. Click save to User.
Never copy a test because the authorization header will get set automatically.
5. Select the created test.
6. In The request uri change type from GET to POST.
7. On the right side click the eye icon to open the local variables. You should find the api url variable. `ApiUrl`
8. In the uri type: `{{apiUrl}}/api/User`
9. Go to Headers.
10. Create a new header. `Key: IdentityId, value: {{administratorUserIdentityId}}`
11. If you look at the [API schemas and then user](https://api.dex.software/index.html). We need at least three values. Name, email and identityId.
12. In the body set text format to raw and then Text to JSON.
13. In the body type: 
`{
    "identityId": "1111",
    "name": "{{userName}}",
    "email": "testemail@test.com"
}`

14. Go to Tests.
Add the following:

`var responseTimeThreshold = parseInt(pm.environment.get("responseTimeThreshold"));`

`var userName = pm.environment.get("userName");`

`var jsonData = pm.response.json();`
These are variables to get the response time and the username from the environment. The jsonData variable sets the response data.
 
`pm.test("Status code is 201", function () {
    pm.response.to.have.status(201);
});` Creates the test. Every postman test needs to begin with `pm.test`
 
Inside of the `pm.test function` is `pm.response` this is what postman returns. In this case if the response is 201 it will pass.
 
`pm.test("Response time is less than " + responseTimeThreshold + "ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(responseTimeThreshold);
});`
 

`pm.test("Response must be valid and have a json body", function () {
     pm.response.to.be.success;
     pm.response.to.be.withBody;
     pm.response.to.be.json;
});` 
 

`pm.test("Check if created Username matches: " + userName, function () {
    pm.expect(jsonData.name).to.eql(userName);
});`
 

15. Run the test with clicking on Send.
16. In the response body go to Test Results all four tests should pass.

If you get the error `There was an error in evaluating the Pre-request Script:  Error: Unexpected token u in JSON at position 0` It means you need to set the environment in the top right corner to Local.

For more information: https://learning.postman.com/docs/writing-scripts/intro-to-scripts/
 

## Exporting

### Collection can be exported by:

1.Clicking the 3 dots --> Exporting

![exporting collection](https://i.gyazo.com/939eb97f596d3678bec0e8b167a007b4.png)

2. Choose "Collection v.2.1 (recommended)".
3. Overwrite file with old one.

### Environment variables can be exported by:

1. Click on the "Manage Environment" button. (Most right button in the picture below)

![](https://i.gyazo.com/d9705837693730b99f8cffa49da5687b.png)

2. Click the download button

![](https://i.gyazo.com/b9c3f97d59f8abdc90fd940ca5b0d70f.png)

3. Overwrite with the old file in the repository's Postman directory.

## Performance

An array of response times is collected by adding the following line in the request tab.

`eval(pm.environment.get("commonTests"))();  `  

An response time threshhold is set in the environment variables. At the end in the "Global" folder one 'request' is executed which checks if the average time is not higher than the threshhold.

## Test tab structure

To keep things clear, we would like you to follow the test tab structure as beneath:

1. Creation of variables
2. Set environment variables
3. Performance line as shown in the chapter above
4. Tests

## Folder structure

Postman tests are executed in following order. Some requests also require another requests which is responsible for the cleanup.
To make it easy to find cleanup request that belong to a creation request we would like you to do the following:

1. Warmup ( Requests that create data relevant to all roles. For example account creations. Deleted in latest Cleanup folder. )  
2. ACL  
2.1 Role  
2.1.1 Preperation ( Request that create data relevant to this role, deleted in Cleanup folder(s) at the end of this folder. )  
2.1.2 Functionality tests   
2.1.8 Functionality tests  
2.1.9 Cleanup Role ( Cleanup that can be done with the same role, deletes data created in preperation folder )  
2.1.10 Cleanup Administrator ( Cleanup that can only be done by the adminstrator, deletes data created in preperation folder )  
3. Global ( For now used for performance test )  
4. Cleanup ( Data that is created in warmup 

## Notes & Best practices

 - Postman interface does **not** import / export automatically, after for example switching branch import again to have the latest version.
 - Response time fails may be caused by your environment or by other systems.
 - Make sure to change the IdentityId in the tab 'Headers' of the request to the correct role.
 - Reusing existing environment variable may break other tests. 
 - Postman tests are time consuming in the CI/CD. Please think of an efficient way of testing the endpoints. 
 - Make sure to cleanup the inserted data somewhere in the collection so the database stays clean.
 - Do **not** make the test rely on a certain database state. The development database is generated by random data. Therefore it is different for everyone.
 - Merging Postman collection is easiest by manual copying new requests.
 - Use specific checks. For example: pm.response.to.be.success can be response status 2xx. If you use pm.response.to.be.ok it can only be 200 which is more specific.
 
