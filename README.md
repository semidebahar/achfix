# FachFix (Demo)

Slot numbers and QR pickup for parcel shops. Open the page on a phone: staff scan a shelf label, then the parcels that go into it; customers type their tracking number and see their slot and a pickup code.

This demo keeps all data in the browser of the device that opens it. Nothing is sent to a server.

Barcode reading uses [zxing-wasm](https://github.com/Sec-ant/zxing-wasm) (ZXing C++, Apache-2.0) and [@zxing/library](https://github.com/zxing-js/library) (Apache-2.0); QR codes use [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT).
