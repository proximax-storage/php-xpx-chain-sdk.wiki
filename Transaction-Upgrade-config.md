### Network Config Transaction

Network config transaction is used to update pre-defined Siriuc-Chain network in runtime.
To create update network config transaction use **BlockchainConfigTransaction()**.

- Following parameters required:
  - **Duration** - Blocks count, after which updated config will be applied.
  - **BlockChainConfig**
  - **SupportedEntityVersions**

```php
<?php
    require "vendor/autoload.php";

    use Proximax\Model\Config;
    use Proximax\Infrastructure\Network;
    use Proximax\Sdk\Config as Sdk;
    use Proximax\Model\Transaction\BlockchainConfigTransaction;
    use Proximax\Model\Account;
    use Proximax\Model\Deadline;
    use Proximax\Sdk\Transaction;

    $config = new Config;
    $network = new Network;
  
    $baseUrl = "http://localhost:3000";
    $wsReconnectionTimeout = 5000;
    $networkType = Network::getIdfromName("MijinTest");
    if ($networkType){
        $config = $config->NewConfig($baseUrl,$networkType,$wsReconnectionTimeout);
    }
    $height = 297;

    $configInfo = (new Sdk)->GetConfigByHeight($config,$height);
    
    $privateKey = "C06B2CC5D7B66900B2493CF68BE10B7AA8690D973B7F0B65D0DAE4F7AA464716";

    $account = (new Account)->newAccountFromPrivateKey($privateKey,$networkType);

    $generationHash = "7B631D803F912B00DC0CBED3014BBD17A302BA50B99D233B9C2D9533B842ABDF";
    
    $applyHeightDelta = $configInfo->getCatapultConfig()->getHeight()->getArray();
    $blockchainConfig = $configInfo->getCatapultConfig()->getBlockchainConfig();
    $supportedEntityVersions = $configInfo->getCatapultConfig()->getSupportedEntityVersions();

    $configTransaction = new BlockchainConfigTransaction(
        new Deadline(1),
        $applyHeightDelta,
        $blockchainConfig,
        $supportedEntityVersions,
        $networkType
    );
    
    $signed = $account->sign($configTransaction,$generationHash);
    var_dump($signed);
    $transaction = new Transaction;
    $transaction->AnnounceTransaction($config, $signed);

?>
```

### Blockchain Upgrade Transaction

Blockchain upgrade transaction is used to update version of Sirius-Chain.
To create update network config transaction use **BlockchainUpgradeTransaction()**.

- Following parameters required:
  - **Duration** - Blocks count, after which updated config will be applied.
  - **BlockchainVersion** - Version of Sirius-Chain to be set.

```php
<?php
    require "vendor/autoload.php";

    use Proximax\Model\Config;
    use Proximax\Infrastructure\Network;
    use Proximax\Model\Transaction\BlockchainUpgradeTransaction;
    use Proximax\Model\Account;
    use Proximax\Model\Deadline;
    use Proximax\Sdk\Transaction;
    use Proximax\Model\BlockchainVersion;
    use Proximax\Utils\Utils;

    $config = new Config;
    $network = new Network;
  
    $baseUrl = "http://localhost:3000";
    $wsReconnectionTimeout = 5000;
    $networkType = Network::getIdfromName("MijinTest");
    if ($networkType){
        $config = $config->NewConfig($baseUrl,$networkType,$wsReconnectionTimeout);
    }
    
    $privateKey = "C06B2CC5D7B66900B2493CF68BE10B7AA8690D973B7F0B65D0DAE4F7AA464716";

    $account = (new Account)->newAccountFromPrivateKey($privateKey,$networkType);

    $generationHash = "7B631D803F912B00DC0CBED3014BBD17A302BA50B99D233B9C2D9533B842ABDF";
    
    $blockchainVersion = new BlockchainVersion(1,2,3,4);

    $upgradeTransaction = new BlockchainUpgradeTransaction(
        new Deadline(1),
        (new Utils)->fromBigInt(1000),
        $blockchainVersion,
        $networkType
    );
    
    $signed = $account->sign($upgradeTransaction,$generationHash);
    var_dump($signed);
    $transaction = new Transaction;
    $transaction->AnnounceTransaction($config, $signed);

?>
```
