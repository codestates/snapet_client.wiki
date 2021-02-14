# API Document
[snapet API Documents](https://guspooh1.gitbook.io/snapet-server-api/untitled)

## [post] login
```
baseURL/login
```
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
{
    "data": {
        "accessToken": "accessToken"
    },
    "message": "ok"
}
```
#### 404: Not Found
```
{
    "data": null,
    "message": "not authorized"
}
```
#### 500: Internal Server Error
```
err
```

## [get] logout
```
baseURL/logout
```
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

## [post] signup
```
baseURL/signup
```
### Request
#### Headers
```
application/json
```
#### body parameters
```
username : string , email :  string , password : string
```
### Response
#### 200:OK
```
{    "id" : "1"    }
```
#### 422:Unprocessable Entity
```
"insufficient parameters supplied"
```
#### 400:Bad Request
```
"bad request"
```

## [get] userinfo
```
baseURL/userInfo
```
### Request
#### Headers
```
application/json,
authorization
```
### Response
#### Headers
#### 200: OK
```
{
    "id": 1,
    "username": "name",
    "profileimg": "imagepath",
    "description": null
}
```
#### 404:Not Found
```
"invalid access token"
```
#### 404:Not Found
```
"wrong access token"
```
#### 404:Not Found
```
"invalid userInfo"
```

## [put] update profile image
```
baseURL/updateProfileImg
```
### Request
#### Headers
```
application/json,
authorization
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
    "username": "name",
    "profileimg": "change image"
}
```
#### 404:Not Found
```
"invalid access token"
```
#### 404:Not Found
```
"wrong access token"
```
#### 404:Not Found
```
"invalid userInfo"
```

## [post]new post
```
baseURL/newpost
```
### Request
#### Headers
```
application/json,
authorization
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
#### 404:Not Found
```
"invalid access token"
```
#### 404:Not Found
```
"wrong access token"
```
#### 404:Not Found
```
"invalid userInfo"
```

## [put] edit post description
```
baseURL/editPostDescription
```
### Request
#### Headers
```
application/json
```
#### body parameters
```
filepath : string ,  content : string
```
### Response
#### 200:OK
```
{    "id" : "1"    }
```
#### 406: Not Acceptable
```
"406 Not Acceptable"
```
#### 406: Not Acceptable
```
"변경 내용과 현재 내용 동일함"
```

## [get] feed posts
```
baseURL/feedPosts
```
### Request
#### Headers
```
application/json
```
### Response
#### 200:OK
```
[
    {
        "id": 4,
        "filepath": "././cat.jpg",
        "content": null,
        "createdAt": "2021-02-13T17:27:19.000Z",
        "updatedAt": "2021-02-13T17:27:19.000Z",
        "username": null,
        "countLike": 0
    },
    {
        "id": 6,
        "filepath": "././kitty.jpg",
        "content": null,
        "createdAt": "2021-02-13T17:28:41.000Z",
        "updatedAt": "2021-02-13T17:28:41.000Z",
        "username": "name",
        "countLike": 1
    },
]
```

## [post] like photo
```
baseURL/likePhoto
```
### Request
#### Headers
```
application/json,
authorization
```
#### body parameters
```
photoId : string
```
### Response
#### 200:OK
```
{    "click like"    }
```
#### 200:OK
```
{    "cancel like"    }
```
#### 404:Not Found
```
"invalid access token"
```
#### 404:Not Found
```
"wrong access token"
```
#### 500: Internal Server Error
```
"error"
```

## [get] mypage posts
```
baseURL/mypagePosts
```
### Request
#### Headers
```
application/json,
authorization
```
### Response
#### 200:OK
```
[
    {
        "id": 12,
        "filepath": "name.jpg",
        "content": null,
        "createdAt": "2021-02-14T06:57:25.000Z",
        "updatedAt": "2021-02-14T06:57:25.000Z",
        "countLike": 1
    },
    {
        "id": 13,
        "filepath": "a.jpg",
        "content": null,
        "createdAt": "2021-02-14T06:57:29.000Z",
        "updatedAt": "2021-02-14T06:57:29.000Z",
        "countLike": 0
    }
]
```
#### 404:Not Found
```
"invalid access token"
```
#### 404:Not Found
```
"wrong access token"
```

## [put] update about me
```
baseURL/updateAboutMe
```
### Request
#### Headers
```
application/json,
authorization
```
#### body parameters
```
description : string
```
### Response
#### 200:OK
```
"ok"
```
#### 404:Not Found
```
"invalid access token"
```
#### 404:Not Found
```
"wrong access token"
```
#### 404:Not Found
```
"invalid userInfo"
```

## [post] delete photo
```
baseURL/deletePhoto
```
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



