## v0.17
### usb-device updates
The interface for supplying string descriptors has changed from:
```Rust
.manufacturer("Fake company")
.product("Serial port")
.serial_number("TEST")
```
to
```Rust
.strings(&[StringDescriptors::new(LangID::EN)
    .manufacturer("Fake company")
    .product("Serial port")
    .serial_number("TEST")])
.expect("Failed to set strings")
```
