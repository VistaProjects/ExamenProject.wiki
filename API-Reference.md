# API Reference

| Parameter | Type     | Description                                             |
| :-------- | :------- | :------------------------------------------------------ |
| `item`    | `string` | **Required**. De tabel dat je wilt zoeken of alle items |


## Krijg alle items

```http
  GET /index.php?item=all
```
#### Response 

```json
{
    "card": {
        "testing": "<p>hoi rik</p>",
        "hello world": "<h1>Hello world!</h1>"
    },
    "navbar": {
        "navbar1": "<nav class=\"navbar navbar-expand-lg navbar-light bg-light\">   <a class=\"navbar-brand\" href=\"#\">Navbar</a>   <button class=\"navbar-toggler\" type=\"button\" data-toggle=\"collapse\" data-target=\"#navbarNavAltMarkup\" aria-controls=\"navbarNavAltMarkup\" aria-expanded=\"false\" aria-label=\"Toggle navigation\">     <span class=\"navbar-toggler-icon\"></span>   </button>   <div class=\"collapse navbar-collapse\" id=\"navbarNavAltMarkup\">     <div class=\"navbar-nav\">       <a class=\"nav-item nav-link active\" href=\"#\">Home <span class=\"sr-only\">(current)</span></a>       <a class=\"nav-item nav-link\" href=\"#\">Features</a>       <a class=\"nav-item nav-link\" href=\"#\">Pricing</a>       <a class=\"nav-item nav-link disabled\" href=\"#\" tabindex=\"-1\" aria-disabled=\"true\">Disabled</a>     </div>   </div> </nav>",
        "navbar2": "<!-- Image and text --> <nav class=\"navbar navbar-light bg-light\">   <a class=\"navbar-brand\" href=\"#\">     <img src=\"/docs/4.3/assets/brand/bootstrap-solid.svg\" width=\"30\" height=\"30\" class=\"d-inline-block align-top\" alt=\"\">     Bootstrap   </a> </nav>"
    },
    "success": true
}
```


## Krijg 1 item 

```http
  GET /index.php?item=card
```

#### Response

```json
{
    "card": {
        "testing": "<p>hoi rik</p>",
        "hello world": "<h1>Hello world!</h1>"
    },
    "success": true
}
```

## Als een item niet bestaat krijg je een error zoals dit

```http
  GET /index.php?item=faketable
```

```json
[
    {
      "success": false,
          "error": {
          "text": "Table 'duzenco.faketable' doesn't exist"
      }
    }
]
```