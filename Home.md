Welcome to the hscout-android wiki!

# Get Login
Description

#### URL
`GET /login`

#### URL Params
    String email
    String password


#### Success Response
```json
{
    "id":1,
    "name":"Jorge",
    "lastname":"Romero",
    "email":"jorgerome@gmail.com",
    "img":"images/profile.jpg",
    "listMailBoxes":{
        "mailBox":{
            "id":1,
            "title":"Desarrollo",
            "user":{
                "id":3,
                "name":"Gabriel",
                "lastName":"Vazquez",
                "email":"agvazquez@hotmail.com"
            }
        },
        "mailBox":{
            "id":2,
            "title":"Ventas",
            "user":{
                "id":"4",
            	"name":"Robert",
                "lastName":"Gaitan",
            	"email":"rGaitan@hotmail.com"
            }
        },
        "mailBox":{
            "id":5,
            "title":"Planeacion",
            "user":{
                "id":5,
                "name":"Miguel",
                "lastName":"Piña",
            	"email":"piña@hotmail.com"
            }
        }
    }
}
```

#### Error Response
{"code": 20}

# Get List Mail
Description

#### URL
`GET /listMails`

#### URL Params
    int idMailBox

#### Success Response
```json
{
   "listMails":{
        "mail":{
            "user":{
                "id":"3",
                "name":"Gabriel",
            	"lastName":"Vazquez",
                "email":"agvazquez@hotmail.com"
            },
            "subject":"Problemas con conexion",
            "date":"Jul 19",
            "time":"13:40pm",
            "listTags":{
                "tag":{
                    "id":"1",
                    "name":"Follow",
                    "color":"#0047D6"
                },
            	"tag":{
                    "id":"2",
                    "name":"Error",
                    "color":"#8847D6"
                }
            },
            "statusAssigned":{
                "id":"1",
                "type":"Unassigned"
            },
            "statusConversation":{
                "id":"3",
                "type":"Closed"
            }
        },
        "mail":{
            "user":{
                "id":"4",
                "name":"Robert",
                "lastName":"Gaitan",
            	"email":"rGaitan@hotmail.com"
            },
            "subject":"Detalles con contrato",
            "date":"Jul 16",
            "time":"16:34pm",
            "listTags":{
                "tag":{
                    "id":"1",
                    "name":"Follow",
                    "color":"#0047D6"
                },
                "tag":{
                    "id":"2",
                    "name":"Details",
                    "color":"#8847D6"
                },
                "tag":{
                    "id":"3",
                    "name":"Sale",
                    "color":"#F1F1F1"
                }
            },
            "statusAssigned":{
                "id":"1",
                "type":"Unassigned"
            },
            "statusConversation":{
                "id":"3",
                "type":"Closed"
            }
        }
    }
}
```

#### Error Response
{"success": "fails"}


# Get List Conversation
Description

#### URL
`GET /listConversation`

#### URL Params
    String idMails


#### Success Response
```json
{
    "listConversations":{
        "conversation":{
            "id":37,
            "user":{
                "id":"3",
                "name":"Gabriel",
                "lastName":"Vazquez",
                "email":"agvazquez@hotmail.com"
            },
            "date":"Jul 19",
            "time":"13:40pm",
            "message":"nfkdvdnvdnmdmndlddnfdkfh fhdcbdmcdc"
        },
    	"conversation":{
            "id":37,
            "user":{
                "id":"4",
                "name":"Robert",
                "lastName":"Gaitan",
                "email":"rGaitan@hotmail.com"
            },
            "date":"Jul 29",
            "time":"19:40pm",
            "message":"nfkdvdnvdnmdmndlddnfdkfh fhdcbdmcdc"
        }
    }
}
```

#### Error Response
{"success": "fails"}


