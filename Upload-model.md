Komponenta nabízí vlastní možnost zpracování uploadu souboru. K tomuto účelu zde slouží tzv. UploadModel. Komponenta v základu využívá vlastní UploadModel, který ovšem soubory fyzicky neukládá na server.

## Interface
Vlastní UploadModel musí implementovat rozhraní \Zet\FileUpload\Model\IUploadModel.
```php
namespace Zet\FileUpload\Model;

/**
 * Interface IUploadController
 * @author Zechy <email@zechy.cz>
 * @package Zet\FileUpload\Model
 */
interface IUploadModel {

	/**
	 * Uložení nahraného souboru.
	 * @param \Nette\Http\FileUpload $file
	 * @return mixed Vlastní navrátová hodnota.
	 */
	public function save(\Nette\Http\FileUpload $file);

	/**
	 * Zpracování požadavku o smazání souboru.
	 * @param $uploaded Hodnota navrácená funkcí save.
	 */
	public function remove($uploaded);

}
```

Interface poskytuje dvě hlavní metody - save a remove. Save se volá při nahrávání souboru na server, od této metody se očekává libovolná návratová hodnota, která bude poté navrácena při získávání hodnoty pole při zpracování formuláře.

Metoda remove je k odstranění souboru po nahrání, jejím parametrem je hodnota, která byla navrácena funkcí save.

## Nastavení modelu
Vlastní modelovou třídu pro upload lze zadat funkci register v bootstrap.php. Jelikož komponenta pracuje s DI containerem, lze předat libovolnou zaregistrovanou službu.
```php
Zet\FileUpload\FileUploadControl::register($container, '\Model\File\UploadModel');
```