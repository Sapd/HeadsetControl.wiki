If you have a Corsair (void) and it doesn't find your device you can try this:  
So far, Corsair has always used the same protocol.
You can simply try adding your device to the existing implementation.

## Finding your deviceid
### Linux
Type `lsusb` into the console.
  
It should show in some line something like this:  
`Bus 002 Device 001: ID 0x1b1c:1b27 Corsair bla bla`  
**1b27** is then your device id  

### macOS
Simply find your device via  
_Apple Menu -> About this Mac -> System Report -> Hardware Section -> USB_  
When clicking on your device, it should display the Product ID

## Adding the deviceid to the implementation
1. Open `src/devices/corsair_void.c` create a new `#define` for your device where your specify the new device id.
2. Insert the name of the define into the array PRODUCT_IDS.
3. Recompile, by cd'ing back to your build folder and simply type `make` (and possibly `make install`).
4. If it works, please also contribute by opening an issue or creating a pull request.

## Making a pull request
If your device works, you can contribute like this: (This will help us greatly!)
1. Fork the repository
2. Apply your changes to your fork (Please don't do any other changes - do them in a separate request)
    - If you have no git knowledge, simply edit it online at GitHub in your fork.
3. Do a pull request https://help.github.com/en/articles/creating-a-pull-request-from-a-fork

Don't hesitate to ask questions by opening up an issue.


