## :tiger: 排行榜

* **功能说明**     
    - 小说排行榜  

* **URL：** https://IP:PORT/novel-user-api/v1/recommend/rank

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数** 
  
    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | topType     |String|  | <ul><li>WEEK 周排行榜</li><li>MONTH 月排行榜</li><li>ALL 全部</li></ul>|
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
                    "name":"龙王归来",
                    "author":"凉皮不加糖",
                    "intro":"我叫王浪，成王败寇的王，浪子回头的浪！！！",
                    "postDate":"2019-11-24 16:59:22",
                    "cover":"http://muxue.org/public/cover/6c/69/20/6c6920e32d9466197c26035e83e22309.jpg",
                    "isOver":0,
                    "lastUpdate":"2019-11-28 10:17:20",
                    "lastChapterId":1775,
                    "lastChapterName":"第1789章 不能死",
                    "novelId":4
                }
            ],
            "total":3872,
            "size":1,
            "current":1,
            "pages":3872
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | records   |List<[SearchInfo](_vo_info)>|   | 小说详情列表 |


