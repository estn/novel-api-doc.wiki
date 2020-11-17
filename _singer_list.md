## :tiger: 歌手列表

* **功能说明**     
    - 返回指定歌手下的全部数据

* **URL：** https://IP:PORT/media-app-api/v1/singer/list

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**
* 
    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | singerId     |Long|  |歌手ID|
    | current     |Integer| Y | 分页参数|
    | size     |Integer| Y | 每页大小|

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "msg":"succ",
        "data":{
            "singer":{
                "id":1,
                "createTime":1604469345000,
                "updateTime":1605593188000,
                "singerName":"masiwei1",
                "thumbnails":[
                    {
                        "type":"DEFAULT",
                        "url":"http://b1-q.mafengwo.net/s11/M00/2A/EE/wKgBEFuGl9qACJpRAAkaCjvBNww03.jpeg?imageView2%2F2%2Fw%2F700%2Fh%2F600%2Fq%2F90%7CimageMogr2%2Fstrip%2Fquality%2F90",
                        "width":700,
                        "height":525
                    }
                ],
                "languageId":4,
                "videoCount":47,
                "playlistCount":1
            },
            "page":{
                "records":[
                    {
                        "id":1,
                        "createTime":1605582316000,
                        "updateTime":1605582316000,
                        "singerId":1,
                        "targetId":1,
                        "targetType":"PLAYLIST",
                        "sequence":0,
                        "targetName":"Joji",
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
                        ]
                    }
                ],
                "total":48,
                "size":1,
                "current":1,
                "pages":48
            }
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | singer   |Singer|   | 歌手详情 |
    | records   |List<[Media](_vo_media)>|   | 详情列表 |


* **Singer** 
    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | id   |Long|   | 歌手ID |
    | singerName   |String|   | 歌手名称 |
    | thumbnails   |JSON|   | 封面图 |

    
