**First steps and hello world with SharpSerializer** you find in the [tutorial](http://www.sharpserializer.com/en/tutorial/) on the SharpSerializer website.

**Note 1**: Since SharpSerializer v.2.12 all types are default serialized as AssemblyQualifiedName. If you are using any previous version and there are problems with the object deserialization, please activate at first serializing of type definitions as AssemblyQualifiedName. For more details please refer to the [tutorial](http://www.sharpserializer.com/en/tutorial/index.html#a52).

**Note 2**: SharpSerializer serializes only object properties. **Fields are not serialized**. If you like to serialize fields, they have to be wrapped in properties.

**Note 3**: SharpSerializer can deserialize **only types with the default constructor**. The following document describes how to deserialize types without default constructor.
[How to serialize data effectively? Custom serialization of Bitmap, Cursor, Icon, Font and other objects without default constructor with SharpSerializer](http://www.codeproject.com/KB/windows-phone-7/sharpserializer_serialize.aspx)

**Note 4**: There are some [Security Considerations](Security-Considerations) regarding deserializing data.

Content of the CodePlex documentation depends mostly on you. If there are problems using SharpSerializer, search the [Discussion](http://sharpserializer.codeplex.com/discussions) for a solution or ask there a question. In [Issue Tracker](http://sharpserializer.codeplex.com/workitem/list/basic) you can report a bug or propose additional functionality.

There are other sites concerning SharpSerializer:

* [SharpSerializer page with tutorial: www.sharpserializer.com](http://www.sharpserializer.com)
* [XML Serialization of Generic Dictionary, Multidimensional Array, and Inherited Type, with SharpSerializer .NET](http://www.codeproject.com/KB/XML/sharpserializer.aspx)
* [Binary Serialization to Isolated Storage in Silverlight - BinaryFormatter vs. SharpSerializer](http://www.codeproject.com/KB/silverlight/bin_ser_in_silverlight.aspx)
* [How to serialize data effectively? Custom serialization of Bitmap, Cursor, Icon, Font and other objects without default constructor with SharpSerializer](http://www.codeproject.com/KB/windows-phone-7/sharpserializer_serialize.aspx)
