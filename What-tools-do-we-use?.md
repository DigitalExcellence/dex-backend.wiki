# Tools

## Content 
[Postman](#Postman)  
[Sentry](#Sentry)  
[SonarQube](#SonarQube)  
[Cloudflare](#Cloudflare)    
[1Password](#1Password)

[K6](#K6)

## Postman
We use a tool called Postman. https://www.postman.com/  
Postman is a tool which can execute requests to an API. Postman also has options to write tests on each request.

Examples of tests we use in DeX are: 
* Check if status code matches expected status code.
* Check if response data matches expected data.
* Check time between sending request and receiving response.

Postman is integrated within our Github pipeline. On each commit to a pull request all tests are runned. If the tests fail, it will not be able to merge the pull request to develop.  
 
![Postmantests](https://user-images.githubusercontent.com/44868678/101143375-16d2e600-3617-11eb-935f-0e6406c6597f.PNG)

A [Postman guideline](https://github.com/DigitalExcellence/dex-backend/wiki/Postman-guide) was written by the DeX team, which can provide you with more information.

## Sentry

Our applications are monitored by a tool called Sentry. https://sentry.io/

Sentry logs and shows all exceptions throwed by our production API. Sentry also has a 'breadcrumps' feature 

This helps us to get insight on which bugs are occurring often. This way we can easily prioritize which ones should be focussed on.

To get a better idea of this tool see the image below.

![image](https://user-images.githubusercontent.com/44868678/102078741-b9574a00-3e0b-11eb-81fa-1fd28b3eb6ea.png)

## SonarQube

SonarQube is a linter we use for Angular. SonarQube is integrated in the pipeline for pull requests. 
SonarQube checks the code for: 
1. New Bugs
1. New Vulnerabilities
1. New Security Hotspots
1. New Code Smells

These are rated with letters from A to E where A is the best and E the worst.

An example of a failed SonarQube run is shown below. It failed because there is too much duplicate code.

![image](https://user-images.githubusercontent.com/44868678/102079216-8ceffd80-3e0c-11eb-9a68-7ff6aa5cf708.png)

## Cloudflare

Cloudflare is operating between our visitors and our server.  
Cloudflare protects our servers against malicious traffic like DDOS protection. Our SSL certificate is also managed on the Cloudflare system which promises the user an end-to-end encryption.
The performance of visits are improved because Cloudflare takes care of caching and compression.

## 1Password

1Password is a system used by DeX as a password vault to maintain passwords used for the different systems we use. 

## K6

K6 is a CLI written in GO used to execute performance tests for DEX read more about performance testing and K6 [here](https://github.com/DigitalExcellence/dex-backend/wiki/Perfomancing-testing).


