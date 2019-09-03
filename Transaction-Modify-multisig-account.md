
### Modify multisig account transaction

Modify multisig account transaction is used to create multisig
account or edit it's properties. This is done via a
**new ModifyMultisigAccountTransaction()**.

- Following parameters are required:
  - **Minimum Approval Delta** - The number of signatures needed to approve a transaction.
  - **Minimum Removal Delta** - The number of signatures needed to remove a cosignatory.
  - **Modifications** - Array of cosigner accounts added or removed from the
    multisignature account. Multsig cosignatory modification type. Supported types are:
      - `MultisigModificationTypeEnum::ADD`: Add cosignatory.
      - `MultisigModificationTypeEnum::REMOVE`: Remove cosignatory.

#### How to create multisig account

```php
<?php
    require "vendor/autoload.php";

    use Proximax\Model\Deadline;
    use Proximax\Model\Account;
    use Proximax\Sdk\Transaction;
    use Proximax\Model\Config;
    use Proximax\Infrastructure\Network;
    use Proximax\Model\MultisigCosignatoryModification;
    use Proximax\Model\MultisigModificationTypeEnum;
    use Proximax\Model\Transaction\ModifyMultisigAccountTransaction;
    use Proximax\Model\Transaction\AggregateTransaction;
    use Proximax\Model\Transaction\LockFundsTransaction;
    use Proximax\Model\Transaction\CosignatureTransaction;
    use Proximax\Model\NetworkCurrencyMosaic;
    use Proximax\Utils\Utils;

    $config = new Config;
    $network = new Network;
  
    $baseUrl = "http://localhost:3000";
    $wsReconnectionTimeout = 5000;
    $networkType = Network::getIdfromName("MijinTest");
    if ($networkType){
        $config = $config->NewConfig($baseUrl,$networkType,$wsReconnectionTimeout);
    }

    $multisigPrivateKey = "3401374277C42290570A8B88B86BCFCC190DF7808B4F14079F798B0F7D66B9E3";
	// Cosignature private keys
    $cosignatoryOnePrivateKey   = "760B7E531925FAB015349C12093943E86FBFBE5CB831F14447ED190EC10F6B1B";
    $cosignatoryTwoPrivateKey   = "B55478C892A6476760C5E77E443FE411F2D62B0F42496FC12EDB37F3306F8D69";
    $cosignatoryThreePrivateKey = "D0512165DCF74137B0D6876FC0F6F0E5BAC9F82882A56ADEBA52DBD73C13A025";
    // Minimal approval count
    $minimalApproval = 3;
    // Minimal removal count
    $minimalRemoval = 2;

    $generationHash = "7B631D803F912B00DC0CBED3014BBD17A302BA50B99D233B9C2D9533B842ABDF";

    $multisigAccount = (new Account)->newAccountFromPrivateKey($multisigPrivateKey,$networkType);
    $cosignerOneAccount = (new Account)->newAccountFromPrivateKey($cosignatoryOnePrivateKey,$networkType);
    $cosignerTwoAccount = (new Account)->newAccountFromPrivateKey($cosignatoryTwoPrivateKey,$networkType);
    $cosignerThreeAccount = (new Account)->newAccountFromPrivateKey($cosignatoryThreePrivateKey,$networkType);

    $multisigCosignatoryModifications = array(
        new MultisigCosignatoryModification(
            MultisigModificationTypeEnum::ADD,
            $cosignerOneAccount->getPublicAccount()
        ),
        new MultisigCosignatoryModification(
            MultisigModificationTypeEnum::ADD,
            $cosignerTwoAccount->getPublicAccount()
        ),
        new MultisigCosignatoryModification(
            MultisigModificationTypeEnum::ADD,
            $cosignerThreeAccount->getPublicAccount()
        )
    );

    $multisigTransaction = new ModifyMultisigAccountTransaction(
        new Deadline(1), //1 is time include blockchain, unit hour
        $minimalApproval,
        $minimalRemoval,
        $multisigCosignatoryModifications,
        $networkType
    );

    $multisigTransaction->ToAggregate($multisigAccount->getPublicAccount());
    $aggregateBoundedTransaction = new AggregateTransaction(
        new Deadline(1),
        array($multisigTransaction),
        $networkType
    );
    $aggregateBoundedTransaction->createBonded();

    $signedAggregateBoundedTransaction = $cosignerOneAccount->sign($aggregateBoundedTransaction,$generationHash);

    $duration = (new Utils)->fromBigInt(1000);
    $lockFundsTrx = new LockFundsTransaction(
        new Deadline(1),
        new NetworkCurrencyMosaic(10000000), //deposit mosaic
        $duration,
        $signedAggregateBoundedTransaction,
        $networkType
    );

    $signedTransaction = $cosignerOneAccount->sign($lockFundsTrx,$generationHash);
    $transaction = new Transaction;
    $transaction->AnnounceTransaction($config, $signedTransaction);
    var_dump($signedTransaction);
    sleep(30);// 30 seconds


    $transaction = new Transaction;
    $transaction->AnnounceAggregateBondedTransaction($config, $signedAggregateBoundedTransaction);
    var_dump($signedAggregateBoundedTransaction);
    sleep(30);// 30 seconds


    $signatureOneCosignatureTransaction = new CosignatureTransaction($aggregateBoundedTransaction);
    $signatureOneCosignatureTransaction->setHash($signedAggregateBoundedTransaction->getHash());
    $signedSignatureOneCosignatureTransaction = $multisigAccount->signCosignatureTransaction($signatureOneCosignatureTransaction);
    $transaction = new Transaction;
    $transaction->AnnounceAggregateBondedCosignatureTransaction($config, $signedSignatureOneCosignatureTransaction);
    sleep(30);// 30 seconds


    $signatureTwoCosignatureTransaction = new CosignatureTransaction($aggregateBoundedTransaction);
    $signatureTwoCosignatureTransaction->setHash($signedAggregateBoundedTransaction->getHash());
    $signedSignatureTwoCosignatureTransaction = $cosignerTwoAccount->signCosignatureTransaction($signatureTwoCosignatureTransaction);
    $transaction = new Transaction;
    $transaction->AnnounceAggregateBondedCosignatureTransaction($config, $signedSignatureTwoCosignatureTransaction);
    sleep(30);// 30 seconds


    $signatureThreeCosignatureTransaction = new CosignatureTransaction($aggregateBoundedTransaction);
    $signatureThreeCosignatureTransaction->setHash($signedAggregateBoundedTransaction->getHash());
    $signedSignatureThreeCosignatureTransaction = $cosignerThreeAccount->signCosignatureTransaction($signatureThreeCosignatureTransaction);
    $transaction = new Transaction;
    $transaction->AnnounceAggregateBondedCosignatureTransaction($config, $signedSignatureThreeCosignatureTransaction);
    sleep(30);// 30 seconds

?>
```

