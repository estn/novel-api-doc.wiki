## :tiger: 搜索小说

* **功能说明**     
    - 搜索小说  

* **URL：** https://IP:PORT/novel-user-api/v1/novel/search

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | keyword     |String|  | 搜索关键字|
    | current     |Integer| Y | 分页参数|
    | size     |Integer| Y | 每页大小|

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":[
            {
                "siteId":71,
                "name":"龙王归来（王浪林雅琪）",
                "author":"凉皮不加糖",
                "intro":"我叫王浪，成王败寇的王，浪子回头的浪！！！",
                "postDate":1575596789000,
                "cover":"http://muxue.org/public/cover/6c/69/20/6c6920e32d9466197c26035e83e22309.jpg",
                "categoryId":4,
                "categoryName":"武侠修真",
                "isOver":0,
                "lastUpdate":1575697960000,
                "lastChapterId":1784,
                "lastChapterName":"第1798章 臊子面（大结局）",
                "novelId":4327
            }
        ]
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |List<[SearchInfo](_vo_info)>|   | 小说详情列表 |
    
