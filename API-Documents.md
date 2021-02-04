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
## post update content
### Request
#### Headers
```
application/json
```
#### body parameters
```
filepath : number ,  content : string
```
### Response
#### 200:OK
```
{    "id" : "1"    }
```
#### 406: Not Acceptable
```
{    "406 Not Acceptable"    }
```

## get photos
### Request
#### Headers
```
application/json
```
### Response
#### 200:OK
```
photos:[
    {
        "id" : "1",
        "filepath" : "image.jpg",
        "content" : "blblblblblblbl",
        "user_id" : "1234",
        "created_at" : "2021-02-04",
        "updated_at" : "2021-02-04"
    },
    {
        "id" : "12",
        "filepath" : "image.jpg",
        "content" : "blblblblblblbl",
        "user_id" : "123",
        "created_at" : "2021-02-02",
        "updated_at" : "2021-02-03"
    }
]
```

## post like photo
### Request
#### Headers
```
application/json
```
### Response
#### 200:OK
```
{    "OK"    }
```
#### 500: Internal Server Error
```
err
```

## get mypage
### Request
#### Headers
```
application/json
```
### Response
#### 200:OK
```
photos : [
        {
        "id" : "1",
        "filepath" : "dog.jpg",
        "content" : "blblblblblbl",
        "created_at" : "2021-02-04",
        "updated_at" : "2021-02-04"

        },
        {
        "id" : "2",
        "filepath" : "cat.jpg",
        "content" : "blblblblblbl",
        "created_at" : "2021-02-04",
        "updated_at" : "2021-02-05"
        }
```

## post update about me
### Request
#### Headers
```
application/json
```
#### body parameters
```
description : string
```
### Response
#### 200:OK
```
{    "ok"    }
```

## post delete photo
### Request
#### Headers
```
application/json
```
#### body parameters
```
filepath : string
```
### Response
#### 200:OK
```
{    "ok"    }
```



