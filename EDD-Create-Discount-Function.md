The function `edd_store_discount` in `easy-digital-downloads/includes/discount-functions.php` can be used to create a new EDD discount code. It takes an array of options for the first parameter. The function takes a PHP array, here's a JSON formatted version:
```json
{
  "name":"test",
  "code":"test",
  "type":"percent",
  "amount":"20",
  "products":[
    "0"
  ],
  "product_condition":"all",
  "not_global":"0",
  "start":"",
  "expiration":"04/30/2020",
  "min_price":"500",
  "max":"1",
  "status":"active"
}
```

This will create a discount code with a code/name of "test", with 20% off. The discount code can only be applied with a minimum cart total of 500, and an expiration of 4/30/2020. It can only be used once. 