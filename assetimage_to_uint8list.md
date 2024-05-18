# AssetImage を Uint8List にする

The date this article was written : 2022/11/10

````
final ByteData data = await rootBundle.load(filename);
final Uint8List list = data.buffer.asUint8List(data.offsetInBytes, data.lengthInBytes);
````