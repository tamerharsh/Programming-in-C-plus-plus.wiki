# What is __int8, __int16, __int32, __int64 ? 
[Reference ](https://docs.microsoft.com/en-us/cpp/cpp/int8-int16-int32-int64?view=vs-2019)
* These are 8,16,32,64 bit int.

`  __int8 nSmall; // Declares 8-bit integer`

` __int16 nMedium;// Declares 16-bit integer`

 ` __int32 nLarge;// Declares 32-bit integer`

 ` __int64 nHuge; // Declares 64-bit integer `


* These are synonyms for ANSI standard short int etc .
 `_int64 is long long`

`__int8 is type char from -128 to 127 `

 `__int16 is synonymous with type short  `

` __int32 is synonymous with type int`

`__int64 type is synonymous with type long long`


* New String Literal

```csharp

char * a=u8"string" //UTF-8 string.

char16_t* b=u"string";//to define UTF-16 string.

char32_t* c=U"string";//To define an UTF-32 string.

char* d=R"string" //to define raw string.


[BIT MANIPULATION](https://www.youtube.com/watch?v=XykJzVbrf3s)


Why do exception handling ?
TO separate code and error handling. [link](http://journals.ecs.soton.ac.uk/java/tutorial/java/exceptions/definition.html#advantageOne)
Advantage 2: Propagating Errors Up the Call Stack.
Advantage 3: Grouping Error Types and Error Differentiation.


sumita  book https://www.techprevue.com/pdf/cs/sumita%20arora_c++_class_12_pdf_download.pdf