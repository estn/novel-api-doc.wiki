## :tiger: 媒体库列表

* **功能说明**     
    - 返回指定频道下的内容

* **URL：** https://IP:PORT/media-app-api/v1/media/list

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | channelId     |Long|  | 应用频道ID|
    | current     |Integer| Y | 分页参数|
    | size     |Integer| Y | 每页大小|

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "msg":"succ",
        "data":{
            "records":[
                {
                    "id":136,
                    "channelId":7,
                    "channelName":"媒体库-首页",
                    "targetId":9,
                    "targetType":"PLAYLIST",
                    "sequence":0,
                    "title":"Higher Brothers - Five Stars (Full Album)",
                    "description":"",
                    "thumbnails":[
                        {
                            "type":"DEFAULT",
                            "url":"https://i.ytimg.com/vi/QrFagM58ang/default.jpg",
                            "width":120,
                            "height":90
                        },
                        {
                            "type":"HIGH",
                            "url":"https://i.ytimg.com/vi/QrFagM58ang/hqdefault.jpg",
                            "width":480,
                            "height":360
                        },
                        {
                            "type":"MAXRES",
                            "url":"https://i.ytimg.com/vi/QrFagM58ang/maxresdefault.jpg",
                            "width":1280,
                            "height":720
                        },
                        {
                            "type":"MEDIUM",
                            "url":"https://i.ytimg.com/vi/QrFagM58ang/mqdefault.jpg",
                            "width":320,
                            "height":180
                        },
                        {
                            "type":"STANDARD",
                            "url":"https://i.ytimg.com/vi/QrFagM58ang/sddefault.jpg",
                            "width":640,
                            "height":480
                        }
                    ],
                    "videoCount":48
                },
                {
                    "id":129,
                    "channelId":7,
                    "channelName":"媒体库-首页",
                    "targetId":31,
                    "targetType":"VIDEO",
                    "sequence":0,
                    "title":"Suboi Live on ASIA RISING FOREVER",
                    "description":"Suboi performing",
                    "thumbnails":[
                        {
                            "type":"DEFAULT",
                            "url":"https://i.ytimg.com/vi/A5fxwVGfcoQ/default.jpg",
                            "width":120,
                            "height":90
                        },
                        {
                            "type":"HIGH",
                            "url":"https://i.ytimg.com/vi/A5fxwVGfcoQ/hqdefault.jpg",
                            "width":480,
                            "height":360
                        },
                        {
                            "type":"MAXRES",
                            "url":"https://i.ytimg.com/vi/A5fxwVGfcoQ/maxresdefault.jpg",
                            "width":1280,
                            "height":720
                        },
                        {
                            "type":"MEDIUM",
                            "url":"https://i.ytimg.com/vi/A5fxwVGfcoQ/mqdefault.jpg",
                            "width":320,
                            "height":180
                        },
                        {
                            "type":"STANDARD",
                            "url":"https://i.ytimg.com/vi/A5fxwVGfcoQ/sddefault.jpg",
                            "width":640,
                            "height":480
                        }
                    ],
                    "duration":370,
                    "publishedAt":1589810404000,
                    "viewCount":27816,
                    "likeCount":1309,
                    "favoriteCount":0,
                    "commentCount":88
                }
            ],
            "total":10,
            "size":2,
            "current":4,
            "pages":5
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | records   |List<[Media](_vo_media)>|   | 媒体详情 |
    
