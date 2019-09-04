
**WebSockets make possible receiving notifications when a transaction or event occurs in the blockchain.
The notification is received in real time without having to poll the API waiting for a reply.**


### Subscribe block

The block channel notifies for every new block. The message contains the block information.

```php
<?php
    require "vendor/autoload.php";
    use Proximax\Infrastructure\Listener;

    function callBack($data){
        var_dump($data);
        return true;
    }

    $listener = (new Listener)->newBlock("localhost","3000","callBack");
?>
```


### Subscribe confirmed added

The confirmed added channel notifies when a transaction related to an address is included in a block. The message contains the transaction.

```php
<?php
    require "vendor/autoload.php";
    use Proximax\Infrastructure\Listener;

    function callBack($data){
        var_dump($data);
        return true;
    }

    $address = "SC6UUGZLEIAGRXCJXMEUEH2QE7VVMYC3Z55I3QJW"; 
    $listener = (new Listener)->confirmed("localhost","3000",$address,"callBack");
?>
```


### Subscribe unconfirmed added

The unconfirmed added channel notifies when a transaction related to an address is in unconfirmed state and waiting to be included in a block. The message contains the transaction.

```php
<?php
    require "vendor/autoload.php";
    use Proximax\Infrastructure\Listener;

    function callBack($data){
        var_dump($data);
        return true;
    }

    $address = "SC6UUGZLEIAGRXCJXMEUEH2QE7VVMYC3Z55I3QJW"; 
    $listener = (new Listener)->unconfirmedAdded("localhost","3000",$address,"callBack");
?>
```


### Subscribe partial added

The partial added channel notifies when an aggregate bonded transaction related to an address is in partial state and waiting to have all required cosigners. The message contains a transaction.

```php
<?php
    require "vendor/autoload.php";
    use Proximax\Infrastructure\Listener;

    function callBack($data){
        var_dump($data);
        return true;
    }

    $address = "SC6UUGZLEIAGRXCJXMEUEH2QE7VVMYC3Z55I3QJW"; 
    $listener = (new Listener)->aggregateBondedAdded("localhost","3000",$address,"callBack");
?>
```


### Subscribe partial removed

The partial removed channel notifies when a transaction related to an address was in partial state but not anymore. The message contains the transaction hash.

```php
<?php
    require "vendor/autoload.php";
    use Proximax\Infrastructure\Listener;

    function callBack($data){
        var_dump($data);
        return true;
    }

    $address = "SC6UUGZLEIAGRXCJXMEUEH2QE7VVMYC3Z55I3QJW"; 
    $listener = (new Listener)->aggregateBondedRemoved("localhost","3000",$address,"callBack");
?>
```


### Subscribe cosignature

The cosignature channel notifies when a cosignature signed transaction related to an address is added to an aggregate bonded transaction with partial state. The message contains the cosignature signed transaction.

```php
<?php
    require "vendor/autoload.php";
    use Proximax\Infrastructure\Listener;

    function callBack($data){
        var_dump($data);
        return true;
    }

    $address = "SC6UUGZLEIAGRXCJXMEUEH2QE7VVMYC3Z55I3QJW"; 
    $listener = (new Listener)->cosignatureAdded("localhost","3000",$address,"callBack");
?>
```


### Subscribe status

The status channel notifies when a transaction related to an address rises an error. The message contains the error message and the transaction hash.

```php
<?php
    require "vendor/autoload.php";
    use Proximax\Infrastructure\Listener;

    function callBack($data){
        var_dump($data);
        return true;
    }

    $address = "SC6UUGZLEIAGRXCJXMEUEH2QE7VVMYC3Z55I3QJW"; 
    $listener = (new Listener)->status("localhost","3000",$address,"callBack");
?>
```
