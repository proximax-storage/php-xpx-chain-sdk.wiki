
### Get Metadata info for Address

- Following parameters required:
  - **Address** - address to get account properties from

```php
<?php
    require "vendor/autoload.php";

    use Proximax\Sdk\Metadata;
    use Proximax\Model\Config;
    use Proximax\Infrastructure\Network;

    $config = new Config;
    $network = new Network;
  
    $baseUrl = "http://localhost:3000";
    $wsReconnectionTimeout = 5000;
    $networkType = Network::getIdfromName("MijinTest");
    if ($networkType){
        $config = $config->NewConfig($baseUrl,$networkType,$wsReconnectionTimeout);
    }

    $address = "990585BBB7C97BB61D90410B67552D82D30738994BA7CF2B1041D1E0A6E4169B";
    $metadataInfo = (new Metadata)->GetMetadataAccount($config,$address);
    var_dump($metadataInfo);

?>
```


### Get Metadata info for Mosaic

- Following parameters required:
  - **MosaicID** - mosaic identifier to get mosaic properties from

```php
<?php
    require "vendor/autoload.php";

    use Proximax\Sdk\Metadata;
    use Proximax\Model\Config;
    use Proximax\Infrastructure\Network;
    use Proximax\Model\MosaicId;

    $config = new Config;
    $network = new Network;
  
    $baseUrl = "http://localhost:3000";
    $wsReconnectionTimeout = 5000;
    $networkType = Network::getIdfromName("MijinTest");
    if ($networkType){
        $config = $config->NewConfig($baseUrl,$networkType,$wsReconnectionTimeout);
    }

    $mosaic = new MosaicId(array(3787844460,817231021));
    $metadataInfo = (new Metadata)->GetMetadataMosaic($config,$mosaic->getIdValue());
    var_dump($metadataInfo);

?>
```


### Get Metadata info for Namespace

- Following parameters required:
  - **NamespaceID** - namespace identifier to get namespace properties from

```php
<?php
    require "vendor/autoload.php";

    use Proximax\Sdk\Metadata;
    use Proximax\Model\Config;
    use Proximax\Infrastructure\Network;

    $config = new Config;
    $network = new Network;
  
    $baseUrl = "http://192.168.0.107:3000";
    $wsReconnectionTimeout = 5000;
    $networkType = Network::getIdfromName("MijinTest");
    if ($networkType){
        $config = $config->NewConfig($baseUrl,$networkType,$wsReconnectionTimeout);
    }

    $namespaceId = "a94e1bdeb4060eda";
    $metadataInfo = (new Metadata)->GetMetadataNamespace($config,$namespaceId);
    var_dump($metadataInfo);

?>
```

