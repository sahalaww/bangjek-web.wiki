## UPDATE: 29-05-2021, 8:58
### Logs
```
Update typos on detail of herb enpoint
```
# Welcome to API Documentation

## Features
- Register
- Login
- Upgrade to premium account
- User profile
- Display herbs list
- Display specific herb
- Search Herb
- Show the info of herb prediction
- History of herb prediction
- Un/Favorited the herb

## Base URL

Dev : `https://herb.azzic.xyz`

Prod : `https://herb-bangjek-oiabruca3q-et.a.run.app/`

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

### Display specific herb

```Next version, API needs token to retrieve data (After login fixed)```

Path : `/api/v1/herb/<uuid>`

Method : `GET`

#### Response 

**Succeed**

```JSON
{
  "status": "ok",
  "status_code": 200,
  "data": {
    "uuid": "1",
    "name": "Bayam Hijau",
    "description": "Bayam merupakan salah satu jenis sayuran hijau yang banyak ditanam dan dikembangkan di Asia, termasuk Indonesia. Tak hanya baik untuk orang dewasa, sayuran ini juga baik dikonsumsi oleh bayi, anak-anak, ibu hamil, hingga lansia. Bayam dikenal sebagai sayuran rendah kalori dan kaya serat. Selain itu, bayam juga mengandung beragam nutrisi lain, seperti: Vitamin A, vitamin B kompleks, vitamin C, dan Vitamin E,Magnesium, Zat besi, Asam folat, Kalsium, Kalium, antioksidan, seperti lutein dan zeaxanthin.",
    "efficacy": " Meredakan peradangan,meningkatkan sistem kekebalan tubuh, mencegah anemia, menjaga kesehatan mata, menurunkan risiko penyakit kardiovaskular, menjaga kesehatan kulit, mencegah kanker, ",
    "recipt": "Cuci satu ikat daun dan batang bayam segar hingga bersih, lalu tumbuk hingga halus. Tambahkan garam halus seujung sendok teh sambil diaduk rata. Peras dan saring, lalu minum sekaligus. Lakukan pengobatan ini 2-3 kali dalam seminggu.",
    "image": "https://storage.googleapis.com/herb-bucket-2/images/1-AV-S-015.jpg",
    "tags": "anemia, mata, kulit, peradangan, kekebalan, kardiovaskular, kanker",
    "is_favorited": 0,
    "created_at": "Tue, 25 May 2021 14:57:47 GMT"
  }
}
```

### Search Herb
```
Next version, API needs token to retrieve data (After login fixed)
Still need optimize the query
```
Path : `/api/v1/search-herb`

Path with keyword : `/api/v1/search-herb?keyword=<str>page=<int>&limit=<int>`

Method : `GET`

Querystring URI
- keyword = str
- page = int
- limit = int

#### Response

**Succeed**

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
