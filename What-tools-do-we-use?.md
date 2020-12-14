# Tools

## Postman
We use a tool called Postman. https://www.postman.com/  
Postman is a tool which can execute requests to an API. Postman also has options to write tests on each request.

Examples of tests we use in DeX are: 
* Check if status code matches expected status code.
* Check if response data matches expected data.
* Check time between sending request and receiving response.

Postman is integrated within our Github pipeline. On each commit to a pull request all tests are runned. If the tests fail, it will not be able to merge the pull request to develop.  
 
![Postmantests](https://user-images.githubusercontent.com/44868678/101143375-16d2e600-3617-11eb-935f-0e6406c6597f.PNG)

## Sentry

Our applications are monitored by a tool called Sentry. https://sentry.io/

Sentry logs and shows all exceptions throwed by our production API. Sentry also has a 'breadcrumps' feature 

This helps us to get insight on which bugs are occurring often. This way we can easily prioritize which ones should be focussed on.

To get a better idea of this tool see the image below.

![image](https://user-images.githubusercontent.com/44868678/102078741-b9574a00-3e0b-11eb-81fa-1fd28b3eb6ea.png)

## 1Password

Todo

## SonarQube

Todo

## Cloudflare

Todo



