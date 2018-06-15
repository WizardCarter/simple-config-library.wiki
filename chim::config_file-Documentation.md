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

### `bool load()`
Attempts to load the data from the file into the internal buffer for access. This requires the file to be in `config_file::READ` mode. Returns `true` if the data was loaded successfully and `false` if it was not.

### `bool write_changes()`
Attempts to write data `put` into the buffer to `filename`. This require the file to be in `config_file::WRITE` mode. Returns `true` if writing was successful, and `false, if it was not.