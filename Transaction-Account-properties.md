
### Account properties transactions

#### Address

An account can decide to receive transactions only from
an allowed list of addresses. Similarly, an account can
specify a list of addresses that don't want to receive transactions from.
This is done via a **ModifyAccountPropertyTransaction()**.

- Following parameters required:
  - **Property Type** - Type of address property to be updated. Supported types:
    - `AccountPropertyTypeEnum::BLOCK_ADDRESS`
    - `AccountPropertyTypeEnum::ALLOW_ADDRESS`
  - **Account Properties Address Modifications** - The array of address
  modifications to be added or removed. Modifications consists from:
    - Types of modification update:
      - `AccountPropertiesModificationTypeEnum::ADD`
      - `AccountPropertiesModificationTypeEnum::REMOVE`
    - **Address** - address to Block or Allow transactions from


```php
<?php
    require "vendor/autoload.php";

    use Proximax\Model\Transaction\ModifyAccountPropertyTransaction;
    use Proximax\Model\Deadline;
    use Proximax\Model\Account;
    use Proximax\Sdk\Transaction;
    use Proximax\Model\Config;
    use Proximax\Infrastructure\Network;
    use Proximax\Model\AccountPropertyModification;
    use Proximax\Model\AccountPropertyTypeEnum;
    use Proximax\Model\AccountPropertiesModificationTypeEnum;

    $config = new Config;
    $network = new Network;
  
    $baseUrl = "http://localhost:3000";
    $wsReconnectionTimeout = 5000;
    $networkType = Network::getIdfromName("MijinTest");
    if ($networkType){
        $config = $config->NewConfig($baseUrl,$networkType,$wsReconnectionTimeout);
    }

    $privateKey = "760B7E531925FAB015349C12093943E86FBFBE5CB831F14447ED190EC10F6B1B";
    $publicKeyBlock = "952C2E8302D2C657BC96A6FC8D72018A55F8B521A3AFC7903C88023D92CEF205";

    $account = (new Account)->newAccountFromPrivateKey($privateKey,$networkType);
    $accountBlock = (new Account)->newAccountFromPublicKey($publicKeyBlock,$networkType);

    $generationHash = "7B631D803F912B00DC0CBED3014BBD17A302BA50B99D233B9C2D9533B842ABDF";

    $accountProperty = new ModifyAccountPropertyTransaction(
        new Deadline(1),
        AccountPropertyTypeEnum::BLOCK_ADDRESS,
        array(
            new AccountPropertyModification(
                AccountPropertiesModificationTypeEnum::ADD,
                $accountBlock->getAddress()
            )
        ),
        $networkType
    );
    $accountProperty->createForAddress();
    
    $signed = $account->sign($accountProperty,$generationHash);
    var_dump($signed);
    $transaction = new Transaction;
    $transaction->AnnounceTransaction($config, $signed);
    
    
?>
```

#### Mosaic

An account can configure a filter to permit incoming transactions only if all
the mosaics attached are allowed. On the other hand, the account can refuse
to accept transactions containing a mosaic listed as blocked.
This is done via a **ModifyAccountPropertyTransaction()**.

- Following parameters required:
  - **Property Type** - Type of address property to be updated. Supported types:
    - `AccountPropertyTypeEnum::BLOCK_MOSAIC`
    - `AccountPropertyTypeEnum::ALLOW_MOSAIC`
  - **Account Properties Mosaic Modifications** - The array of mosaic
  modifications to be added or removed. Modifications consists from:
    - Types of modification update:
      - `AccountPropertiesModificationTypeEnum::ADD`
      - `AccountPropertiesModificationTypeEnum::REMOVE`
    - **MosaicID** - mosaic identifier

