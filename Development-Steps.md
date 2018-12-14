## 1.1- Package Appcoins.Purchasing.

The developer needs to import the package Appcoins.Purchasing to gain access to the API.To do that the developer should use “using Appcoins.Purchasing” in the import section of the script file.

Appcoins.Purchasing package contains a number of class files and Interfaces that can be use to make a transaction.

In the next few sections the classes and methods used are described.

***

## 1.2 Class Purchaser

The purchaser class is the core of the whole system and can be tweaked and customised to suit any needs of the developer. One can register products and be notified of important events like initialization and purchasing success and failure. It's also the class used to actually go through with a purchase.

### Field Summary

| Modifier and Type         | Field and Description |                  
| ------------- | ----------------------- | 
| **`UnityEvent`**       | **onInitializeSuccess**<br><br>This event handles the Initialization of the plugin in case of success. | 
| **`UnityEvent`**       | **onInitializeFailed**<br><br>This event handles the Initialization of the plugin in case of failure. | 
| **`PurchaseEvent`**       | **onPurchaseSuccess**<br><br>This event handles the purchase of an item (Consumable / Non-consumable)  in case of success.<br>The function that handles this event should receive as argument an AppcoinsProduct object. | 
| **`PurchaseEvent`**       | **onPurchaseFailed**<br><br>This event handles the purchase of an item (Consumable / Non-consumable)  in case of failure.<br>The function that handles this event should receive as argument an AppcoinsProduct object. | 

### Method Summary

| Modifier and Type         | Field and Description |                  
| ------------- | ----------------------- | 
| **`void`**       | **AddProduct(string skuID, AppcoinsProductType type)**<br><br>Method that registers a product on the Purchaser by skuID(as defined and created on your<br> app's page in the portal) and type.This is where you can define how your product <br>will behave when bought by the user.<br> If type is Consumable the product will be consumed from the user's inventory right after the purchase.<br> If type is NonConsumable the product will remain forever unconsumed on the inventory. | 
| **`void`**       | **InitializePurchasing()**<br><br>Method that handles Purchaser internal initialisation after its setup is done. | 
|**`void`**       | **BuyProductID(string skuID)**<br><br>Method that buys the product , given a skuID. | 

To be notified of the purchaser events the developer needs to AddListerners to them like shown on the example below. This shows a standard way of setting up the purchaser for usage.

``` 
private Purchaser _purchaser;


void SetupPurchaser() {
        _purchaser.onInitializeSuccess.AddListener(OnInitializeSuccess);
        _purchaser.onPurchaseSuccess.AddListener(OnPurchaseSuccess);

        _purchaser.AddProduct(kProductIDConsumable, AppcoinsProductType.Consumable);
        _purchaser.AddProduct(kProductIDNonConsumable, AppcoinsProductType.NonConsumable);
        _purchaser.InitializePurchasing();
  }

 public void BuyGas() {
        _purchaser.BuyProductID(kProductIDConsumable);
  }

 public void OnInitializeSuccess() { //Code ran after initialization  }

public void OnPurchaseSuccess(AppcoinsProduct product) { }
```

***
## 1.3 Class AppcoinsPurchasing

The AppcoinsPurchasing class allows for complementary interaction with the purchasing system and gives a finer control over the process. You can add a custom payload validator for an extra layer of security or fetch the value in APPC of a product.

### Method Summary

| Modifier and Type         | Field and Description |                  
| ------------- | ----------------------- | 
| **`void`**       | **SetupCustomValidator(IPayloadValidator customValidator)**<br><br>Method that sets up the validation of the payload.The object customValidator has<br> to implement the interface **IPayloadValidator**. | 
| **`string`**       | **GetAPPCPriceStringForSKU(string skuID)**<br><br>Returns the product price, in the format “X  APPC” for the given skuID. | 

Bellow is an example of how to use both of these methods.
```
private AppcoinsPurchasing _appcoins;


public class Logic : MonoBehaviour, IPayloadValidator {

public static string kProductIDConsumable = "gas";

 void SetupPurchaser() {
        _purchaser.onInitializeSuccess.AddListener(OnInitializeSuccess);
        _purchaser.onPurchaseSuccess.AddListener(OnPurchaseSuccess);

        _purchaser.AddProduct(kProductIDConsumable, AppcoinsProductType.Consumable);
        _purchaser.AddProduct(kProductIDNonConsumable, AppcoinsProductType.NonConsumable);

        _purchaser.InitializePurchasing();

        _appcoins.SetupCustomValidator(this);
    }

private void OnInitializeSuccess() {
       //Can fetch the price after intialization is successful
        _priceTxt.text = _appcoins.GetAPPCPriceStringForSKU("gas");
    }

public bool IsValidPayload(string payload) {
      Debug.Log("Custom payload validation in place! Payload is " + payload);
return true;
}

}

```

***

## 1.4 Class AppcoinsProduct

### Field Summary

| Modifier and Type         | Field and Description |                  
| ------------- | ----------------------- | 
| **`string`**       | **skuID**<br><br>The SKU id of the product. | 
| **`string`**       | **hasReceipt**<br><br>The transaction has a Receipt | 
| **`string`**       | **receipt**<br><br>The receipt of the transaction. | 
| **`string`**       | **transactionID**<br><br>The transactionID. | 


***

## 1.5 Enum AppcoinsProductType

### Field Summary

| Modifier and Type         | Field and Description |                  
| ------------- | ----------------------- | 
| **`AppcoinsProductType`**       | **CONSUMABLE**<br><br>Represents the value of a consumable product. | 
| **`AppcoinsProductType`**       | **NON_CONSUMABLE**<br><br>Represents the value of a non-consumable product. |



***

## 1.6 Interface IPayLoadValidator
 
### Method Summary

| Modifier and Type         | Field and Description |                  
| ------------- | ----------------------- | 
| **`bool`**       | **IsValidPayload(string payload)**<br><br>Method that needs to be implemented,by using this interface,<br> and defines an extra security layer by having your own custom validation of the payload<br> of a transaction (for instance with server side confirmation). | 
