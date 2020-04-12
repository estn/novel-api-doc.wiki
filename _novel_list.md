## :tiger: 小说列表

* **功能说明**     
    - 返回指定分类下的小说列表 

* **URL：** https://IP:PORT/novel-user-api/v1/novel/list

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | categoryId     |Long|  | 分类ID(不传表示获取全部分类)|
    | tagType     |String|  | <ul><li>HOT 热门</li><li>NEW 新书</li><li>SERIAL 连载</li><li>END 完结</li></ul>|
    | current     |Integer| Y | 分页参数|
    | size     |Integer| Y | 每页大小|

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "records":[
                {
                    "name":"网游之剧毒",
                    "siteId":1,
                    "categoryId":5,
                    "categoryName":"网游小说",
                    "author":"黑乎乎的老妖",
                    "description":"这是一个意外地被捧为高手的胖子，为了保持所谓的高手形象，不得不开始装逼的故事…………………………继《网游之最强房东》后，本人的第二本书，欢迎收藏养肥。另：对本书主角不喜，请勿入，谢谢",
                    "cover":"https://www.zwdu.com/files/article/image/7/7600/7600s.jpg",
                    "ending":true,
                    "lastUpdateTime":1346428517000,
                    "lastChapterIndex":686,
                    "lastChapterName":"完本感言（请看看）",
                    "status":"ONLINE",
                    "novelId":44
                }
            ],
            "total":3,
            "size":1,
            "current":1,
            "pages":3
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | records   |List<[Novel](_vo_novel)>|   | 小说详情列表 |
    
