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
                    "siteId":71,
                    "name":"网游之瞬发法师",
                    "author":"祎辉",
                    "intro":"《第二世界》，全新的虚拟网游，以百分之百自由度、百分之百真实度为口号，强势登录各国服务器，势必打造-人类第二世界。在周凌被兄弟带进了游戏，选择了法师职业后，他发现自己的法术竟然能瞬发！当别人还在吟唱火球术的时候，他的火球已经呼在了对方的脸上；当别人被数个战士保护在中心，施展大范围技能炎爆流星等待读秒时，他的炎爆流星已经将对方吞没。你举报我开挂？不不不，我只是手速比你们快而已，我并没有开挂！（ps：西幻风、有女主）",
                    "postDate":1575212735000,
                    "cover":"http://muxue.org/public/cover/68/ef/24/68ef24590f6ce7fc90865fb4f30f1428.jpg",
                    "categoryId":7,
                    "categoryName":"军事科幻",
                    "isOver":0,
                    "lastUpdate":1576647044000,
                    "lastChapterId":307,
                    "lastChapterName":"第三百零五章：重色轻友",
                    "novelId":29
                }
            ],
            "total":233,
            "size":1,
            "current":1,
            "pages":233
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | records   |List<[SearchInfo](_vo_info)>|   | 小说详情列表 |
    
