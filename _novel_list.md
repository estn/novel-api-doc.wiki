## :tiger: 小说列表

* **功能说明**     
    - 返回指定分类下的小说列表 

* **URL：** https://IP:PORT/novel-user-api/v1/novel/list

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | categoryId     |Long|  | 分类ID|
    | tagType     |String|  | <ul><li>HOT 热门</li><li>NEW 新书</li><li>END 完结</li></ul>|
    | current     |Integer| Y | 分页参数|
    | size     |Integer| Y | 每页大小|

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "records":[
                {
                    "siteId":63,
                    "name":"电子竞技一胜者为王",
                    "author":"观众老爷",
                    "intro":"电子竞技，菜是原罪。败者为寇，胜者为王。“请问，在当时那种濒临绝境的情况下，你和队里的其他选手是怎么想的呢？”“永不言弃。”",
                    "postDate":"2019-11-29 17:20:26",
                    "cover":"http://muxue.org/public/cover/eb/dc/3a/ebdc3a3399e81199c4f3b5337955a46d.jpg",
                    "categoryName":"军事科幻",
                    "isOver":0,
                    "lastUpdate":"2019-11-29 17:20:26",
                    "lastChapterId":0,
                    "lastChapterName":"",
                    "novelId":3855
                }
            ],
            "total":166,
            "size":1,
            "current":1,
            "pages":166
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | records   |List<[SearchInfo](_vo_info)>|   | 小说详情列表 |
    
