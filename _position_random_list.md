## :tiger: 随机版位数据

* **功能说明**     
    - 返回指定版位下的全部数据

* **URL：** https://IP:PORT/media-app-api/v1/position/random

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**
* 
    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | positionUuid     |String|  |版位UUID|
    | size     |Integer| Y | 每页大小|

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "msg":"succ",
        "data":{
            "positionRelations":[
                {
                    "id":21,
                    "createTime":1608517916000,
                    "updateTime":1608517916000,
                    "positionId":1,
                    "targetId":42,
                    "targetType":"VIDEO",
                    "sequence":5777829,
                    "targetName":"joji - in tongues (FULL EP VISUAL)",
                    "thumbnails":[
                        {
                            "type":"DEFAULT",
                            "url":"https://i.ytimg.com/vi/kU7LF5mYZkw/default.jpg",
                            "width":120,
                            "height":90
                        },
                        {
                            "type":"HIGH",
                            "url":"https://i.ytimg.com/vi/kU7LF5mYZkw/hqdefault.jpg",
                            "width":480,
                            "height":360
                        },
                        {
                            "type":"MAXRES",
                            "url":"https://i.ytimg.com/vi/kU7LF5mYZkw/maxresdefault.jpg",
                            "width":1280,
                            "height":720
                        },
                        {
                            "type":"MEDIUM",
                            "url":"https://i.ytimg.com/vi/kU7LF5mYZkw/mqdefault.jpg",
                            "width":320,
                            "height":180
                        },
                        {
                            "type":"STANDARD",
                            "url":"https://i.ytimg.com/vi/kU7LF5mYZkw/sddefault.jpg",
                            "width":640,
                            "height":480
                        }
                    ],
                    "youtubeVideoId":"kU7LF5mYZkw",
                    "duration":989
                }
            ],
            "position":{
                "id":1,
                "createTime":1608517870000,
                "updateTime":1608517870000,
                "appId":1,
                "positionName":"测试版位1",
                "positionUuid":"6450767e-dd0d-ee2e-b215-c7645300bca5",
                "positionType":"VIDEO",
                "count":51
            }
        }
    }


    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | position   |Position|   | 版位详情 |
    | positionRelations   |List<[Media](_vo_media)>|   | 详情列表 |


* **Position** 
    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | id   |Long|   | 版位ID |
    | appId   |Long|   | 版位所属APP |
    | positionName   |String|   | 版位名称 |
    | positionUuid   |String|   | 版位UUID |
    | positionType   |String|   | 版位类型 |
    | positionType   |String|   | 版位类型 <ul><li>VIDEO 视频</li><li>PLAYLIST 播放列表</li><li>SINGER 歌手</li></ul>|

    