```go
<?php
    require "vendor/autoload.php";

    use Proximax\Model\Transaction\ModifyAccountPropertyTransaction;
    use Proximax\Model\Deadline;
    use Proximax\Model\Account;
    use Proximax\Sdk\Transaction;
    use Proximax\Model\Config;
    use Proximax\Infrastructure\Network;
    use Proximax\Model\AccountPropertyModification;
    use Proximax\Model\AccountPropertyTypeEnum;
    use Proximax\Model\AccountPropertiesModificationTypeEnum;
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

    $mosaicId = new MosaicId(array(2227523919,1484419338));
    $accountProperty = new ModifyAccountPropertyTransaction(
        new Deadline(1),
        AccountPropertyTypeEnum::ALLOW_MOSAIC,
        array(
            new AccountPropertyModification(
                AccountPropertiesModificationTypeEnum::ADD,
                $mosaicId
            )
        ),
        $networkType
    );
    $accountProperty->createForMosaic();
    
    $signed = $account->sign($accountProperty,$generationHash);
    var_dump($signed);
    $transaction = new Transaction;
    $transaction->AnnounceTransaction($config, $signed);
?>

```

#### Entity

An account can allow/block announcing outgoing transactions with a
determined type. By doing so, it increases its security, preventing
the announcement by mistake of undesired transactions.
This is done via a **ModifyAccountPropertyTransaction()**.

- Following parameters required:
  - **Property Type** - Type of entity property to be updated. Supported types:
    - `AccountPropertyTypeEnum::BLOCK_TRANSACTION`
    - `AccountPropertyTypeEnum::ALLOW_TRANSACTION`
  - **Account Properties Entity Modifications** - The array of entity
  modifications to be added\removed. Modifications consists from:
    - Types of modification update:
      - `AccountPropertiesModificationTypeEnum::ADD`
      - `AccountPropertiesModificationTypeEnum::REMOVE`
    - **TransactionType** - type of transaction. Supported types:
      - `TransactionType::ACCOUNT_PROPERTY_ADDRESS`
      - `TransactionType::ACCOUNT_PROPERTY_MOSAIC`
      - `TransactionType::ACCOUNT_PROPERTY_ENTITY_TYPE`
      - `TransactionType::ADDRESS_ALIAS`
      - `TransactionType::AGGREGATE_BONDED`
      - `TransactionType::AGGREGATE_COMPLETED`
      - `TransactionType::LINK_ACCOUNT`
      - `TransactionType::LOCK`
      - `TransactionType::METADATA_ADDRESS`
      - `TransactionType::METADATA_MOSAIC`
      - `TransactionType::METADATA_NAMESPACE`
      - `TransactionType::MODIFY_CONTRACT`
      - `TransactionType::MODIFY_MULTISIG`
      - `TransactionType::MOSAIC_ALIAS`
      - `TransactionType::MOSAIC_DEFINITION`
      - `TransactionType::MOSAIC_SUPPLY_CHANGE`
      - `TransactionType::REGISTER_NAMESPACE`
      - `TransactionType::SECRET_LOCK`
      - `TransactionType::SECRET_PROOF`
      - `TransactionType::TRANSFER`

```php
<?php
    require "vendor/autoload.php";

    use Proximax\Model\Transaction\ModifyAccountPropertyTransaction;
    use Proximax\Model\Deadline;
    use Proximax\Model\Account;
    use Proximax\Sdk\Transaction;
    use Proximax\Model\Config;
    use Proximax\Infrastructure\Network;
    use Proximax\Model\AccountPropertyModification;
    use Proximax\Model\AccountPropertyTypeEnum;
    use Proximax\Model\AccountPropertiesModificationTypeEnum;
    use Proximax\Model\TransactionType;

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

    $accountProperty = new ModifyAccountPropertyTransaction(
        new Deadline(1),
        AccountPropertyTypeEnum::BLOCK_TRANSACTION,
        array(
            new AccountPropertyModification(
                AccountPropertiesModificationTypeEnum::ADD,
                TransactionType::LINK_ACCOUNT
            )
        ),
        $networkType
    );
    $accountProperty->createForEntityType();
    
    $signed = $account->sign($accountProperty,$generationHash);
    var_dump($signed);
    $transaction = new Transaction;
    $transaction->AnnounceTransaction($config, $signed);
?>
```

