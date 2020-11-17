## :tiger: 播放列表

* **功能说明**     
    - 返回指定播放列表下的全部数据

* **URL：** https://IP:PORT/media-app-api/v1/playlist/list

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**
* 
    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | playlistId     |Long|  |播放列表ID    |
    | current     |Integer| Y | 分页参数|
    | size     |Integer| Y | 每页大小|

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "msg":"succ",
        "data":{
            "playlist":{
                "id":1,
                "createTime":1605582317000,
                "updateTime":1605592623000,
                "source":"YOUTUBE",
                "status":"ONLINE",
                "youtubePlaylistId":"PLhrG05fbuPKcTthtUcEh_Y7nUW8e7Wjjw",
                "title":"Joji",
                "description":"",
                "thumbnails":[
                    {
                        "type":"DEFAULT",
                        "url":"https://i.ytimg.com/vi/RrtkU7i0qD8/default.jpg",
                        "width":120,
                        "height":90
                    },
                    {
                        "type":"HIGH",
                        "url":"https://i.ytimg.com/vi/RrtkU7i0qD8/hqdefault.jpg",
                        "width":480,
                        "height":360
                    },
                    {
                        "type":"MAXRES",
                        "url":"https://i.ytimg.com/vi/RrtkU7i0qD8/maxresdefault.jpg",
                        "width":1280,
                        "height":720
                    },
                    {
                        "type":"MEDIUM",
                        "url":"https://i.ytimg.com/vi/RrtkU7i0qD8/mqdefault.jpg",
                        "width":320,
                        "height":180
                    },
                    {
                        "type":"STANDARD",
                        "url":"https://i.ytimg.com/vi/RrtkU7i0qD8/sddefault.jpg",
                        "width":640,
                        "height":480
                    }
                ],
                "channelId":"UCZW5lIUz93q_aZIkJPAC0IQ",
                "channelTitle":"88rising",
                "videoCount":10,
                "lastUpdateTime":1605582316000,
                "languageName":"英语",
                "singerName":"masiwei1"
            },
            "page":{
                "records":[
                    {
                        "id":129,
                        "createTime":1605595227000,
                        "updateTime":1605595227000,
                        "playlistId":1,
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
                "total":8,
                "size":1,
                "current":1,
                "pages":8
            }
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | playlist   |Playlist|   | 播放列表详情 |
    | records   |List<[Media](_vo_media)>|   | 详情列表 |

* **Playlist** 
    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | id   |Long|   | 版位ID |
    | source   |String|   | 播放列表来源<ul><li>YOUTUBE</li><li>OWN列表</li></ul> |
    | status   |String|   | 状态 <ul><li>OFFLINE 已下线</li><li>ONLINE 已上线</li></ul>|
    | youtubePlaylistId   |String|   | youtube侧播放列表ID |
    | title   |String|   | 标题 |
    | description   |String|   | 描述|
    | thumbnails   |JSON|   | 图集|
