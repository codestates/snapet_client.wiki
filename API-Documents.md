# API Document
[snapet API Documents](https://guspooh1.gitbook.io/snapet-server-api/untitled)

## post login
### Request
#### headers
```
application/json
```
#### body parameters
```
email : string , password : string
```
### Response

#### 200:OK
```
{    "id" : "1"    }
```
#### 404: Not Found
```
{    "message": "invalid user"    }
```
#### 500: Internal Server Error
```
err
```

## post logout
### Request
#### Headers
```
application/json
```
### Response
#### 200:OK
```
{    "message" : "logout sucessful"    }
```

## post sign up
### Request
#### Headers
```
application/json
```
#### body parameters
```
name : string , email :  string , password : string
```
### Response
#### 200:OK
```
{    "id" : "1"    }
```
#### 400:Bad Request
```
{    bad request    }
```

## get userinfo
### Request
#### Headers
```
application/json
```
#### body parameters
```
email :  string
```
### Response
#### Headers
#### 200: OK
```
{
    "id": PK,
    "name": "name",
    "email": "abc@gmail.com",
    "profileimg": "./image/dafault_profile.jpg", // default image
    "description":"hi",
    "createdAt": "created time",
}
```
#### 404:Not Found
```
{    "존재 하지 않은 유저"    }
```
#### 500: Internal Server Error
```
err
```

## post user profile image change
### Request
#### Headers
```
application/json
```
#### body parameters
```
image : string
```
### Response
#### 200: OK
```
{
    "id": PK,
    "name": "name",
    "email": "abc@gmail.com",
    "profileimg": "change image",
    "description":"hi",
    "createdAt": "created time",
}
```

## upload photos
### Request
#### Headers
```
application/json
```
#### body parameters
```
filepath : string , content : string
```
### Response
#### 200:OK
```
{
    "id" : "1",   
}
```
#### 406: Not Acceptable
```
{    "406 Not Acceptable"    }
```

