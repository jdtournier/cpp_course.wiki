[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/jdtournier/cpp_course?quickstart=1)

# File Input/Output (I/O)

An essential aspect of any program is the ability to handle *data*, and data are typically stored in *files*. For our programs to become genuinely useful, we need to be able to load data from file and write data back to file. In C++, file input and output is done through [C++ streams](https://www.geeksforgeeks.org/cpp/file-handling-c-classes/).

C++ provides several such streams, which all share many aspects of their interface. We have already been using two such streams extensively: `std::cout` and `std::cin`. To interact with files, we can use:
- `std::ifstream`: an object representing an *input file* stream.
- `std::ofstream`: an object representing an *output file* stream.
- `std::fstream`: an object representing a more general *file* stream (rarely used in practice).

To illustrate the use of C++ streams, we are going to write a small program to load a vector of values from a file with the following content:
```
87 79 83 103 72 109 102 106 96 83 109 102 105 95 94 85 77 89 86 95 90 109 80 95 77 74 105
```
<br>

> ▶️ Create an empty file, and copy the sequence of numbers above into it. Save it under a suitable name, such as `data.txt`. 
>
> Verify that you have created the file successfully using the `cat` command in the terminal. For example, if your file was called `data.txt`, type:
> ```sh
> cat data.txt
> ```

<br>

To make use of C++ *file* streams, we need to `#include` the `<fstream>` header file:
```cpp
#include <fstream>
```

## Loading data from file

### Opening a file for reading

The first step when interacting with files is *open* the file. This essentially asks the operating system to locate the file based on the filename provided, and assuming the file exists and we have permissions to access it, set things up for us to start reading the data in the file, starting from the beginning of the file.

The code below illustrates how to do this:
```cpp
std::ifstream infile;
infile.open ("data.txt");
```
In the above, the first line creates an *instance* of an input file stream. The second line asks the stream to open the file "data.txt". 

> [!TIP]
> This can be done in a single statement, using the [`std::ifstream` class constructor]() (we will see more about class constructors in later sessions):
> ```cpp
> std::ifstream infile ("data.txt");
> ```
> This form is very widely used in practice.

However, whenever we interact with files, there is always scope for [runtime errors](https://www.geeksforgeeks.org/dsa/runtime-errors/) to occur: the file may not exist, or maybe we mistyped the name. Maybe we don't have the right permissions to open it. Or maybe it's in a different folder from our current working directory. However we look at it, it's always a good idea to check whether the file was successfully opened before trying to do anything further!

#### Checking for errors

C++ streams provide a lot of functionality to check for errors. However, in practice it is generally sufficient to use the stream as a *condition* in an `if` statement, like so:
```cpp
if (!infile) {
  // an error occurred!
}

if (infile) {
  // everything is OK, we can proceed
}
```

> [!TIP]
> For the *very* motivated reader: this is achieved through overloading the [NOT `!` logical operator](https://www.geeksforgeeks.org/cpp/cpp-logical-operator-overloading/) and the [`bool` conversion operator](https://www.learncpp.com/cpp-tutorial/overloading-typecasts/) &ndash; the first of which we will cover in a later session.

If an error did occur, there is no point in proceeding with the subsequent steps! The error needs to be handled gracefully. At the very least, the program needs to report the failure to the user, providing as much information as is reasonable to allow the user to understand the mistake and rectify it. After that, in most cases, the only sensible course of action is to abort the program, and let the user try again with (for example) a different filename.

<br>

> ▶️ Create a C++ program with the following content:
> ```cpp
> #include <iostream>
> #include <fstream>
> #include <string>
>
> int main()
> {
>   std::string filename = "data.txt";
>
>   std::ifstream infile (filename);
>   if (!infile) {
>     std::cerr << "ERROR: failed to open file \"" << filename << "\" for reading - aborting\n";
>     return 1;    // <- we return from main() with a non-zero exit code
>   }
>
>   std::cout << "File \"" << filename << "\" opened successfully\n";
>
>   return 0;
> }
> ```
> Compile your program, and verify that you are able to load the file. Note that you may need to amend the filename to match the one you used for your data. 
>
> Try changing the name of the file, and running the program again: does your program correctly identify the error? What if you move the file to a different folder?

<br>


#### A note about the exit code

In the above example, you will have noticed that when an error occurred, we halt the execution of the program by returning a non-zero value. There are two things to point out here:
- Returning from the `main()` function is how our program finishes its execution normally (i.e. without crashing or some other uncontrolled exit).  This only applies to `main()`: returning from any other function will obviously not have the same effect (it simply returns control to the caller of our function).
- The value that we return (an `int`) is used to signal success or failure to the operating system. By convention, a status of zero indicates successful completion. Any other value indicates failure of some nature. There are no fixed conventions regarding the *meaning* of non-zero exit codes, though some programs do use different exit codes to signal different types of failures.  In general, it is sufficient to return with an exit code of one to indicate failure (you are welcome to use other exit codes if you find you have a need for them!). 

> [!TIP]
> We can [query the exit code of the last command](https://www.geeksforgeeks.org/linux-unix/how-to-use-exit-code-to-read-from-terminal-from-script-and-with-logical-operators/) that we ran on the terminal by requesting the value of the special shell variable `$?` using the [echo command](https://www.geeksforgeeks.org/linux-unix/bash-scripting-bash-echo-command/). For example:
> ```sh
> @user ➜ /workspaces/oop_codespace (codespace) $ ./main
> ERROR: failed to open file "wrong_file.txt" for reading - aborting
> @user ➜ /workspaces/oop_codespace (codespace) $ echo $?
> 1
> ```

> [!TIP]
> For readers interested in becoming command-line power users: the shell provides constructs that allow us to execute one command based on whether the previous command completed successfully. This can be used to compile and run our code *if it compiled successfully* all on a single line, for example:
> ```sh
> @user ➜ /workspaces/oop_codespace (codespace) $ g++ main.cpp -o main && ./main
> ```
> You are encouraged to get familiar with and make use of this construct in this course, as it mean you can recompile and run your code after making some modifications to it simply by pressing the up ⬆ arrow in the terminal (to recall the previous command) and pressing return ↵. 
>
> The use of the `&&` [chaining operator](https://www.geeksforgeeks.org/linux-unix/chaining-commands-in-linux/) means that the first command (before the `&&` operator) is run, and *if its exit code is zero*, the second command (after the `&&` operator) is invoked.  There are other operators available, which you can look up online if interested.


#### A note about standard output and standard error

In the above example, you may also have noticed that rather than printing out to terminal using the `std::cout` standard output stream, we have instead used the `std::cerr` *standard error* stream. To understand this, we need to explain a bit more about the [standard streams](https://en.wikipedia.org/wiki/Standard_streams).

On Unix-like systems, all programs start with three standard streams: standard input, standard output and standard error. In C++, these are made available for use within our program via the `std::cin`, `std::cout` and `std::cerr` C++ stream objects. Note however that *any* program will have these standard streams, regardless of which programming language is used: this applies equally to programs written in C, Java, Fortran, Python, or BASH scripts!

By default:
- Standard input is connected to the terminal, and allows programs to read input typed in by the user, as we have seen in earlier examples. 
- Standard output is also connected to the terminal, but in the other direction, and allows programs to display their output in text form. Again, we have seen plenty of examples of this already.
- Standard error is *also* connected to the terminal, similarly to standard output. Consequently, anything we print on the standard error stream will (by default) also appear on the terminal. 

There are subtle differences in the way that the standard output and standard error streams work, but the main difference lies in their *intended purpose*: standard output is intended to be used for the *expected output* of the program (e.g. the result of some computation), while standard error is intended to be used for error and progress reporting. 

It may seem odd to separate these into two distinct streams when both end up being printed on the terminal. The rationale behind that choice is that any of the standard streams can be *redirected* to or from a file, or to or from some other program, etc. (you can read about it online if you're *really* interested, e.g. [on this page](https://www.digitalocean.com/community/tutorials/an-introduction-to-linux-i-o-redirection)). While this is beyond the scope of this course, **it is nonetheless good practice to use `std::cerr` to report errors, and `std::cout` to print out the expected output**.

### Reading the data

Once the file stream is open, we can use it in much the same way we have been using `std::cin` so far: with the stream extraction operator (`>>`):
```cpp
int n;
infile >> n;
```
As before, we can use this to read several values one after the other:
```cpp
int a, b, c;
infile >> a >> b >> c;
```
<br>

> ▶️ Modify your C++ program to read the first three values, and print them out to the terminal to verify.

<br>

After every operation, we can check for errors in the same way as before.  Genuine errors are rare in this context, but one very common reason for the stream to report a `false` status here is that we have reached the end of the file: there is no data left to read from the file. We can use this to keep reading all the values one after the other until the end of file. The code snippet below reads each value from the file and prints it out on the terminal, one at a
time:
```cpp
int n;
while (true) {
  infile >> n;
  if (!infile)
    break;
  std::cout << n << "\n";
}
```
In fact, we can write this in an even more compact way:
```cpp
int n;
while (infile >> n)
  std::cout << n << "\n";
```

> [!NOTE]
> For the interested reader: as we'll see in later sessions when we cover [operator overloading](5A-operator-overloading), this works because `infile >> n` returns (a reference to) the `infile` stream, so that it can be used again for the next operation. This allows us to test whether the stream is still error-free immediately *after* the attempt to read the next value, which is exactly what we need for this to work!


### Closing the stream

Once we are done reading from the file, we can use the stream object's `close()` method to explicitly close the file: 
```cpp
infile.close();
```
It is good practice to close any open files as soon as we are done reading from them, since our program can only hold a limited number of files open at the same time. Holding too many files open means we may encounter an error such as ["Too many open files"](https://www.geeksforgeeks.org/linux-unix/how-to-fix-the-too-many-open-files-error-in-linux/).

However, note that any stream left open will automatically be closed when the stream object is destroyed: this happens when it goes out of scope, and its lifetime is over (this happens in the [class destructor]((4B)-Basics-of-Object-Oriented-Programming:-classes.md), which we'll cover in more detail later in the course). This is an example of the [Resource Acquisition Is Initialization (RAII)](https://en.wikipedia.org/wiki/Resource_acquisition_is_initialization) programming idiom to ensure resources are freed when no longer required (again, we will cover this in more detail later in the course).

For our program, this happens at the end of the enclosing function or code block. It is therefore rarely necessary for us to explicitly close the file, as long as the stream object we used to read from the file is about to be destroyed anyway. To illustrate using our code so far:
```cpp
#include <iostream>
#include <fstream>
#include <string>

int main()
{
  std::string filename = "data.txt";

  std::ifstream infile (filename);
  if (!infile) {
    std::cerr << "ERROR: failed to open file \"" << filename << "\" for reading - aborting\n";
    return 1;    // <- we return from main() with a non-zero exit code
  }

  std::cout << "File \"" << filename << "\" opened successfully\n";

  int n;
  while (infile >> n)
    std::cout << n << "\n";

  infile.close(); // <- unnecessary: infile is about to be destroyed when main() returns

  return 0;
}
```
In the code above, we invoked the `close()` method explicitly, but there is no need to do this since we are about to return, implying that the `infile` variable is about to be destroyed anyway, which we know will close the file (if it was left open). There are cases where you may wish to explicitly close and re-open the file (or some other file) at a later point, but in most cases, it is sufficient to rely on this behaviour.

<br>

> ▶️ Modify the code above to compute and display the mean value of the data in the file.
> 
> *[🔍 check your answer](../blob/3A_answers/examples/3A/compute_mean_from_data_in_file/main.cpp)*

<br>


### Loading data into a vector

So far, we have seen how to read the data one (or a few) variable(s) at a time, and in some cases this may be sufficient (as shown in the previous example). However, typically we will want to load the data into a suitable data structure for further processing. The data file we have been looking at is very simple, and in this case we can load all the values into a `std::vector`. 

<br>

> ▶️ Modify the code above to load the data into a vector, and report the size of the vector on the terminal.
> 
> *[🔍 check your answer](../blob/3A_answers/examples/3A/load_data_from_file/main.cpp)*

<br>

Since loading data of this nature is something we are likely to use repeatedly, it's a good idea to write a function for it. This allows us to use that function at other points in the code (improving code re-use) and ensure that if there is a bug in our code, we only need to fix it in one place (improving code maintainability). It also allows the code calling our function to state its intent more clearly (improving code readability).

<br>

> ▶️ Write a C++ function to load the data from the file, whose filename will be provided as an argument, and return the loaded data as a suitable data structure.
>
> Modify your `main()` to make use of this function, and test it by loading a data file and reporting the number of entries in the file.
> 
> *[🔍 check your answer](../blob/3A_answers/examples/3A/load_data_from_file_using_a_function/main.cpp)*

<br>

When doing the previous exercise, you may have wondered how to handle any errors that may occur when opening the file. Now that the file handling code is no longer in `main()`, we cannot simply return from our data loading function and expect the program to stop. There are a number of ways of dealing with this, which we'll cover later on in this session.

## Writing data to file

The steps involved in writing data to file follow a similar pattern to that used for reading from file. The main difference is that we use a `std::ofstream` object to represent the output file stream, and use the stream insertion operator (`<<`) to push the data into the stream, just like we did with `std::cout`. 

Let's illustrate this with a simple example:
```cpp
#include <iostream>
#include <fstream>
#include <string>

int main()
{
  std::string filename = "data_out.txt";

  // Note we are using a std::ofstream here:
  std::ofstream outfile (filename);
  if (!outfile) {	
    std::cerr << "ERROR: failed to open file \"" << filename << "\" for writing - aborting\n";
    return 1;
  }

  // Now the file has successfully been opened for writing, 
  // we can use it with the stream insertion operator,
  // in exactly the same way as with std::cout: 
  outfile << "The demonstration code successfully wrote this line to the file \"" << filename << "\"\n";

  return 0;
}
```

<br>

> ▶️ Create a C++ project with the code above, compile it and run it. Check that the output file has indeed been produced (using `ls` or the file explorer sidebar). Inspect the contents of the file produced (using `cat` or `less` on the command-line, or by opening it in the editor). Do the contents match what you were expecting?

<br>

In practice, we will want to write more complex data than just a line of text: we will also typically be processing data, and writing the processed data back to file.

<br>

> ▶️ Modify your code by adding in the data loading function you wrote in the exercise before the last one. Use it to load the data from the `data.txt` file, and then write back to the output file the pair-wise difference between the consecutive values in the input file (i.e. the output should consist of the $x_{n+1}-x{n}$ for $n = 1 \rightarrow N-1$).
>
> *[🔍 check your answer](../blob/3A_answers/examples/3A/write_modified_data_to_file/main.cpp)*
 
<br>

As before, this kind of operation is likely one that we will perform many times: it makes sense to write a function for it, for the same reasons. 

<br>

> ▶️ Write a C++ function to write a vector of data to file, whose filename will be provided as an argument.
>
> Modify your `main()` to make use of this function, and test it by loading a data file (using your data loading function), computing the pairwise difference between the input values, then writing these values to file using your data writing function. 
> 
> *[🔍 check your answer](../blob/3A_answers/examples/3A/write_data_to_file_using_a_function/main.cpp)*

<br>


## Reading data line by line

Sometimes we need to read data one line at a time. For example, we may be loading a table of data, where each row represents the data for a different patient. Here is an example data file of this type:
```
PAT1    88.463    92.266    92.755    92.256    90.148    88.972    95.185    89.761    89.280    91.188
PAT2   117.401   115.977   118.270   119.454   118.628   116.652   116.568   117.018   114.156   118.012
PAT3   127.005   123.632   126.519   123.053   122.599   126.559   126.635   126.526   126.515   121.434
PAT4   107.296   106.539   108.591   105.687   105.466   105.288   107.952   104.837   107.051   108.256
PAT5    97.993   100.600    99.548    98.776    99.823   103.925   100.073   102.335   100.686   100.190
```

<br>

> ▶️ Create a data file called `patient_data.txt`, and copy the contents above into it.
>
> Now write a C++ program to load this data file using your data loading function. Compile it and run it. Does it work as expected?

<br>

There are two issues with the data shown above:
- There are text identifiers for each patient, which can't be interpreted as numbers. Yet our code expects integers for all values.
- Our code keeps reading values until the end of the file, loosing any sense of the original *tabular* nature of the data. 

To be able to load this kind of data, we need to be able to read the data *one line at a time*: this is where the `std::getline()` function comes in handy. This is what the function looks like, at its most basic (have a look at [the online documentation](https://en.cppreference.com/w/cpp/string/basic_string/getline.html) for further details):
```cpp
std::stream& std::getline (std::stream& input, std::string& line);
```

We can use it in a similar as before, within a while loop. For example, assuming we have opened the file using the `infile` stream:
```cpp
int n = 0;
std::string line;
while (std::getline (infile, line)) {
  std::cout << "line " << n++ << ": \"" << line << "\"\n";
}
```

<br>

> ▶️ Modify your code to use the code snippet above, then compile it and run it. Verify that it works as expected.

<br>

This works better, but how do we extract the data from each line, now that we have each line as a `std::string`? For this, we can use another type of C++ stream: the *string* stream.

## Using a string as a stream

C++ provides a set of objects that we can use to treat a *string* as if it were a *stream*. This may seem odd, but if you think about it, a file really is just a sequence of bytes, and a string is just a sequence of characters &ndash; and characters are also bytes! 

Just as for the file streams, [C++ provides three string streams](https://www.geeksforgeeks.org/cpp/stringstream-c-applications/):
- `std::istringstream`: to treat a string as an *input* stream
- `std::ostringstream`: to treat a string an an *output* stream
- `std::stringstream`: for the rare cases where we might want to both read from and write to the string as a stream

These are all declared in the `<sstream>` header file.

Let's use this to handle our data file:
```cpp
int n = 0;
std::string line;
while (std::getline (infile, line)) {
  std::istringstream linestream (line);
  std::string patient_ID;
  linestream >> patient_ID;
  std::cout << "line " << n++ << ": patient ID \"" << patient_ID << "\"\n";
}
```

<br>

> ▶️ Modify your code using the code snippet above, and extend it to count the number of measurements for each patient (the number of integers on the same line *after* the patient ID). Compile it and verify that it works as expected.
>
> *[🔍 check your answer](../blob/3A_answers/examples/3A/read_data_line_by_line/main.cpp)*

<br>

> ▶️ Modify your code by moving all the code to read from the file into a dedicated function, which takes the name of the file to load as an argument, and returns the data in a suitable data structure. Your code can discard the patient IDs (we will see how to handle them in later sessions).
> 
> Now modify your `main()` function to make use of this function to compute and display the mean value of the measurements for each patient.
>
> *[🔍 check your answer](../blob/3A_answers/examples/3A/read_data_line_by_line_using_a_function/main.cpp)*

<br>

> [!TIP]
> In the exercise above, you may find it useful to use the `auto` keyword when declaring the `data` vector in your `main()` function &ndash; assuming you are assigning the return value of your `load_patient_data()` function to that variable when declaring it. This works because the compiler already knows what type the `load_patient_data()` function should return, based on its earlier declaration. This is when the `auto` keyword starts to become more useful: it is considerably easier and less error-prone to write `auto` rather than the full type declaration, without losing much of the code's expressiveness.   

Hopefully, by now you can see how we can use the combination of `std::getline()` and C++ string streams to handle data stored in different ways. 


# Command-Line Arguments

So far, our programs have assumed that the name of the file to be processed is known: we have *hard-coded* the filename into our program. This is obviously not realistic: our program will hopefully be used to process lots of different files! We cannot ask the users of our program to change the name of the file to be processed within the program's source code and recompile it every time they process a file with a different name. We need to allow the user to provide the filename to our program *at runtime*. 

There are several ways to do this: we could for example *prompt* the user to enter the filename and read it from `std::cin`. However, there is a better way: via *command-line arguments*.

You should already know about [command-line arguments from the first session]((1A)-Getting-started-with-programming-with-C++#more-about-commands): you have already been using them routinely to [compile your code]((1A)-Getting-started-with-programming-with-C++#compiling-the-code)! This time, we are going to learn how to pass command-line arguments to your program. 

## The `main()` declaration

To have access to the command-line arguments, we first need to modify the arguments of our `main()` function as follows:
```cpp
int main (int argv, char* argv[])
```
We have two new arguments:
- `argc` is an integer that will be set to the number of arguments passed to your program.
- `argv` is a C-style array of C-style strings ([see previous session]((2B)-Arrays-and-Standard-Library-containers.md)).

The `argv` is referred to as the *argument vector*, and is provided to our `main()` using a syntax and format inherited from C, which can be difficult to get to grips with. Thankfully, it is relatively easy to use: it is just an array of strings, which we can index using the subscript operator (`[]`). It is however important to ensure we only ever try to access arguments within valid bounds: from zero up to (but not including) `argc`. 

For example:
```cpp
#include <iostream>

int main (int argc, char* argv[])
{
  std::cout << "Number of arguments: " << argc << "\n";
  for (int n = 0; n < argc; n++)
    std::cout << "  argument " << n << ": \"" << argv[n] << "\"\n";
  return 0;
}
```

<br>

> ▶️ Create a C++ program with the code shown above. Compile it and run it. Try providing different numbers of arguments to it. 

<br>

> [!NOTE]
> The first argument is always the *name of the command*, as invoked on the command-line. The arguments you will typically want to use start from index 1.


## Accessing the command-line arguments

As you can see, this allows us to provide information such as the filename of the input file, the filename of the output file, and/or any other parameter that the program needs via the command-line, without needing to recompile. 

<br>

> ▶️ Modify your earlier program to read the patient data file, so that you can provide the filename via the commmand-line. Compile it and test it by providing it with the name of the patient data file as a command-line argument.
>
> What happens if you run your program *without* an argument? For your program to be *robust*, it should be able to gracefully handle this case, which means it needs to check that it has *at least* the number of arguments required (you may also wish to ensure it has *exactly* the number of arguments expected, this depends on exactly what the program is intended to do). Modify your code to check this before trying to open the file. 
> 
> *[🔍 check your answer](../blob/3A_answers/examples/3A/using_command_line_arguments_to_read_file/main.cpp)*
 
<br>


> [!TIP]
> When the wrong number of arguments are provided to the command, it's always helpful to display not just an error message, but also a brief summary of how your command expects to be invoked: this message is often referred to as the [command usage](https://en.wikipedia.org/wiki/Usage_message). For example, this could look something like this:
> ```
> ERROR: expected name of data file to be provided as first argument
>
> Command usage:
>   mycommand input threshold output
>
>   - input:      name of input file to be processed
>   - threshold:  cutoff value used in processing
>   - output:     name of output file where results will be stored
> ```
> This can be as informative as you wish, and will be appreciated by anyone using your program (including your future self!) &ndash; but it's best to keep it short and to the point.


## Handling non-string arguments

In many cases, we will be providing arguments such as filenames that can immediately be represented as *strings* within our program. But we will also often wish to provide numeric parameters: for example, the ID of the patient to be processed, or some threshold value or other parameter. How do we convert the corresponding argument (a string) into the requisite data type representation (an `int`, `float`, etc.)?

C++ provides a handful of convenience functions to handle this:
- `std::stoi()`: convert its argument (a `std::string`) and return the corresponding integer value as an `int`.
- `std::stod()`: convert its argument (a `std::string`) and return the corresponding floating-point value as a `double`.

These are declared in the `<string>` header file.

For example:
```cpp
#include <iostream>
#include <string>

int main (int argc, char* argv[])
{
  if (argc < 2) {
    std::cout << "ERROR: expected floating-point parameter\n";
    return 1;
  }

  double value = std::stod (argv[1]);
  std::cout << "value provided in argument: " << value << "\n"; 

  return 0;
}
```

> [!NOTE]
> You may have noticed in the code above that we are passing `argv[1]` as an argument to `std::stod()`, but `argv[1]` is of type `char*`, while `std::stod()` expects an argument of type `std::string`. How does this work? 
>
> The answer is that in such cases, when a variable of some type is used in a context that expects a variable of a different type, the compiler is allowed to perform one [implicit type conversion](https://en.cppreference.com/w/cpp/language/implicit_cast.html) if one is available. Since we can create an instance of a `std::string` from a `char*`, the compiler can perform the conversion for us (this conversion relies on the existence of a suitable `std::string` constructor, which we'll discuss later in the course).


<br>

> ▶️ Create a C++ program and copy the code above into it. Compile it and try it with different arguments. What happens if the argument you provide can't be converted to a floating-point value? 

<br>

> ▶️ Modify your program to read an integer rather than a floating-point value, and test it.

<br>


# Dealing with errors: exception handling

We have already mentioned the need for programs to gracefully handle errors: it is important to provide detailed feedback to the user regarding the nature of the error, and to deal with the problem if possible (often simply by stopping the program at this point). 

When an error occurs within `main()`, we saw that it is possible simply to `return` with a non-zero exit code, and that provides a clean way to exit the program. However, this is not possible when the error occurs within a different function (which may be much higher up the call stack!). 

The traditional C approach to this is to have all functions return an `int`. A return value of zero indicates success, and any non-zero exit code indicate a failure of some kind, with different values potentially indicating different types of failure. This leads to code that looks like this:
```cpp
int load_data (const std::string& filename, std::vector<int>& data)
{
  std::ifstream infile (filename);
  if (!infile)
    return 1;
  ...
}

...

int main(int argc, char* argv[])
{
  std::vector<int> data;
  if (load_data (argv[1], data)) {
    std::cerr << "Some error occurred when loading the data\n";
    return 1;
  }
  ...
}
```

This has several drawbacks:
- The calling code must *always* check for errors, and handle them appropriately at this point
- The return value can no longer be used to return the expected output.
- All outputs of a function are to be provided as arguments and passed by reference, so that the function can assign the expected output values to them.
- This means all output variables must be declared *before* the function call, so that they can be provided to the function.
- The code itself contains a mix of the intended logic and error handling (and often more error handling than logic!), which obscures the intent of the code.

C++ provides an alternative way to handle runtime errors using [exceptions](https://www.geeksforgeeks.org/cpp/exception-handling-c/), which avoids most of these drawbacks. To see how this works, let's modify the example above to use exceptions. 


## Throwing exceptions

When an error is detected, the code may *throw* an exception. This is done using the `throw` keyword, followed by an instance of the exception we wish to throw. Technically, we can throw any variable of any type; however, in practice, the C++ standard provides standard types that are designed to be used for this purpose. 

These exceptions are declared in the `<stdexcept>` header, which needs to be `#include`d in our program. These standard exceptions allow an error message to be provided, which will then be accessible to the error handling code, and will hopefully provide some useful context for the user. 

There are [many types of exceptions](https://en.cppreference.com/w/cpp/error/exception.html), but most of the time, the most appropriate one for us to use is `std::runtime_error`.

Let's see how this looks in our code:

```cpp
...
#include <stdexcept>

std::vector<int> load_data (const std::string& filename)
{
  std::ifstream infile (filename);
  if (!infile)
    throw std::runtime_error ("failed to open file \"" + filename + "\" for reading");

  int n;
  while (infile >> n)
    data.push_back (n);

  return data;
}
```

Note that in the event of an error, we only need to `throw` an instance of `std::runtime_error`, constructed with a suitable error message. 

<br>

> ▶️ Modify the code you wrote earlier to load a simple file to throw an exception as shown above. Compile it and test it by providing an non-existent file. What happens? 
> 
> *[🔍 check your answer](../blob/3A_answers/examples/3A/throwing_exceptions/main.cpp)*

<br>

This relies on the *default exception handler*, which is invoked only if there has been no attempt at *catching* our exception. What the default exception handler does depends on the specific implementation, but it will typically display the error message that you provided (potentially with other generic error messages).  As you can see, for many purposes, this already provides a way to cleanly exit the program, while providing useful feedback to the user.

However, in many cases, we will want to handle errors differently. For this, we need to *catch* exceptions.


## Handling exceptions

To handle the exception, we need to enclose the code that might throw an exception within a `try` block. If an exception is thrown, control will immediately pass to the matching `catch` block. By *matching*, we mean that the *type* of the exception thrown matches the type of the argument stated in the `catch()` call.

For our example, this might look like this:

```cpp
int main(int argc, char* argv[])
{
  try { 
    // we keep the code we want to run within the try{} block:

    if (argc < 2)
      throw std::runtime_error ("expected at least one argument for filename of input file");
    
    auto data = load_data (argv[1]);

    std::cout << "Loaded data from \"" << argv[1] << "\" of size " << data.size() << "\n";

  }
  catch (std::exception& err) { 
    // if any exceptions were thrown, we can handle them here:
    std::cerr << "ERROR: " << err.what() << " - aborting\n";
    return 1;
  }
 
  return 0;
}
```

> [!NOTE]
> It is not immediately obvious why we would catch exceptions of type `std::exception`, when the `load_data()` function would throw a `std::runtime_error`. The reason this works is that `std::runtime_error` is *derived* from the more generic `std::exception` *class*, and is therefore itself a type of `std::exception` (we will learn more about this (much) later when we cover *inheritance*). For now, it is sufficient to understand that `std::runtime_error` is a sub-type of `std::exception`, and will therefore *match* the corresponding `catch` block.

There a few other things to note:
- we are catching the exception *by reference* (note the ampersand `&` in the `catch` line). We could catch the exception by value, but since the exception contains a potentially lengthy error message, it is simply more efficient to catch it by reference, avoiding a needless copy.
- In our example, we are printing out the error message provided by the exception, which is available via the `.what()` method.

<br>

> ▶️ Modify your `main()` function as shown above. Compile it and test it by providing an non-existent file, or no arguments. Does this work as you had expected? 

<br>


However, different parts of our code may throw different types of exceptions, and we may want to handle these differently. For example, our check for whether the correct number of arguments have been provided could throw a `std::out_of_range` exception instead (which makes sense given the nature of the error):
```cpp
int main(int argc, char* argv[])
{
  try { 
    // we keep the code we want to run within the try{} block:

    if (argc < 2)
      throw std::out_of_range ("expected at least one argument for filename of input file");
    
    auto data = load_data (argv[1]);

    std::cout << "Loaded data from \"" << argv[1] << "\" of size " << data.size() << "\n";

  }
  catch (std::out_of_range& err) {
    // not enough arguments provided: print out command usage instead:
    std::cerr << "Invalid number of arguments. Command usage:\n\n    " << argv[0] << " input_file\n\n";
    return 1;
  }
  catch (std::exception& err) { 
    // if any exceptions were thrown, we can handle them here:
    std::cerr << "ERROR: " << err.what() << " - aborting\n";
    return 1;
  }
 
  return 0;
}
```
In this case, we can add an additional `catch` block to handle this type of exception specifically (in this case we simply provide a quick error report and provide a brief command usage summary). 

> [!NOTE]
> Because `std::out_of_range` is itself a sub-type of `std::exception`, we need to place its `catch` block *before* the one for the more generic `std::exception`, since the first matching `catch` block will be used (a decent compiler will warn you about this).

<br>

> ▶️ Modify your `main()` function as shown above. Compile it and test it by providing an non-existent file, or no arguments. Does this work as you had expected? 

<br>


However, some of the exceptions that could potentially be thrown may not even be sub-types of `std::exception` (we mentioned earlier that we can throw any variable of any type!). When we call a function, it is not always obvious what exception that function may throw: it could call other functions, which themselves call other functions, etc, any of which could throw an exception of any type. To handle this eventuality, it is a good idea to also include a catch-all handler at the end:
```cpp
int main(int argc, char* argv[])
{
  try { 
    // we keep the code we want to run within the try{} block:

    if (argc < 2)
      throw std::out_of_range ("expected at least one argument for filename of input file");
    
    auto data = load_data (argv[1]);

    std::cout << "Loaded data from \"" << argv[1] << "\" of size " << data.size() << "\n";

  }
  catch (std::out_of_range& err) {
    // not enough arguments provided: print out command usage instead:
    std::cerr << "Invalid number of arguments. Command usage:\n\n    " << argv[0] << " input_file\n\n";
    return 1;
  }
  catch (std::exception& err) { 
    // if any exceptions were thrown, we can handle them here:
    std::cerr << "ERROR: " << err.what() << " - aborting\n";
    return 1;
  }
  catch (...) { // <- the catch-all handler
    std::cerr << "ERROR: exception of unknown type was thrown - aborting\n";
    return 1;
  }
 
  return 0;
}
```

## What is the correct action to take when an exception is caught?

What do you put in a `catch` block? This depends on what the error is, and whether there is anything that *can* be done. If the error is a failure to interpret some user input, it may be appropriate to report this to the user and ask them to try again. Often however, there isn't much that the program can do to recover: in this case, the best course of action is to provide the most informative  error message possible so the user can understand what the problem is, and terminate the program cleanly.


## A note about unhandled exceptions

What happens if we `throw` an exception in one of our functions *outside* of a `try`/`catch` block? Or if the exception we threw doesn't match any of our `catch` blocks?

In this case, the current function is stopped at this point, and control returns to the calling function. Importantly, all the local variables in our current function will be properly *destroyed* (we will cover exactly what this means later on).

At this point, if the parent function catches the exception, it will handle it there. This is what happens in our example: an exception thrown when opening the data file within the `load_data()` function is not caught within that function, but it is handled within `main`().

But if the parent function *doesn't* catch the expection, control returns to *its* parent function, and so on. This process is called [*stack unwinding*](https://www.geeksforgeeks.org/stack-unwinding-in-c/): we are going back down the [call stack]((2A)-Functions.md#the-call-stack), and popping the last function off the call stack until we come across a matching `catch` block.

If the exception reaches our `main()` function and still isn't handled there, the *default handler* will be invoked, as we saw earlier. This typically terminates the program and prints out the message contained in the exception (assuming it was a sub-type of `std::exception`). 

# Summary

- We can interact with files using C++ input & output *file streams*
- We can treat a string as a stream using *string streams*
- We can query the command-line arguments using the `argc` & `argv` arguments provided to `main()`.
- We can handle errors more gracefully and less intrusively using C++ exceptions.

