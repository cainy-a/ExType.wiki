# .NET Builtin Type Conversion Overview

How does ExType convert between supported built-in .NET types? This page explains the specifics. 

## What built-in types are supported?

ExType knows how to convert from and to:

- `string`
- `char`
- `bool`
- `byte`, `sbyte`
- `int`, `uint`, `short`, `ushort`, `long`, `ulong`
- `float`, `double`, `decimal`

## `.ToString()`

When converting to a string, the `.ToString()` method implemented on every type (its on `object`, which is implemented by everything) is not overridden by an extension method or replaced. This may not provide the best conversions between builtin types, however this is done to leave custom `.ToString()` methods intact, if a developer takes the time and effort to implement a proper method for their type.

## Converting between numeric types

Conversions between values will occur, however if they fall out of range (assigning a negative number to an unsigned value or assigning a number too large for a specified type), a [`TypeConversionException`](Shared.TypeConversionException) will be thrown.

If a non-integer type (`float`, `double`, `decimal`) is converted to an integer type (`byte`, `sbyte`, `int`, `uint`, `short`, `ushort`, `long`, `ulong`), it will be rounded to the closest integer.

## Converting from numeric types to other types

If converting an integer type to a `char`, the integer will be converted to a `ushort` and then casted to `char` - this will get the ASCII character for that code.

If converting a non-integer type to a `char`, it will be rounded and then converted the same way as an integer type.

If converting a number to `bool`, a value of `0` will be false, anything else will be `1`.

## Converting from `bool`

When converting to a numeric type, the value will be either `1` for true or `0` for false.

The same is true for `char`s, but using the characters for `'1'` and `'0'`, not the ASCII or Unicode characters with code 1 or 0.

## Converting from `string`

When converting a string to a numeric type, ExType attempts to parse it as either a `long` or `decimal` and then reduce the precision from there. For rules for the precision reduction see *Converting between numeric types* above. If the string cannot be converted into a numeric value then a [`TypeConversionException`](Shared.TypeConversionException) will be thrown.

If converting to a bool, it will first attempt to parse it to a `decimal`, and then convert that to a bool (See *Converting from numeric types to other types* above). If it fails to parse to a double, then the bool will be if the string is not empty (`return s.Length > 0;`).

If converting a single character size string to a char, it will just return the char (`return s[0];`), if the string is any other length, a [`TypeConversionException`](Shared.TypeConversionException) will be thrown.