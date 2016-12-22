# Get Login
Description
Write a Markdown file that describes your REST API -- with some light conventions (see "Conventions" below) to structure to your 
doc file. E.g.:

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

#### Data Params
--If making a post request, what should the body payload look like? URL Params rules apply here too.--

#### Success Response
--What should the status code be on success and is there any returned data? This is useful when people need to to know what their callbacks should expect--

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
`{'code': 20}`

#### Sample Call
--Just a sample call to your endpoint in a runnable format ($.ajax call or a curl request) - this makes life easier and more predictable.--

#### Notes
--This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here.--


# Get List Mail
Description
Write a Markdown file that describes your REST API -- with some light conventions (see "Conventions" below) to structure to your 
doc file. E.g.:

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

#### Data Params
--If making a post request, what should the body payload look like? URL Params rules apply here too.--

#### Success Response
--What should the status code be on success and is there any returned data? This is useful when people need to to know what their callbacks should expect--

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

#### Sample Call
--Just a sample call to your endpoint in a runnable format ($.ajax call or a curl request) - this makes life easier and more predictable.--

#### Notes
--This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here.--


# Get List Conversation
Description
Write a Markdown file that describes your REST API -- with some light conventions (see "Conventions" below) to structure to your 
doc file. E.g.:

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

#### Data Params
--If making a post request, what should the body payload look like? URL Params rules apply here too.--

#### Success Response
--What should the status code be on success and is there any returned data? This is useful when people need to to know what their callbacks should expect--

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

#### Sample Call
--Just a sample call to your endpoint in a runnable format ($.ajax call or a curl request) - this makes life easier and more predictable.--

#### Notes
--This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here.--