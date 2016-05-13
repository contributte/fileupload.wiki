Zaregistrovanou komponentu lze pak snadno použít zavolám metody *addFileUpload()*.
```php
protected function createComponentMyForm() {
	$form = new \Nette\Application\UI\Form;
	$form->addFileUpload("uploader");

	return $form;
}
```
Metoda *addFileUpload()* má jeden povinný parametr a to název. Dále ovšem nabízí další dva nepovinné parametry - *maximální počet souborů* a *maximální velikosti souboru*.

Maximální velikosti souboru lze předat ve formátu **3M** nebo **500K**. Pokud maximální velikost není nastavena, bude načtena maximální velikost souboru pro upload z php.ini.

## Zpracování
Nahrané soubory lze pak snadno získat při zpracování formuláře z pole **$values**. Prvek vrací pole přesně takových hodnot, které vrací metoda **save()** UploadModelu.

## Settery
```php
FileUploadControl::setMaxFiles(25); // Nastaví maximální počet souborů.
FileUploadControl::setMaxFileSize("2M"); // Nastaví maximální velikost souboru. V tomto případě 2MB.
FileUploadControl::setUploadModel('\Model\File\UploadModel'); // Nastaví vlastní upload model.
FileUploadControl::setFileFilter('\Zet\FileUpload\Filter\ImageFilter'); // Nastaví omezení nahrávaní souborů na určené typy. Lze zapsat stringem vlastní třídu nebo použít konstanty FileUploadControl.
```