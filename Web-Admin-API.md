The api consist of three simple requests and provides basic authentication. Available operations are defined in Postman here https://www.getpostman.com/collections/2b88b91c9031547a2f2d

Specifically these commands are:
## [POST]Login 
`<http://website.url>/api/login`

parameters: email, password

## [GET]Logout
`<http://website.url>/api/logout`


##[POST] Set product
`<http://website.url>/api/barcode`

Examlpe JSON body:
{ "barcode" : 4785125423659, "contains-oil" : false }

If added product already exists, it's edited instead