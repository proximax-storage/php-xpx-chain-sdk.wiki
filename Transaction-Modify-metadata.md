
### Modify metadata transactions

Metadata is a feature of ProximaX Catapult, which allows to attach some
data in format of maps `map[string]string`. Metadata can be attached
to `Address`, `Mosaic`, and `Namespace`.


#### Attach metadata to Address

This is done via a **ModifyMetadataTransaction()**.

- Following parameters are required:
  - **Address** - address to attach metadata
  - **Metadata Modifications** - an array of Metadata Modification which consists of:
    - MetadataModificationType - type of modification. Supported types:
      - `MetadataModificationType::ADD`
      - `MetadataModificationType::REMOVE`
    - Metadata key
    - Metadata value

```php
<?php
    require "vendor/autoload.php";

    use Proximax\Model\Transaction\ModifyMetadataTransaction;
    use Proximax\Model\Deadline;
    use Proximax\Model\Account;
    use Proximax\Sdk\Transaction;
    use Proximax\Model\Config;
    use Proximax\Infrastructure\Network;
    use Proximax\Model\MetadataModification;
    use Proximax\Model\MetadataModificationType;

    $config = new Config;
    $network = new Network;
  
    $baseUrl = "http://localhost:3000";
    $wsReconnectionTimeout = 5000;
    $networkType = Network::getIdfromName("MijinTest");
    if ($networkType){
        $config = $config->NewConfig($baseUrl,$networkType,$wsReconnectionTimeout);
    }

    $privateKey = "760B7E531925FAB015349C12093943E86FBFBE5CB831F14447ED190EC10F6B1B";

    $account = (new Account)->newAccountFromPrivateKey($privateKey,$networkType);

    $generationHash = "7B631D803F912B00DC0CBED3014BBD17A302BA50B99D233B9C2D9533B842ABDF";

    $modifyMetadata = new ModifyMetadataTransaction(
        new Deadline(1),
        $account->getPublicAccount()->getAddress(),
        array(
            new MetadataModification(
                MetadataModificationType::ADD,
                "my_key_name",
                "my_data"
            )
        ),
        $networkType
    );
    $modifyMetadata->createForAddress();
    
    $signed = $account->sign($modifyMetadata,$generationHash);
    var_dump($signed);
    $transaction = new Transaction;
    $transaction->AnnounceTransaction($config, $signed);
?>
```

#### Attach metadata to Mosaic

This is done via a **ModifyMetadataTransaction()**.

- Following parameters are required:
  - **Mosaic ID** - mosaic identifier to attach metadata
  - **Metadata Modifications** - an array of Metadata Modification which consists of:
    - MetadataModificationType - type of modification. Supported types:
      - `MetadataModificationType::ADD`
      - `MetadataModificationType::REMOVE`
    - Metadata key
    - Metadata value

```php
<?php
    require "vendor/autoload.php";

    use Proximax\Model\Transaction\ModifyMetadataTransaction;
    use Proximax\Model\Deadline;
    use Proximax\Model\Account;
    use Proximax\Sdk\Transaction;
    use Proximax\Model\Config;
    use Proximax\Infrastructure\Network;
    use Proximax\Model\MetadataModification;
    use Proximax\Model\MetadataModificationType;
    use Proximax\Model\MosaicId;

    $config = new Config;
    $network = new Network;
  
    $baseUrl = "http://localhost:3000";
    $wsReconnectionTimeout = 5000;
    $networkType = Network::getIdfromName("MijinTest");
    if ($networkType){
        $config = $config->NewConfig($baseUrl,$networkType,$wsReconnectionTimeout);
    }

    $privateKey = "760B7E531925FAB015349C12093943E86FBFBE5CB831F14447ED190EC10F6B1B";

    $account = (new Account)->newAccountFromPrivateKey($privateKey,$networkType);

    $generationHash = "7B631D803F912B00DC0CBED3014BBD17A302BA50B99D233B9C2D9533B842ABDF";

    $modifyMetadata = new ModifyMetadataTransaction(
        new Deadline(1),
        new MosaicId(array(2227523919,1484419338)),
        array(
            new MetadataModification(
                MetadataModificationType::ADD,
                "my_key_name",
                "my_data"
            )
        ),
        $networkType
    );
    $modifyMetadata->createForMosaic();
    
    $signed = $account->sign($modifyMetadata,$generationHash);
    var_dump($signed);
    $transaction = new Transaction;
    $transaction->AnnounceTransaction($config, $signed);
?>
```

#### Attach metadata to Namespace

This is done via a **ModifyMetadataTransaction()**.

- Following parameters are required:
  - **Namespace Id** - namespace identifier for metadata to add
  - **Metadata Modifications** - an array of Metadata Modification which consists of:
    - MetadataModificationType - type of modification. Supported types:
      - `MetadataModificationType::ADD`
      - `MetadataModificationType::REMOVE`
    - Metadata key
    - Metadata value

```php
<?php
    require "vendor/autoload.php";

    use Proximax\Model\Transaction\ModifyMetadataTransaction;
    use Proximax\Model\Deadline;
    use Proximax\Model\Account;
    use Proximax\Sdk\Transaction;
    use Proximax\Model\Config;
    use Proximax\Infrastructure\Network;
    use Proximax\Model\MetadataModification;
    use Proximax\Model\MetadataModificationType;
    use Proximax\Model\NamespaceId;

    $config = new Config;
    $network = new Network;
  
    $baseUrl = "http://localhost:3000";
    $wsReconnectionTimeout = 5000;
    $networkType = Network::getIdfromName("MijinTest");
    if ($networkType){
        $config = $config->NewConfig($baseUrl,$networkType,$wsReconnectionTimeout);
    }

    $privateKey = "760B7E531925FAB015349C12093943E86FBFBE5CB831F14447ED190EC10F6B1B";

    $account = (new Account)->newAccountFromPrivateKey($privateKey,$networkType);

    $generationHash = "7B631D803F912B00DC0CBED3014BBD17A302BA50B99D233B9C2D9533B842ABDF";

    $modifyMetadata = new ModifyMetadataTransaction(
        new Deadline(1),
        new NamespaceId(array(3020295898,2840468446)),
        array(
            new MetadataModification(
                MetadataModificationType::ADD,
                "my_key_name",
                "my_data"
            )
        ),
        $networkType
    );
    $modifyMetadata->createForNamespace();
    
    $signed = $account->sign($modifyMetadata,$generationHash);
    var_dump($signed);
    $transaction = new Transaction;
    $transaction->AnnounceTransaction($config, $signed);
?>
```
