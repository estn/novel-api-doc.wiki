## :tiger: 版位列表

* **功能说明**     
    - 返回指定版位下的全部数据

* **URL：** https://IP:PORT/media-app-api/v1/position/list

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**
* 
    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | positionUuid     |String| Y |版位UUID|
    | orderField     |String|  |排序规则<ul><li>sequence 默认值热度降序</li><li>id 主键ID降序</li><li>create_time 创建时间降序</li></ul> |
    | current     |Integer| Y | 分页参数|
    | size     |Integer| Y | 每页大小|

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "msg":"succ",
        "data":{
            "position":{
                "id":4,
                "createTime":1604997223000,
                "updateTime":1604997223000,
                "appId":5,
                "positionName":"邓丽君-推荐",
                "positionUuid":"db1892de-fc3f-a4dd-1422-21491fae82fd",
                "positionType":"VIDEO",
                "count":2
            },
            "page":{
                "records":[
                    {
                        "id":37,
                        "createTime":1605596972000,
                        "updateTime":1605596972000,
                        "positionId":4,
                        "targetId":47,
                        "targetType":"VIDEO",
                        "sequence":0,
                        "targetName":"Joji & Jackson Wang - Walking ft. Swae Lee & Major Lazer (Official Video)",
                        "thumbnails":[
                            {
                                "type":"DEFAULT",
                                "url":"https://i.ytimg.com/vi/pz1ztvu77FM/default.jpg",
                                "width":120,
                                "height":90
                            },
                            {
                                "type":"HIGH",
                                "url":"https://i.ytimg.com/vi/pz1ztvu77FM/hqdefault.jpg",
                                "width":480,
                                "height":360
                            },
                            {
                                "type":"MAXRES",
                                "url":"https://i.ytimg.com/vi/pz1ztvu77FM/maxresdefault.jpg",
                                "width":1280,
                                "height":720
                            },
                            {
                                "type":"MEDIUM",
                                "url":"https://i.ytimg.com/vi/pz1ztvu77FM/mqdefault.jpg",
                                "width":320,
                                "height":180
                            },
                            {
                                "type":"STANDARD",
                                "url":"https://i.ytimg.com/vi/pz1ztvu77FM/sddefault.jpg",
                                "width":640,
                                "height":480
                            }
                        ],
                        "youtubeVideoId":"pz1ztvu77FM"
                    }
                ],
                "total":3,
                "size":20,
                "current":1,
                "pages":1
            }
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | position   |Position|   | 版位详情 |
    | records   |List<[Media](_vo_media)>|   | 详情列表 |


* **Position** 
    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | id   |Long|   | 版位ID |
    | appId   |Long|   | 版位所属APP |
    | positionName   |String|   | 版位名称 |
    | positionUuid   |String|   | 版位UUID |
    | positionType   |String|   | 版位类型 |
    | positionType   |String|   | 版位类型 <ul><li>VIDEO 视频</li><li>PLAYLIST 播放列表</li><li>SINGER 歌手</li></ul>|

    
