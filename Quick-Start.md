# Quick Start

First you need to setup your account credentials:

**For Basic Checkout**

```php
$mp = new \MercadoPago\SDK();

$mp::initialize();

$config = $mp::config();

$config->set('CLIENT_ID', 'YOUR_CLIENT_ID');
$config->set('CLIENT_SECRET', 'YOUR_CLIENT_SECRET');
$config->set('sandbox_mode', false); // set true to enable sandbox mode.
```

**For Transparent Checkout**

```php
$mp = new \MercadoPago\SDK();

$mp::initialize();

$config = $mp::config();

$config->set('ACCESS_TOKEN', 'YOUR_ACCESS_TOKEN');
$config->set('sandbox_mode', false); // set true to enable sandbox mode.
```

## Creating a preference (button payment)

Code to create a payment button:

```php
$preference = new \MercadoPago\Preference();

# Building an item

$item = new \MercadoPago\Item();
$item->id = 'ITEM_ID';
$item->title = 'ITEM DESCRIPTION';
$item->quantity = 1;
$item->unit_price = 112.00

$payer = new \MercadoPago\Payer();
$payer->name = 'First name'
$payer->surname = 'Last name'
$payer->identification = [
    'type' => 'CPF',
    'number' => '00011122233',
];
$payer->address = [
    'zip_code' => '96085470',
    'street_name' => 'Av. Domingos de Almeida',
    'street_number' => '1763',
];

$preference->items = array($item);
$preference->payer = $payer;

$preference->external_reference = 'YOUR-PAYMENT-IDENTIFIER';
$preference->notification_url = 'YOUR-NOTIFICATION-URL';
$preference->back_urls = [
    'success' => 'URL-SUCCESS',
    'failure' => 'URL-FAILURE',
    'pending' => 'URL-PENDING',
];

$preference->save();
```

Use the `$preference->init_point` or `$preference->sandbox_init_point` to redirect the user to the payment form.
The `$payer` is _optional_.