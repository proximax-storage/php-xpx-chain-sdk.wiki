
### Modify multisig account transaction

Modify multisig account transaction is used to create multisig
account or edit it's properties. This is done via a
**new ModifyMultisigAccountTransaction()**.

- Following parameters are required:
  - **Minimum Approval Delta** - The number of signatures needed to approve a transaction.
  - **Minimum Removal Delta** - The number of signatures needed to remove a cosignatory.
  - **Modifications** - Array of cosigner accounts added or removed from the
    multisignature account. Multsig cosignatory modification type. Supported types are:
      - `MultisigCosignatoryModificationType::ADD`: Add cosignatory.
      - `MultisigCosignatoryModificationType::REMOVE`: Remove cosignatory.

#### How to create multisig account

```php
<?php
    require "vendor/autoload.php";

    use NEM\Model\Deadline;
    use NEM\Model\Account;
    use NEM\Sdk\Transaction;
    use NEM\Model\Config;
    use NEM\Infrastructure\Network;
    use NEM\Model\MultisigCosignatoryModification;
    use NEM\Model\MultisigCosignatoryModificationType;
    use NEM\Model\Transaction\ModifyMultisigAccountTransaction;

    $config = new Config;
    $network = new Network;
  
    $baseUrl = "http://bctestnet1.xpxsirius.io:3000";
    $wsReconnectionTimeout = 5000;
    $networkType = Network::getIdfromName("PublicTest");
    if ($networkType){
        $config = $config->NewConfig($baseUrl,$networkType,$wsReconnectionTimeout);
    }

    $multisigPrivateKey = "222AC5EDF4695FA4C45DA6E33CEE8EF622267EFEB3A2664EFE116E56AF9C0726";
    // Cosignature public keys
    $cosignatoryOnePublicKey   = "990585BBB7C97BB61D90410B67552D82D30738994BA7CF2B1041D1E0A6E4169B";
    $cosignatoryTwoPublicKey   = "803BD90020E0BB5F0B03AC75C86056A4D4AB5940F2A3A520694D8E7FF217E961";
    $cosignatoryThreePublicKey = "952C2E8302D2C657BC96A6FC8D72018A55F8B521A3AFC7903C88023D92CEF205";
    // Minimal approval count
    $minimalApproval = 3;
    // Minimal removal count
    $minimalRemoval = 2;


    $multisigAccount = (new Account)->newAccountFromPrivateKey($multisigPrivateKey,$networkType);
    $cosignerOneAccount = (new Account)->newAccountFromPublicKey($cosignatoryOnePublicKey,$networkType);
    $cosignerTwoAccount = (new Account)->newAccountFromPublicKey($cosignatoryTwoPublicKey,$networkType);
    $cosignerThreeAccount = (new Account)->newAccountFromPublicKey($cosignatoryThreePublicKey,$networkType);

    $deadline = new Deadline(1); //1 is time include blockchain, unit hour
    $multisigCosignatoryModifications = array(
        new MultisigCosignatoryModification(
            MultisigCosignatoryModificationType::ADD,
            $cosignerOneAccount
        ),
        new MultisigCosignatoryModification(
            MultisigCosignatoryModificationType::ADD,
            $cosignerTwoAccount
        ),
        new MultisigCosignatoryModification(
            MultisigCosignatoryModificationType::ADD,
            $cosignerThreeAccount
        )
    );

    $multisigTransaction = new ModifyMultisigAccountTransaction(
        $deadline,
        $minimalApproval,
        $minimalRemoval,
        $multisigCosignatoryModifications,
        $networkType
    );

    $signedTransaction = $multisigAccount->sign($multisigTransaction);

    var_dump($signedTransaction);
    $transaction = new Transaction;
    $transaction->AnnounceTransaction($config, $signedTransaction->payload);

?>
```

#### How to modify existing multisig account

- Following parameters are required:
  - **Minimum Approval Delta** - The number of signatures needed to approve a transaction.
  - **Minimum Removal Delta** - The number of signatures needed to remove a cosignatory.
  - **Modifications** - Array of cosigner accounts added or removed from the
    multisignature account. Multsig cosignatory modification type. Supported types are:
      - `MultisigCosignatoryModificationType::ADD`: Add cosignatory.
      - `MultisigCosignatoryModificationType::REMOVE`: Remove cosignatory.