#### How to modify existing multisig account

- Following parameters are required:
  - **Minimum Approval Delta** - The number of signatures needed to approve a transaction.
  - **Minimum Removal Delta** - The number of signatures needed to remove a cosignatory.
  - **Modifications** - Array of cosigner accounts added or removed from the
    multisignature account. Multsig cosignatory modification type. Supported types are:
      - `MultisigModificationTypeEnum::ADD`: Add cosignatory.
      - `MultisigModificationTypeEnum::REMOVE`: Remove cosignatory.

```php
<?php
    require "vendor/autoload.php";

    use Proximax\Model\Deadline;
    use Proximax\Model\NetworkCurrencyMosaic;
    use Proximax\Model\Account;
    use Proximax\Sdk\Transaction;
    use Proximax\Model\Config;
    use Proximax\Infrastructure\Network;
    use Proximax\Model\MultisigCosignatoryModification;
    use Proximax\Model\MultisigModificationTypeEnum;
    use Proximax\Model\Transaction\ModifyMultisigAccountTransaction;
    use Proximax\Model\Transaction\AggregateTransaction;
    use Proximax\Model\Transaction\LockFundsTransaction;
    use Proximax\Model\Transaction\CosignatureTransaction;
    use Proximax\Utils\Utils;

    $config = new Config;
    $network = new Network;
  
    $baseUrl = "http://localhost:3000";
    $wsReconnectionTimeout = 5000;
    $networkType = Network::getIdfromName("MijinTest");
    if ($networkType){
        $config = $config->NewConfig($baseUrl,$networkType,$wsReconnectionTimeout);
    }

    $multisigPublicKey = "357966ED5562BAEBF4CBF9D4CB1C7EC30F910C9ADC1B72093C6FEBAF9A75A8C6";
   // Cosignature public keys
   $cosignatoryOnePrivateKey      = "760B7E531925FAB015349C12093943E86FBFBE5CB831F14447ED190EC10F6B1B";
   $cosignatoryTwoPrivateKey      = "B55478C892A6476760C5E77E443FE411F2D62B0F42496FC12EDB37F3306F8D69";
   $cosignatoryToRemovePublicKey  = "952C2E8302D2C657BC96A6FC8D72018A55F8B521A3AFC7903C88023D92CEF205";
   // Minimal approval count
   $minimalApproval = -1;
   // Minimal removal count
    $minimalRemoval = -1;

    $generationHash = "7B631D803F912B00DC0CBED3014BBD17A302BA50B99D233B9C2D9533B842ABDF";

    $multisigAccount = (new Account)->newAccountFromPublicKey($multisigPublicKey,$networkType);
    $cosignerOneAccount = (new Account)->newAccountFromPrivateKey($cosignatoryOnePrivateKey,$networkType);
    $cosignerTwoAccount = (new Account)->newAccountFromPrivateKey($cosignatoryTwoPrivateKey,$networkType);
    $cosignerRemoveAccount = (new Account)->newAccountFromPublicKey($cosignatoryToRemovePublicKey,$networkType);

    $deadline = new Deadline(1); //1 is time include blockchain, unit hour
    $multisigCosignatoryModifications = array(
        new MultisigCosignatoryModification(
            MultisigModificationTypeEnum::REMOVE,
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
    $signedAggregateBoundedTransaction = $cosignerOneAccount->sign($aggregateBoundedTransaction,$generationHash);

    $duration = (new Utils)->fromBigInt(100);
    $lockFundsTrx = new LockFundsTransaction(
        new Deadline(1),
        new NetworkCurrencyMosaic(10000000),
        $duration,
        $signedAggregateBoundedTransaction,
        $networkType
    );

    $signedTransaction = $cosignerOneAccount->sign($lockFundsTrx,$generationHash);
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

