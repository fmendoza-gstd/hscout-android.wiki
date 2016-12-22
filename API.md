# Get Login

#### URL
`GET /login`

#### URL Params
<table>
   <thead> 
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>email</code></td>
            <td><code>string</code></td>
                <td>Indicates which sorts of issues to return. Can be one of:<br>* <code>assigned</code>: Issues assigned to you<br>* <code>created</code>: Issues created by you<br>* <code>mentioned</code>: Issues mentioning you<br>* <code>subscribed</code>: Issues you're subscribed to updates for<br>* <code>all</code>: All issues the authenticated user can see, regardless of participation or creation<br> Default: <code>assigned</code>
                </td>
        </tr>

<tr>
            <td><code>password</code></td>
            <td><code>string</code></td>
                <td>Indicates which sorts of issues to return. Can be one of:<br>* <code>assigned</code>: Issues assigned to you<br>* <code>created</code>: Issues created by you<br>* <code>mentioned</code>: Issues mentioning you<br>* <code>subscribed</code>: Issues you're subscribed to updates for<br>* <code>all</code>: All issues the authenticated user can see, regardless of participation or creation<br> Default: <code>assigned</code>
                </td>
        </tr>
    </tbody>
</table>

```json
{
    "id":1,
    "name":"Jorge",
    "lastname":"Romero",
    "email":"jorgerome@gmail.com",
    "img":"images/profile.jpg",
}
```

#### Error Response
`{'code': 20}`


# Get MailBoxs

#### URL
`GET /mailboxs`

#### URL Params
<table>
   <thead> 
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>idUser</code></td>
            <td><code>int</code></td>
                <td>Indicates which sorts of issues to return. Can be one of:<br>* <code>assigned</code>: Issues assigned to you<br>* <code>created</code>: Issues created by you<br>* <code>mentioned</code>: Issues mentioning you<br>* <code>subscribed</code>: Issues you're subscribed to updates for<br>* <code>all</code>: All issues the authenticated user can see, regardless of participation or creation<br> Default: <code>assigned</code>
                </td>
        </tr>
    </tbody>
</table>

```json
{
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
`{'code': 20}`





# Get List Mail

#### URL
`GET /listMails`

#### URL Params
<table>
   <thead> 
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>idMailBox</code></td>
            <td><code>int</code></td>
                <td>Indicates which sorts of issues to return. Can be one of:<br>* <code>assigned</code>: Issues assigned to you<br>* <code>created</code>: Issues created by you<br>* <code>mentioned</code>: Issues mentioning you<br>* <code>subscribed</code>: Issues you're subscribed to updates for<br>* <code>all</code>: All issues the authenticated user can see, regardless of participation or creation<br> Default: <code>assigned</code>
                </td>
        </tr>
    </tbody>
</table>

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
`{'code': 20}`


# Get List Conversation

#### URL
`GET /listConversation`

#### URL Params
<table>
   <thead> 
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>idMail</code></td>
            <td><code>int</code></td>
                <td>Indicates which sorts of issues to return. Can be one of:<br>* <code>assigned</code>: Issues assigned to you<br>* <code>created</code>: Issues created by you<br>* <code>mentioned</code>: Issues mentioning you<br>* <code>subscribed</code>: Issues you're subscribed to updates for<br>* <code>all</code>: All issues the authenticated user can see, regardless of participation or creation<br> Default: <code>assigned</code>
                </td>
        </tr>
    </tbody>
</table>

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
`{'code': 20}`