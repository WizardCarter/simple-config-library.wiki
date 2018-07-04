# Using Custom Classes with `chim::config_file`
## Introduction
While the standard data types of C++ can be useful, it is often helpful to use your own classes and OOP to make a more intuitive framework. This guide will briefly explain how to make your custom classes work with chimconf's `config_file` class like a standard data type.

## Overloading Operators
The `config_file` class uses `std::stringstream` to convert values to and from the strings used in the internal buffer. Since `stringstream` derives from the generic `ostream` and `istream` classes, we can make custom classes work with chimconf much the same way as making a custom class work with `cin` and `cout`.

Example Custom Class that would work with `config_file`:
```c++
//a class which allows incrementing two seperate values
class dual_counter {
public:
    int a = 0;
    int b = 0;
    //constructor
    dual_counter() {
        //initialize things here...
    }
    dual_counter(int init_a, int init_b) {
        a = init_a;
        b = init_b;
    }
    //for writing the class to the config file
    friend ostream& operator<<(ostream& os, const dual_counter& ct) {  
        os << ct.a << " " << ct.b;  
        return os;  
    }
    //for reading the class from a config file
    friend istream& operator>>(istream& is, dual_counter& ct) {
        is >> ct.a >> ct.b;
        return is;
    }
};
```

The important bits in this snippet are the overloaded operators, `friend ostream& operator<<` and `friend istream& operator>>`. These allow the class to properly interact with streams, including `iostream`s and `stringstream`s. The above class could then be interacted with by chimconf like so:

```c++
using namespace chim;
//write
config_file write_file("example.config", config_file::WRITE);
dual_counter counter;
//do things to the counter here...
write_file.put("my_counter", counter);
write_file.write_changes();
write_file.close();
//read
config_file read_file("example.config", config_file::READ);
read_file.load()
dual_counter other_counter = read_file.get<dual_counter>("my_counter", dual_counter(0, 0));
read_file.close();
```

Remember, when you call `get`, you must specify the class in the template arguments. Unlike other `get*` functions, `get`, also mandates that you specify a default value to return if the variable cannot be found in the buffer.

Further reading:
- [Overloading the Stream Insertion (<<) Operator](https://docs.microsoft.com/en-us/cpp/standard-library/overloading-the-output-operator-for-your-own-classes)
- [Overloading the Stream Extraction (>>) Operator](https://docs.microsoft.com/en-us/cpp/standard-library/overloading-the-input-operator-for-your-own-classes)