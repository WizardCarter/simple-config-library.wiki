# `chim::config_file`
This page provides docmentation for the `chim::config_file` class of chimconf. This class is the meat of the library, so this is a lengthy page.

## Setup functions
Functions necessary to begin writing or reading to/from a file

### `config_file(std::string filename, int mode)`
Initializes a new `config_file`.

Arguments:
- `filename` - the name of the file to read or write to/from
- `mode` - the mode to open the file in (either `config_file::READ` or `config_file::WRITE`)

### `bool open()`
Open the file at the specified `filename` in the specified `mode`. Returns `true` if opening the file was sucessful and returns `false` if it was not.

### `bool write_changes()`
Attempts to write data `put` into the buffer to `filename`. This require the file to be in `config_file::WRITE` mode. Returns `true` if writing was successful, and `false, if it was not.

## Reading Functions
Functions that can only be used in `config_file::READ`mode.

### `bool load()`
Attempts to load the data from the file into the internal buffer for access. Must be ran before using any of the get_* functions. Returns `true` if the data was loaded successfully and `false` if it was not.

### `bool get_bool(std::string name, bool def = false)`
Retrieve a boolean value from the data buffer. Returns the value in the buffer if it could be retrieved, and `def` if it could not.

Arguments:
- `name` - the name of the boolean to retrieve
- `def` - the value to return `name` is not in the buffer, defaults to `false`

### `int get_int(std::string name, int def = 0)`
Retrieve an integer value from the data buffer. Returns the value in the buffer if it could be retrieved, and `def` if it could not.

Arguments:
- `name` - the name of the integer to retrieve
- `def` - the value to return `name` is not in the buffer, defaults to `0`

### `float get_float(std::string name, float def = 0.0f)`
Retrieve a floating point value from the data buffer. Returns the value in the buffer if it could be retrieved, and `def` if it could not.

Arguments:
- `name` - the name of the float to retrieve
- `def` - the value to return `name` is not in the buffer, defaults to `0.0f`

### `double get_double(std::string name, double def = 0.0)`
Retrieve a double value from the data buffer. Returns the value in the buffer if it could be retrieved, and `def` if it could not.

Arguments:
- `name` - the name of the double to retrieve
- `def` - the value to return `name` is not in the buffer, defaults to `0.0`

### `char get_char(std::string name, char def = ' ')`
Retrieve a single character value from the data buffer. Returns the value in the buffer if it could be retrieved, and `def` if it could not.

Arguments:
- `name` - the name of the character to retrieve
- `def` - the value to return `name` is not in the buffer, defaults to ` ` (a single space)

### `std::string get_string(std::string name, std::string def = "")`
Retrieve a string value from the data buffer. Returns the value in the buffer if it could be retrieved, and `def` if it could not.

Arguments:
- `name` - the name of the string to retrieve
- `def` - the value to return `name` is not in the buffer, defaults to `""` (an empty string)