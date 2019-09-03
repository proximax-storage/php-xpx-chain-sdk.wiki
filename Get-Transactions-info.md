
### Get transaction information by transaction id or hash

- Following parameters required:
  - **Transaction ID or hash** - identifier of transaction to get info about
    - Example transaction id: "5D4CDC46C682350001782297"
    - Example transaction hash: "52F7221E2269E71CB7C26E5A6A062B74D04B8900E3A4A683ED5B2E6691C4EC40"

```php
<?php
    require "vendor/autoload.php";
    use Proximax\Model\Config;
    use Proximax\Sdk\Transaction;
    use Proximax\Infrastructure\Network;

    $config = new Config;
    $network = new Network;
  
    $baseUrl = "http://localhost:3000";
    $wsReconnectionTimeout = 5000;
    $transId = "5D4CDC46C682350001782297";
    $hash = "52F7221E2269E71CB7C26E5A6A062B74D04B8900E3A4A683ED5B2E6691C4EC40";
    $netType = Network::getIdfromName("MijinTest");

    if ($netType){
        $config = $config->NewConfig($baseUrl,$netType,$wsReconnectionTimeout);
    }
    $Transaction = new Transaction;
    $transaction = $Transaction->GetTransaction($config,$hash);
    var_dump($transaction);
?>
```

### Get transaction informations for a given array of transaction ids or hashes

- Following parameters required:
  - **Array Transaction ID or hash** - identifiers of transaction to get info about
    - Example transaction ids: "5D4BDF9BD650BA000125B896","5D4BDAA1D650BA000125B7E4"
    - Example transaction hashes: "555C32CAECA8626A0DBB665CEB708F64C2BF7E8C8C4B6E5FB6FEA0C23EA13C94", "DB86BC55973059FFBFB4C55FD5D442984F45EFC2526C275A36B0946D529EDDE8"

```php
<?php
    require "vendor/autoload.php";
    use Proximax\Model\Config;
    use Proximax\Sdk\Transaction;
    use Proximax\Infrastructure\Network;

    $config = new Config;
    $network = new Network;
  
    $baseUrl = "http://localhost:3000";
    $wsReconnectionTimeout = 5000;
    $transId = array("5D4BDF9BD650BA000125B896","5D4BDAA1D650BA000125B7E4");
    $arr_hash = array("555C32CAECA8626A0DBB665CEB708F64C2BF7E8C8C4B6E5FB6FEA0C23EA13C94", "DB86BC55973059FFBFB4C55FD5D442984F45EFC2526C275A36B0946D529EDDE8");
    $netType = Network::getIdfromName("MijinTest");

    if ($netType){
        $config = $config->NewConfig($baseUrl,$netType,$wsReconnectionTimeout);
    }
    $Transaction = new Transaction;
    $transaction = $Transaction->GetTransactions($config,$transId);
    var_dump($transaction);
?>
```

### Get transaction status for transaction hash

- Following parameters required:
  - **Transaction ID or hash** - identifier of transaction to get its status
    - Example transaction hash: "4B203F8E02F4B776FD5C1C62C6CCD70DE57AE1F22266F3764BF6E82838343940"

```php
<?php
    require "vendor/autoload.php";
    use Proximax\Model\Config;
    use Proximax\Sdk\Transaction;
    use Proximax\Infrastructure\Network;

    $config = new Config;
    $network = new Network;
  
    $baseUrl = "http://localhost:3000";
    $wsReconnectionTimeout = 5000;
    $hash = "4B203F8E02F4B776FD5C1C62C6CCD70DE57AE1F22266F3764BF6E82838343940";
    $netType = Network::getIdfromName("MijinTest");

    if ($netType){
        $config = $config->NewConfig($baseUrl,$netType,$wsReconnectionTimeout);
    }
    $Transaction = new Transaction;
    $transaction = $Transaction->GetTransactionStatus($config,$hash);
    var_dump($transaction);
?>
```

### Get transaction statuses for a given array of transaction hashes or ids

- Following parameters required:
  - **Array Transaction ID or hash** - identifier of transaction to get their statuses
    - Example transaction ids: "5BB4D6E2415CD84B7971BBAA", "5D4BDAA1D650BA000125B7E4"
    - Example transaction hashes: "7C0056F27904C28A26AAA908667C99565FFB8E1962A4706E8D107EB0CB6E4A5C", "DB86BC55973059FFBFB4C55FD5D442984F45EFC2526C275A36B0946D529EDDE8"

```php
<?php
    require "vendor/autoload.php";
    use Proximax\Model\Config;
    use Proximax\Sdk\Transaction;
    use Proximax\Infrastructure\Network;

    $config = new Config;
    $network = new Network;
  
    $baseUrl = "http://localhost:3000";
    $wsReconnectionTimeout = 5000;
    $arr_hash = array("7C0056F27904C28A26AAA908667C99565FFB8E1962A4706E8D107EB0CB6E4A5C", "DB86BC55973059FFBFB4C55FD5D442984F45EFC2526C275A36B0946D529EDDE8");
    $netType = Network::getIdfromName("PublicTest");

    if ($netType){
        $config = $config->NewConfig($baseUrl,$netType,$wsReconnectionTimeout);
    }
    $Transaction = new Transaction;
    $transaction = $Transaction->GetTransactionsStatuses($config,$arr_hash);
    var_dump($transaction);
?>
```

