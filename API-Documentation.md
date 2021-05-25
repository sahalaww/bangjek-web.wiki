# Welcome to API Documentation

## Features
- Register
- Login
- Upgrade to premium account
- User profile
- Display herbs list
- Display specific herb
- Show the info of herb prediction
- History of herb prediction
- Un/Favorited the herb

## Base URL

Dev : `https://herb.azzic.xyz`

Prod : Comingsoon

### Register

Path : `/api/v1/accounts/register`

Method : `POST`

Header 

`Content-Type: application/json`

#### Data Field
- email
- username
- name
- password

```JSON
{   
    "username":"sahalaww",
    "email":"sahala@gmail.com", 
    "name":"sahala", 
    "password":"password",    
}
```
#### Response  

**- Succeed**

```JSON
{
    "status":"ok",
    "status_code":201 
}

```

**- Failed/Error**
```JSON
{
    "status": "failed",
    "status_code": code,
    "data": {
        "error": "message"
    }
}

```

### Login

Todo

### Herb List

Path : `/api/v1/herbs`

Path with pagination : `/api/v1/herbs?page=<int>&limit=<int>`

Method : `GET`

Querystring URI
- page = int
- limit = int

#### Response 

**Succeed, Without Pagination**
```JSON
{
    "status": "ok",
    "status_code": 200,
    "data": [
        {
            "uuid": "1",
            "name": "Name of Herb",
            "description": "Description 1",
            "efficacy": "content",
            "recipt": "content",
            "image": "https://www.google.com/chrome/static/images/homepage/homepage_hero_download_desktop.png",
            "created_at": "Wed, 19 May 2021 07:47:20 GMT"
        },
         {
            "uuid": "2",
            "name": "Name of Herb",
            "description": "Description 2",
            "efficacy": "content",
            "recipt": "content",
            "image": "https://www.google.com/chrome/static/images/homepage/homepage_hero_download_desktop.png",
            "created_at": "Wed, 19 May 2021 07:47:20 GMT"
        },
    ]
}
```

**Succeed, with pagination**

```JSON
{
    "status": "ok",
    "status_code": 200,
    "data": [
        {
            "uuid": "1",
            "name": "Name of Herb",
            "description": "Description 1",
            "efficacy": "content",
            "recipt": "content",
            "image": "https://www.google.com/chrome/static/images/homepage/homepage_hero_download_desktop.png",
            "created_at": "Wed, 19 May 2021 07:47:20 GMT"
        },
         {
            "uuid": "2",
            "name": "Name of Herb",
            "description": "Description 2",
            "efficacy": "content",
            "recipt": "content",
            "image": "https://www.google.com/chrome/static/images/homepage/homepage_hero_download_desktop.png",
            "created_at": "Wed, 19 May 2021 07:47:20 GMT"
        },
    ],
    "limit": 2,
    "page": 1,
    "total_page": 3
}
```



