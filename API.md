# Get Conversations
Write a Markdown file that describes your REST API -- with some light conventions (see "Conventions" below) to structure to your 
doc file. E.g.:

# Get Login
Description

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