
### Generates new Keypair

```php
<?php
    require "vendor/autoload.php";

    $keypair = new NEM\Core\KeyPair();
    var_dump($keypair->getPublicKey("hex"));
    var_dump($keypair->getPrivateKey("hex"));
?>
```

### Create an Address from a given public key

* The Address structure describes an public Address, NetworkType.
* first param - A public key in hex.
* second param - A NetworkType:
  * Public = Main net network.
  * PublicTest = Test net network.
  * Mijin = Mijin net network.
  * MijinTest= Mijin test net network.
* Return - A PublicAccount struct

```php
<?php
    require "vendor/autoload.php";

    $networkType = "PublicTest"; 
    $publicKey = "990585BBB7C97BB61D90410B67552D82D30738994BA7CF2B1041D1E0A6E4169B";
    $address = \NEM\Model\Address::fromPublicKey($publicKey,$networkType);
    var_dump($address->address);
?>
```

### Create an Account from a given private key

* The Account structure describes an account private key, public key and address.
* first param - A private key in hex.
* second param - A NetworkType:
  * Public = Main net network.
  * PublicTest = Test net network.
  * Mijin = Mijin net network.
  * MijinTest= Mijin test net network.
* Return - A Account struct

```php
<?php
    require "vendor/autoload.php";
    use NEM\Model\Account;
    $privateKey = "760B7E531925FAB015349C12093943E86FBFBE5CB831F14447ED190EC10F6B1B";
    $networkType = "PublicTest";
    
    $account = (new Account)->newAccountFromPrivateKey($privateKey,$networkType);
    var_dump($account->getKeyPair()->getPublicKey("hex"));
    var_dump($account->getKeyPair()->getPrivateKey("hex"));
    var_dump($account->getPublicAccount()->getAddress());
?>
```

