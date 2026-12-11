# Barcode scanner for Training Log

A one-page live barcode scanner. It reads EAN/UPC barcodes from the phone camera (Chrome's built-in BarcodeDetector, or ZXing as a fallback), looks the product up in [Open Food Facts](https://world.openfoodfacts.org) (the free, open food database) and opens Dario's Training Log at `#scan-<barcode>` with the product's name and values per 100 g. Products not in Open Food Facts are added in the Training Log from a photo of the nutrition table.

`?code=<barcode>` looks a number up without the camera.

The camera picture stays on the phone. The page sends the barcode number to Open Food Facts to look the product up, and passes the result to the Training Log in the link it opens.
