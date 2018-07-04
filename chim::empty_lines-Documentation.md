# `chim::empty_lines`
This is the documentation page for the `chim::empty_lines` class. This class serves as a simple way of inserting empty lines into a `config_file` using the generic `chim::config_file::put` function.

## Public Members

### `empty_lines(unsigned int num = 1)`
Construct a new `empty_lines` object that represents the specified number of empty lines.

### `unsigned int num_lines`
The number of lines the object represents.

## Example
### Space out data in a file
```c++
using namespace chim;

//make a new config file
config_file file("example.config", config_file::WRITE);
//add a comment up top
file.put(comment("This is the configuration file for game settings"));
file.put(empty_lines(3));
//Note:
//file << empty_lines(3);
//would do the same thing
file.put("difficulty", 2);

//write changes
file.write_changes();
//and close the file to save memory
file.close();
```

This code produces the following output in `example.config`:
```
#This is the configuration file for game settings



difficulty=2
```