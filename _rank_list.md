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
                    "siteId":75,
                    "name":"最后一个摸金校尉",
                    "author":"刘十八",
                    "intro":"男人的烦恼是陪女人逛街；女人的快乐是让男人洗碗。有格调的男人还有第三个选择，可以拉着女人来看这本书，你们将食不知味，夜不能寐，至少可以忘记洗碗————一个盗墓人推动了这个世界崛起，铸就时代传奇；而这个时代的人，亲眼见证了这个奇迹……故事，要从千年古村刘家屯开始说起，那一天惊雷四起、天生异象，活人倒地、死人翻身——2018年度的盗墓挖宝类独门妖书——舍我其谁、非它莫属！",
                    "postDate":1575760504000,
                    "cover":"http://muxue.org/public/cover/19/80/f2/1980f204b46bb690c0c6edab5e10a161.jpg",
                    "categoryId":6,
                    "categoryName":"奇幻频道",
                    "isOver":0,
                    "lastUpdate":1575760506000,
                    "lastChapterId":1630,
                    "lastChapterName":"第1618章 打败我 你就能说服我",
                    "novelId":4814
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


