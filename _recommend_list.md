## :tiger: 推荐列表

* **功能说明**     
    - 推荐小说  

* **URL：** https://IP:PORT/novel-user-api/v1/recommend/list

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数** 
  
    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | current     |Integer| Y | 分页参数|
    | size     |Integer| Y | 每页大小|

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "records":[
                {
                    "siteId":71,
                    "name":"不灭武尊",
                    "author":"梁家三少",
                    "intro":"一门被视为垃圾的功法，一个被同门视作废人的修炼狂人，在得到一枚阴阳玉佩之后，一切将彻底改变。十倍修炼度，令古飞一再突破武道极限，千百年来已被人认定的铁律",
                    "postDate":1575212565000,
                    "cover":"http://muxue.org/public/cover/7a/9f/1f/7a9f1f41202f54ce188ed006fee9dee7.jpg",
                    "categoryId":1,
                    "categoryName":"奇幻频道",
                    "isOver":0,
                    "lastUpdate":1576087585000,
                    "lastChapterId":5110,
                    "lastChapterName":"第五千二百零九章 拔不出的战矛",
                    "novelId":1
                }
            ],
            "total":5681,
            "size":1,
            "current":1,
            "pages":5681
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | records   |List<[SearchInfo](_vo_info)>|   | 小说详情列表 |


