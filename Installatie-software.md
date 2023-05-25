# Hoe moet je de software installeren? 

### Backend/Database

Het enige wat nodig is om de database te laten werken is de inforamtie te updaten in `backend/database.php`  
```php
$serverName = 'localhost';
$userName = 'root'; // De naam van de user
$userPassword = ''; // Het wachtwoord 
$dbName = 'duzenco'; // De naam van de database
```
Dus nu is de naam `duzenco` dus deze moet aangemaakt worden en de rest gaat automatisch

### Downloads

Eerst download de code met Github en unzip de zip file en plaats deze op locatie de webserver kan zien.
Daarna unzip de file en dan moet de het zo eruit zien

![pUS9eaN17NLAudZ](https://github.com/VistaProjects/ExamenProject/assets/38665815/56b39cad-beb1-4cae-a732-8080e733a4ed)
![tXdYgb5XkIhUvU4](https://github.com/VistaProjects/ExamenProject/assets/38665815/c6c7e5b6-bc3d-4be3-b445-fe67e10db5ee)

### Backend text aanpassen

Er staat nu `Index of /examenProject` en dat komt omdat hij in de examenProject folder zit  
Dit moet ook worden aangepast in de `database.php` file zoals volgt 
```php
$base_link = '/examenProject/backend/';
```
pas dit aan dat de naam matched met de root folder van de code dit is namelijk voor alle API en backend requests.

### Frontend text aanpassen

In de frondend code is een bestand `index.js`  
```js
var baselink = "http://localhost/examenproject/backend";
```

Dit moet wel worden aagepast naar de correcte link dat het naar de backend gaat dus de root folder / backend folder


## Als je alles hebt geïnstalleerd volg de stappen bij de "[Hoe moet je de admin panel gebruiken?](https://github.com/VistaProjects/ExamenProject/wiki/Hoe-moet-je-de-admin-panel-gebruiken%3F)"


