# Supported Data Types

## Str Class

The Str class is used to generate strings of a specific data type. By default, the data type is "word". The data_type parameter usage is similar to the usage in fake, supporting various common types.

### Initialization Method

```
Str(data_type="word")
```

- data_type (optional): Specifies the type of data to generate, default is "word". The supported types are similar to those used in fake.

### mock Method

```
mock()
```

Returns a random string of the specified data type.

### match Class Method

```
match(value: str)
```

Returns the appropriate Str class instance based on the input string value. If value is a digit string, it returns a StrInt instance; if value is a float string, it returns a StrFloat instance; otherwise, it returns a Str instance.

### Examples of Supported data_type

- word
- name
- address
- email
- text
The usage of these types is similar to their usage in fake.

### Example

```
# Generate a "word" type string by default
s = Str()
print(s.mock())

# Generate a "name" type string, e.g. Michelle Mendez
s = Str(data_type="name")
print(s.mock())

# Match and generate the corresponding type instance based on the input value
s = Str.match("123")
print(s.mock())  # This will return a StrInt instance, e.g. 8907407153424553311
```



## Int Class
The Int class is used to generate random integers. You can specify the number of bytes and whether the integer is unsigned.

### Initialization Method

```
Int(byte_nums=64, unsigned=False)
```

- byte_nums (optional): Specifies the number of bytes for the integer, default is 64.
- unsigned (optional): Specifies whether the integer is unsigned, default is False.

### mock Method

```
mock()
```

Returns a random integer within the specified range.

### UInt and Int Subclasses
These subclasses are used to generate integers of specific byte sizes, either unsigned or signed.

- UInt8: Generates an 8-bit unsigned integer
- Int8: Generates an 8-bit signed integer
- UInt16: Generates a 16-bit unsigned integer
- Int16: Generates a 16-bit signed integer
- UInt32: Generates a 32-bit unsigned integer
- Int32: Generates a 32-bit signed integer
- UInt: Generates a 64-bit unsigned integer 

### Initialization Method

```
UInt8()
Int8()
UInt16()
Int16()
UInt32()
Int32()
UInt()
```

### mock Method

```
mock()
```

Returns a random integer of the specified type and byte size.

### Example

```
# Generate a 64-bit signed integer
i = Int()
print(i.mock())

# Generate a 64-bit unsigned integer
ui = UInt()
print(ui.mock())

# Generate an 8-bit unsigned integer
ui8 = UInt8()
print(ui8.mock())

# Generate an 8-bit signed integer
i8 = Int8()
print(i8.mock())

# Generate a 16-bit unsigned integer
ui16 = UInt16()
print(ui16.mock())

# Generate a 16-bit signed integer
i16 = Int16()
print(i16.mock())

# Generate a 32-bit unsigned integer
ui32 = UInt32()
print(ui32.mock())

# Generate a 32-bit signed integer
i32 = Int32()
print(i32.mock())
```

## Float Class
The Float class is used to generate random floating-point numbers. You can specify the maximum number of digits to the left and right of the decimal point, and whether the number is unsigned.

### Initialization Method

```
Float(left=2, right=2, unsigned=False)
```

- left (optional): Specifies the maximum number of digits to the left of the decimal point, default is 2.
- right (optional): Specifies the maximum number of digits to the right of the decimal point, default is 2.
- unsigned (optional): Specifies whether the floating-point number is unsigned, default is False.

### mock Method

```
mock()
```

Returns a random floating-point number within the specified range. If unsigned is False, the returned value will be positive.

### get_datatype Method

```
get_datatype()
```

Returns the data type name.

### Example

```
# Generate a floating-point number with default range
f = Float()
print(f.mock())  # e.g., 12.34

# Generate an unsigned floating-point number with specified range
f_unsigned = Float(left=3, right=4, unsigned=True)
print(f_unsigned.mock())  # e.g., 123.4567

# Get the data type name
print(f.get_datatype())  # Output: "Float"
```

## Bool Class
The Bool class is used to generate random boolean values. It can also check if a given value is of boolean type.

### mock Method

```
mock()
```

Returns a random boolean value (True or False).

### match Method

```
match(value)
```

Checks if the given value is of boolean type.

### Example

```
# Generate a random boolean value
b = Bool()
print(b.mock())  # e.g., True or False

# Check if a value is of boolean type
print(Bool.match(True))  # Output: True
print(Bool.match(1))     # Output: False
```

## Datetime Class
The Datetime class is used to generate random dates and times. You can specify the date format and time delta.

### Initialization Method

```
Datetime(date_format="%Y-%m-%d %H:%M:%S", **kwargs)
```

- date_format (optional): Specifies the format of the date and time, default is "%Y-%m-%d %H:%M:%S".
- kwargs (optional): Specifies time deltas like days, seconds, microseconds, milliseconds, minutes, hours, weeks.

### mock Method

```
mock()
```

Returns a random date and time within the current time range. If a time delta is specified, the returned date and time will be a random time within the range of current time minus and plus the delta.

### match Method

```
match(value)
```

Checks if the given string value matches any of the defined date formats.

### get_datatype Method

```
get_datatype()
```

Returns the data type name and date format.

### Example

```
# Generate current date and time with default format
dt = Datetime()
print(dt.mock())  # e.g., "2024-06-26 15:32:45"

# Generate a random date and time with specified format and time delta
dt_with_delta = Datetime(date_format="%Y-%m-%d %H:%M", days=2, hours=5)
print(dt_with_delta.mock())  # e.g., "2024-06-24 10:27"

# Check if a date string matches any of the defined date formats
print(Datetime.match("2024-06-26 15:32:45"))  # Output: "%Y-%m-%d %H:%M:%S"
print(Datetime.match("2024-06-26T15:32:45"))  # Output: "%Y-%m-%dT%H:%M:%S"

# Get the data type name and date format
print(dt.get_datatype())  # Output: "Datetime_%Y-%m-%d %H:%M:%S"
```
