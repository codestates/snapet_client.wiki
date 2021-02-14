# API Document
[snapet API Documents](https://guspooh1.gitbook.io/snapet-server-api/untitled)

<details>
<summary>[post] login</summary>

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
</details>
<br>

<details>
<summary>[get] logout</summary>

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
</details>
<br>

<details>
<summary>[post] signup</summary>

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
</details>
<br>

<details>
<summary>[get] userinfo</summary>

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
</details>
<br>

<details>
<summary>[post] backgroundRM</summary>

## [post] backgroundRM
```
baseURL/removeBG
```
### Request
#### headers
```
application/json
```
#### body parameters
```
image : file
```
### Response

#### 200:OK
```
fs.writeFileSync("no-bg.png", body)
```
#### 404: Not Found
```
"error"
```
</details>
<br>

<details>
<summary>[put] update profile image</summary>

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
</details>
<br>

<details>
<summary>[post]new post</summary>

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
</details>
<br>

<details>
<summary>[put] edit post description</summary>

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
</details>
<br>

<details>
<summary>[get] feed posts</summary>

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
</details>
<br>

<details>
<summary>[post] like photo</summary>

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
</details>
<br>

<details>
<summary>[get] mypage posts</summary>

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
</details>
<br>

<details>
<summary>[put] update about me</summary>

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
</details>
<br>

<details>
<summary>[post] delete photo</summary>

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
</details>

