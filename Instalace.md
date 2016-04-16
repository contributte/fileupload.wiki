## Registrace
Do vašeho bootstrap souboru stačí přidat následující řádku:
```php
Zet\FileUpload\FileUploadControl::register($container);
```

## Skripty a styly
### Přesun souborů
Jelikož komponenta využívá externí soubory a styly pro fileupload, je potřeba přesunout ze zdrojové složky komponenty obsah složky WWW do složky WWW ve vašem projektu.

### Načtení skriptů a stylů
Na libovolném místě, dle potřeby, stačí zavolat následující dvě funkce pro načtení CSS stylů a skriptů.
```
{\Zet\FileUpload\FileUploadControl::getStyleSheet($basePath)}
{\Zet\FileUpload\FileUploadControl::getScripts($basePath)}
``` 

_Poznámka: Soubor s knihovnou jQuery musí být načtený ještě před formulářem, který využívá komponentu._