## Instalación

### Via [Composer](https://getcomposer.org/download/)

> Dependencia

```php
{
   "require": {
     "culqi/culqi-php": "1.3.4"
   }
 }
```
 >  Comando de instalación

 ```bash
 $ composer install
```

 > Importacion de dependencia
 
```php
 require 'vendor/autoload.php';
```

### Manualmente 

> Clonarse el repositorio o bajarse el código fuente

```bash
git clone git@github.com:culqi/culqi-php.git
```

Ahora, incluir en la cabecera a ***culqi-php*** y también la dependencia [Requests](https://github.com/rmccue/requests). Debes hacer el llamado correctamente a la carpeta y/o archivo dependiendo de tu estructura.

```php
<?php
// Cargamos Requests y Culqi PHP
include_once dirname(__FILE__).'/libraries/Requests/library/Requests.php';
Requests::register_autoloader();
include_once dirname(__FILE__).'/libraries/culqi-php/lib/culqi.php';
```
