
### Get namespace information

- Following parameters required:
  - **NamespaceID** - namespace identifier to get info about

```php
<?php
    require "vendor/autoload.php";

    use Proximax\Model\Config;
    use Proximax\Infrastructure\Network;
    use Proximax\Sdk\Namespaces;

    $config = new Config;
    $network = new Network;
  
    $baseUrl = "http://localhost:3000";
    $wsReconnectionTimeout = 5000;
    $networkType = Network::getIdfromName("MijinTest");
    if ($networkType){
        $config = $config->NewConfig($baseUrl,$networkType,$wsReconnectionTimeout);
    }

    $namespaceId = "a94e1bdeb4060eda";
    $namespaceInfo = (new Namespaces)->GetNamespace($config,$namespaceId);
    var_dump($namespaceInfo);
?>
```

### Get namespaces an account owns

- Following parameters required:
  - **Address** - address of account to get namespaces from
  - **pageSize** - pagination
  - **Id** - TODO

```php
<?php
    require "vendor/autoload.php";

    use Proximax\Model\Config;
    use Proximax\Infrastructure\Network;
    use Proximax\Sdk\Namespaces;

    $config = new Config;
    $network = new Network;
  
    $baseUrl = "http://localhost:3000";
    $wsReconnectionTimeout = 5000;
    $networkType = Network::getIdfromName("MijinTest");
    if ($networkType){
        $config = $config->NewConfig($baseUrl,$networkType,$wsReconnectionTimeout);
    }

    $accountId = "SC6UUGZLEIAGRXCJXMEUEH2QE7VVMYC3Z55I3QJW";
    $namespaceInfo = (new Namespaces)->GetNamespaceFromAccount($config,$accountId, null, null);
    var_dump($namespaceInfo);
?>
```

### Get readable names for a set of namespaces

- Following parameters required:
  - **[]NamespaceID** - namespace identifiers to get info about

```php
<?php
    require "vendor/autoload.php";

    use Proximax\Model\Config;
    use Proximax\Infrastructure\Network;
    use Proximax\Sdk\Namespaces;

    $config = new Config;
    $network = new Network;
  
    $baseUrl = "http://localhost:3000";
    $wsReconnectionTimeout = 5000;
    $networkType = Network::getIdfromName("MijinTest");
    if ($networkType){
        $config = $config->NewConfig($baseUrl,$networkType,$wsReconnectionTimeout);
    }

    $namespaceId = "a94e1bdeb4060eda";
    $namespaceName = (new Namespaces)->GetNamespacesNames($config,array($namespaceId));
    var_dump($namespaceName);
?>
```

### Get namespace infos for a given array of addresses

- Following parameters required:
  - **[]Address** - addresses of accounts to get namespaces from
  - **pageSize** - pagination
  - **Id** - TODO

```php
<?php
    require "vendor/autoload.php";

    use Proximax\Model\Config;
    use Proximax\Infrastructure\Network;
    use Proximax\Sdk\Namespaces;

    $config = new Config;
    $network = new Network;
  
    $baseUrl = "http://localhost:3000";
    $wsReconnectionTimeout = 5000;
    $networkType = Network::getIdfromName("MijinTest");
    if ($networkType){
        $config = $config->NewConfig($baseUrl,$networkType,$wsReconnectionTimeout);
    }

    $accountId1 = "SC6UUGZLEIAGRXCJXMEUEH2QE7VVMYC3Z55I3QJW";
    $accountId2 = "SCWQJM7WGLMPT57OV52DEE2QT6PJ5SCVXLCDO6O6";
    $namespaceInfo = (new Namespaces)->GetNamespaceFromAccounts($config,array($accountId1,$accountId2),null, null);
    var_dump($namespaceInfo);
?>
```

