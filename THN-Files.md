# THN Files (.thn)
(Note: This concerns the compiled format, **not** the plain-text files).

The Freelancer engine stores cutscenes and animations in a format which it calls _Thorn_. Thorn is a modified subset of Lua 3.2, and reads standard Lua 3.2 bytecode that can be compiled by LuaC32.exe.

## Data Types
### LuaString
| Field        | Description                                                                     |
|--------------|---------------------------------------------------------------------------------|
|int32 length  | The length of the string                                                        |
|char[] string | A null-terminated ASCII string `length` bytes long (not present if length == 0) |

## File Structure
Every .thn file consists of a header, followed by a single prototype object.

### Header
| Field             | Description                                                                   |
|-------------------|-------------------------------------------------------------------------------|
| byte idChunk      | Must always be equal to 0x1B                                                  | 
| char[3] LUA       | Must always be equal to "Lua" (ASCII)                                         |
| byte version      | Must always be equal to 0x32 (Lua 3.2)                                        |
| byte sizeOfReal   | If == 8, `double` is a double. Otherwise it's a LuaString                     |
| double testNumber | **Only present if sizeOfReal != 0**. Must be equal to 3.14159265358979323846E8|

All the fields in this structure must be valid for the file to be a valid .thn file.

### Prototype
| Field                  | Description                                                           |
|------------------------|-----------------------------------------------------------------------|
| int32 linesDefined     | Debugging information. Can be ignored.                                |
| LuaString Source       | Name of the source file (usually null)                                |
| int32 codeSize         | Size of the bytecode in bytes                                         |
| byte[] bytecode        | The bytecode for the function (`codeSize` bytes long)                 |
| int32 localCount       | Amount of local variables the function has. (usually 0 for Freelancer)|
| Local[] locals         | The function's local variables                                        |
| int32 constCount       | Amount of constants the function has.                                 |
| Constant[] constants   | The function's constants                                              |

### Local
| Field          | Description                                   |
|----------------|-----------------------------------------------|
| int32 line     | The line the local was defined on (can be -1) |
| LuaString name | The name of the local                         |

### Constant
| Field      | Description |
|------------|-------------|
| int32 type | The type of the Constant. <ul><li>-1 = double</li><li>-2 = LuaString</li><li>-4 = Prototype</li><li>-6 = Nil</li> |
Following a constant is a value of the type specified in `type`

## Virtual Machine
TODO: Fill in.