# Barcode scanner for Training Log

A one-page live barcode scanner. It reads EAN/UPC barcodes from the phone camera (Chrome's built-in BarcodeDetector, or ZXing as a fallback), then opens Dario's Training Log at `#scan-<barcode>`, where the product is looked up in his saved products or added from a photo of its nutrition table.

The camera picture stays on the phone; the page sends nothing anywhere except the barcode number in the link it opens.