```php
<?php
    require "vendor/autoload.php";

    use NEM\Model\Deadline;
    use NEM\Model\Mosaic;
    use NEM\Model\Account;
    use NEM\Sdk\Transaction;
    use NEM\Model\Config;
    use NEM\Infrastructure\Network;
    use NEM\Model\MultisigCosignatoryModification;
    use NEM\Model\MultisigCosignatoryModificationType;
    use NEM\Model\Transaction\ModifyMultisigAccountTransaction;
    use NEM\Model\Transaction\AggregateTransaction;
    use NEM\Model\Transaction\LockFundsTransaction;
    use NEM\Model\Transaction\CosignatureTransaction;
    use NEM\Utils\Utils;

    $config = new Config;
    $network = new Network;
  
    $baseUrl = "http://bctestnet1.xpxsirius.io:3000";
    $wsReconnectionTimeout = 5000;
    $networkType = Network::getIdfromName("PublicTest");
    if ($networkType){
        $config = $config->NewConfig($baseUrl,$networkType,$wsReconnectionTimeout);
    }

    $multisigPublicKey = "E25F5E9B56973E53B7D1EE4017175A632D5E92807FA6615E9EA12498CE3DDAEB";
    // Cosignature public keys
    $cosignatoryOnePrivateKey      = "760B7E531925FAB015349C12093943E86FBFBE5CB831F14447ED190EC10F6B1B";
    $cosignatoryTwoPrivateKey      = "B55478C892A6476760C5E77E443FE411F2D62B0F42496FC12EDB37F3306F8D69";
    $cosignatoryToRemovePublicKey = "952C2E8302D2C657BC96A6FC8D72018A55F8B521A3AFC7903C88023D92CEF205";
    // Minimal approval count
    $minimalApproval = -1;
    // Minimal removal count
    $minimalRemoval = -1;


    $multisigAccount = (new Account)->newAccountFromPublicKey($multisigPublicKey,$networkType);
    $cosignerOneAccount = (new Account)->newAccountFromPrivateKey($cosignatoryOnePrivateKey,$networkType);
    $cosignerTwoAccount = (new Account)->newAccountFromPrivateKey($cosignatoryTwoPrivateKey,$networkType);
    $cosignerRemoveAccount = (new Account)->newAccountFromPublicKey($cosignatoryToRemovePublicKey,$networkType);

    $deadline = new Deadline(1); //1 is time include blockchain, unit hour
    $multisigCosignatoryModifications = array(
        new MultisigCosignatoryModification(
            MultisigCosignatoryModificationType::REMOVE,
            $cosignerRemoveAccount
        )
    );

    $multisigTransaction = new ModifyMultisigAccountTransaction(
        new Deadline(1),
        $minimalApproval,
        $minimalRemoval,
        $multisigCosignatoryModifications,
        $networkType
    );

    $multisigTransaction->ToAggregate($multisigAccount);

    $aggregateBoundedTransaction = new AggregateTransaction(
        new Deadline(1),
        array($multisigTransaction),
        $networkType
    );
    $aggregateBoundedTransaction->createBonded();
    $signedAggregateBoundedTransaction = $cosignerOneAccount->sign($aggregateBoundedTransaction);

    $mosaic = new Mosaic("xpx",10000000); //deposit mosaic
    $duration = (new Utils)->fromBigInt(100);
    $lockFundsTrx = new LockFundsTransaction(
        new Deadline(1),
        $mosaic,
        $duration,
        $signedAggregateBoundedTransaction,
        $networkType
    );

    $signedTransaction = $cosignerOneAccount->sign($lockFundsTrx);
    $transaction = new Transaction;
    $transaction->AnnounceTransaction($config, $signedTransaction);
    sleep(30);// 30 seconds


    $transaction = new Transaction;
    $transaction->AnnounceAggregateBondedTransaction($config, $signedAggregateBoundedTransaction);
    sleep(30);// 30 seconds

    $signatureTwoCosignatureTransaction = new CosignatureTransaction($aggregateBoundedTransaction);
    $signatureTwoCosignatureTransaction->setHash($signedAggregateBoundedTransaction->getHash());
    $signedSignatureTwoCosignatureTransaction = $cosignerTwoAccount->signCosignatureTransaction($signatureTwoCosignatureTransaction);
    $transaction = new Transaction;
    $transaction->AnnounceAggregateBondedCosignatureTransaction($config, $signedSignatureTwoCosignatureTransaction);
    sleep(30);// 30 seconds

?>
```

