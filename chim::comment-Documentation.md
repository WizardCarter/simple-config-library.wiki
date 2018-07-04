# `chim::comment`
This is the documentation page for the `chim::comment` class of chimconf. This class serves as a small way of adding comments to a file using the generic `chim::config_file::put` function or the stream insertion (<<) operator.

## Public Members
### `chim::comment(std::string cmnt)`
The basic constructor for a comment. Takes a string representing the comment that will be stored in the object.

### `std::string text`
The internal variable for storing the comment taken in the constructor.

## Example

### Write comment before other content

```c++
using namespace chim;

//create a new config file
config_file file("example.config", config_file::WRITE);
//add some comments and values
file.put(comment("Menu Settings"));
//Note:
//file << comment("Menu Settings");
//would do the same thing
file.put("num_options", 5);
file.put(comment("In Game Settings"));
//or
//file << comment("In Game Settings");
file.put("show_tutorial", false);
file.put("field_of_view", 90);

//write changes to the file
file.write_changes();
//and close it to save memory.
file.close();
```` 
This program produces the following output in `example.config`:
```
#Menu Settings
num_options=5
#In Game Settings
show_tutorial=0
field_of_view=90
```