# File Input/Output (I/O)

An essential aspect of any program is the ability to handle *data*, and data
are typically stored in *files*. For our programs to become genuinely useful,
we need to be able to load data from file and write data back to file. In C++,
file input and output is done through [C++
streams](https://www.geeksforgeeks.org/cpp/file-handling-c-classes/).

C++ provides several such streams, which all share many aspects of their
interface. We have already been using two such streams extensively: `std::cout`
and `std::cin`. To interact with files, we can use:
- `std::ifstream`: an object representing an *input file* stream.
- `std::ofstream`: an object representing an *output file* stream.
- `std::fstream`: an object representing a more general *file* stream (rarely
  used in practice).

To illustrate the use of C++ streams, we are going to write a small program to
load a vector of values from a file with the following content:
```
87 79 83 103 72 109 102 106 96 83 109 102 105 95 94 85 77 89 86 95 90 109 80 95 77 74 105
```

> ▶️ Create an empty file, and copy the sequence of numbers above into it. Save
> it under a suitable name, such as `data.txt`. 
>
> Verify that you have created the file successfully using the `cat` command in
> the terminal. For example, if your file was called `data.txt`, type:
> ```sh
> cat data.txt
> ```

To make use of C++ *file* streams, we need to `#include` the `<fstream>` header
file:
```cpp
#include <fstream>
```

## Loading data from file

### Opening a file for reading

The first step when interacting with files is *open* the file. This
essentially asks the operating system to locate the file based on the filename
provided, and assuming the file exists and we have permissions to access it,
set things up for us to start reading the data in the file, starting from the
beginning of the file.

The code below illustrates how to do this:
```cpp
std::ifstream infile;
infile.open ("data.txt");
```
In the above, the first line creates an *instance* of an input file stream.
The second line asks the stream to open the file "data.txt". 

> [!TIP]
> This can be done in a single statement, using the [`std::ifstream` class
> constructor]() (we will see more about class constructors in later sessions):
> ```cpp
> std::ifstream infile ("data.txt");
> ```
> This form is very widely used in practice.

However, whenever we interact with files, there is always scope for [runtime
errors](https://www.geeksforgeeks.org/dsa/runtime-errors/) to occur: the file
may not exist, or maybe we mistyped the name. Maybe we don't have the right
permissions to open it. Or maybe it's in a different folder from our current
working directory. However we look at it, it's always a good idea to check
whether the file was successfully opened before trying to do anything further!

#### Checking for errors

C++ streams provide a lot of functionality to check for errors. However, in
practice it is generally sufficient to use the stream as a *condition* in an
`if` statement, like so:
```cpp
if (!infile) {
  // an error occurred!
}

if (infile) {
  // everything is OK, we can proceed
}
```

> [!TIP]
> For the *very* motivated reader: this is achieved through overloading the
> [NOT `!` logical
> operator](https://www.geeksforgeeks.org/cpp/cpp-logical-operator-overloading/)
> and the [`bool` conversion
> operator](https://www.learncpp.com/cpp-tutorial/overloading-typecasts/)
> &ndash; both of which are beyond the scope of this course!

If an error did occur, there is no point in proceeding with the subsequent
steps! The error needs to be handled gracefully. At the very least, the program
needs to report the failure to the user, providing as much information as is
reasonable to allow the user to understand the mistake and rectify it. After
that, in most cases, the only sensible course of action is to abort the
program, and let the user try again with (for example) a different filename.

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
> Compile your program, and verify that you are able to load the file. Note
> that you may need to amend the filename to match the one you used for your
> data. 
>
> Try changing the name of the file, and running the program again: does
> your program correctly identify the error? What if you move the file to a
> different folder?

#### A note about the exit code

In the above example, you will have noticed that when an error occurred, we
halt the execution of the program by returning a non-zero value. There are two
things to point out here:
- Returning from the `main()` function is how our program finishes its
  execution normally (i.e. without crashing or some other uncontrolled exit).
  This only applies to `main()`: returning from any other function will
  obviously not have the same effect (it simply returns control to the caller of
  our function).
- The value that we return (an `int`) is used to signal success or failure to
  the operating system. By convention, a status of zero indicates successful
  completion. Any other value indicates failure of some nature. There are no
  fixed conventions regarding the *meaning* of non-zero exit codes, though some
  programs do use different exit codes to signal different types of failures.
  In general, it is sufficient to return with an exit code of one to indicate
  failure (you are welcome to use other exit codes if you find you have a need
  for them!). 

> [!TIP]
> We can [query the exit code of the last
> command](https://www.geeksforgeeks.org/linux-unix/how-to-use-exit-code-to-read-from-terminal-from-script-and-with-logical-operators/)
> that we ran on the terminal by requesting the value of the special shell
> variable `$?` using the [echo
> command](https://www.geeksforgeeks.org/linux-unix/bash-scripting-bash-echo-command/).
> For example:
> ```sh
> @user ➜ /workspaces/oop_codespace (codespace) $ ./main
> ERROR: failed to open file "wrong_file.txt" for reading - aborting
> @user ➜ /workspaces/oop_codespace (codespace) $ echo $?
> 1
> ```

> [!TIP]
> For readers interested in becoming command-line power users: the shell
> provides constructs that allow us to execute one command based on whether
> the previous command completed successfully. This can be used to compile and
> run our code *if it compiled successfully* all on a single line, for example:
> ```sh
> @user ➜ /workspaces/oop_codespace (codespace) $ g++ main.cpp -o main && ./main
> ```
> You are encouraged to get familiar with and make use of this construct in
> this course, as it mean you can recompile and run your code after making some
> modifications to it simply by pressing the up ⬆ arrow in the terminal (to
> recall the previous command) and pressing return ↵. 
>
> The use of the `&&` [chaining
> operator](https://www.geeksforgeeks.org/linux-unix/chaining-commands-in-linux/)
> means that the first command (before the `&&` operator) is run, and *if its
> exit code is zero*, the second command (after the `&&` operator) is invoked.
> There are other operators available, which you can look up online if
> interested.


#### A note about standard output and standard error

In the above example, you may also have noticed that rather than printing out
to terminal using the `std::cout` standard output stream, we have instead used
the `std::cerr` *standard error* stream. To understand this, we need to
explain a bit more about the [standard
streams](https://en.wikipedia.org/wiki/Standard_streams).

On Unix-like systems, all programs start with three standard streams: standard
input, standard output and standard error. In C++, these are made available for
use within our program via the `std::cin`, `std::cout` and `std::cerr` C++
stream objects. Note however that *any* program will have these standard
streams, regardless of which programming language is used: this applies equally
to programs written in C, Java, Fortran, Python, or BASH scripts!

By default:
- Standard input is connected to the terminal, and allows programs to
read input typed in by the user, as we have seen in earlier examples. 
- Standard output is also connected to the terminal, but in the other
  direction, and allows programs to display their output in text form. Again,
  we have seen plenty of examples of this already.
- Standard error is *also* connected to the terminal, similarly to standard
  output. Consequently, anything we print on the standard error stream will (by
  default) also appear on the terminal. 

There are subtle differences in the way that the standard output and standard
error streams work, but the main difference lies in their *intended purpose*:
standard output is intended to be used for the *expected output* of the program (e.g. the result of some computation), while standard error is intended to be used for error and progress reporting. 

It may seem odd to separate these into two distinct streams when both end up being printed on the terminal. The rationale behind that choice is that any of the standard streams can be *redirected* to or from a file, or to or from some other program, etc. (you can read about it online if you're *really* interested, e.g. [on this page](https://www.digitalocean.com/community/tutorials/an-introduction-to-linux-i-o-redirection)). While this is beyond the scope of this course, **it is nonetheless good practice to use `std::cerr` to report errors, and `std::cout` to print out the expected output**.

### Reading the data

Once the file stream is open, we can use it in much the same way we have been
using `std::cin` so far: with the stream extraction operator (`>>`):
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

> ▶️ Modify your C++ program to read the first three values, and print them out
> to the terminal to verify.

<br>

After every operation, we can check for errors in the same way as before.
Genuine errors are rare in this context, but one very common reason for the
stream to report a `false` status here is that we have reached the end of the file:
there is no data left to read from the file. We can use this to keep reading all
the values one after the other until the end of file. The code snippet below
reads each value from the file and prints it out on the terminal, one at a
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
> For the interested reader: as we'll see in later sessions when we cover [operator
> overloading](5A-operator-overloading), this works because `infile >> n`
> returns (a reference to) the `infile` stream, so that it can be used again
> for the next operation. This allows us to test whether the stream is still
> error-free immediately *after* the attempt to read the next value, which is
> exactly what we need for this to work!


### Closing the stream

Once we are done reading from the file, we can use the stream object's `close()` method to explicitly close the file:
```cpp
infile.close();
```
It is good practice to close any open files as soon as we are done reading from them, since our program can only hold a limited number of files open at the same time. Holding too many files open means we may encounter an error such as "Too many open files".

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

  infile.close(); // <- unnecessary: infile is about to be destroyed when main returns

  return 0;
}
```
In the code above, we invoked the `close()` method explicitly, but there is no need to do this since we are about to return, implying that the `infile` variable is about to be destroyed anyway, which we know will close the file (if it was left open). There are cases where you may wish to explicitly close and re-open the file (or some other file) at a later point, but in most cases, it is sufficient to rely on this behaviour.

<br>

> ▶️ Modify the code above to compute and display the mean value of the data in the file.
> 
> *[🔍 check your answer](_Solutions-3A#compute-mean-of-data-in-file)*

<br>


### Loading data into a vector

So far, we have seen how to read the data one (or a few) variable(s) at a time, and in some cases this may be sufficient (as shown in the previous example). However, typically we will want to load the data into a suitable data structure for further processing. The data file we have been looking at is very simple, and in this case we can load all the values into a `std::vector`. 

<br>

> ▶️ Modify the code above to load the data into a vector, and report the size of the vector on the terminal.
> 
> *[🔍 check your answer](_Solutions-3A#load-data-from-file)*

<br>

Since loading data of this nature is something we are likely to use repeatedly, it's a good idea to write a function for it. This allows us to use that function at other points in the code (maximising code re-use) and ensure that if there is a bug in our code, we only need to fix it in one place (maximising code maintainability). It also allows the code calling our function to state its intent more clearly (maximising code readability).

<br>

> ▶️ Write a C++ function to load the data from the file, whose filename will be provided as an argument, and return the loaded data as a suitable data structure.
>
> Modify your `main()` to make use of this function, and test it by loading a data file and reporting the size of the data on the terminal.
> 
> *[🔍 check your answer](_Solutions-3A#load-data-from-file-using-a-function)*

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

> ▶️ Modify your code by adding in the data loading function you wrote in the exercise before the last one. Use it to load the data from the `data.txt` file, and then write back to the output file the pair-wise difference between the values in the input file.
>
> *[🔍 check your answer](_Solutions-3A#write-modified-data-to-file)*
 
<br>

As before, this kind of operation is likely one that we will perform many times: it makes sense to write a function for it, for the same reasons. 

<br>

> ▶️ Write a C++ function to write a vector of data to file, whose filename will be provided as an argument.
>
> Modify your `main()` to make use of this function, and test it by loading a data file (using your data loading function), computing the pairwise difference between the input values, then writing these values to file using your data writing function. 
> 
> *[🔍 check your answer](_Solutions-3A#write-data-to-file-using-a-function)*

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

> ▶️ Modify your code using the code snippet above, and extent it to count the number of measurements for each patient (the number of integers on the same line *after* the patient ID). Compile it and verify that it works as expected.
>
> *[🔍 check your answer](_Solutions-3A#read-data-line-by-line)*

<br>

> ▶️ Modify your code by moving all the code to read from the file into a dedicated function, which takes the name of the file to load as an argument, and returns the data in a suitable data structure. Your code can discard the patient IDs (we will see how to handle them in later sessions).
> 
> Now modify your `main()` function to make use of this function to compute and display the mean value of the measurements for each patient.
>
> *[🔍 check your answer](_Solutions-3A#read-data-line-by-line-using-a-function)*

<br>

Hopefully, by now you can see how we can use the combination of `std::getline()` and C++ string streams to handle data stored in different ways. 


# Command-Line Arguments

So far, our programs have assumed that the name of the file to be processed is known: we have *hard-coded* the filename into our program. This is obviously not realistic: our program will hopefully be used to process lots of files provided in this format! We cannot ask the users of our program to change the name of the file to be processed within the program's source code and recompile it every time they process a file with a different name. We need to allow the user to provide the filename to our program *at runtime*. 

There are several ways to do this: we could for example *prompt* the user to enter the filename and read it from `std::cin`. However, there is a better way: via *command-line arguments*.

You should already know about [command-line arguments from the first session]((1A)-Getting-started-with-programming-with-C++#more-about-commands): you have already been using them routinely to [compile your code]((1A)-Getting-started-with-programming-with-C++#compiling-the-code)! This time, we are going to learn how to pass command-line arguments to your program. 

## The `main()` declaration

To have access to the command-line arguments, we need to modify the arguments of our `main()` function as follows:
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
> What happens if you run your program *without* an argument? For your program to be *robust*, it should be able to gracefully handle this case, which means it needs to check that it has at least the number of arguments required (you may also wish to ensure it has *exactly* the number of arguments expected, this depends on exactly what the program is intended to do). Modify your code to check this before trying to open the file. 
> 
> *[🔍 check your answer](_Solutions-3A#using-command-line-arguments-to-read-file)*
 
<br>


> [!TIP]
> When the wrong number of arguments are provided to the command, it's always helpful to also display not just an error message, but also a brief summary of how your command expects to be invoked: this message is often referred to as the [command usage](https://en.wikipedia.org/wiki/Usage_message). This might look like this:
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


---

# TO BE REPLACED:

---




# Command-Line Arguments

This topic teaches students how to make their C++ programs interact with the
execution environment by processing arguments passed on the command line.

- The `main()` function Signature:
  - Understanding the standard C++ `main()` function signature with arguments:
    `int main(int argc, char* argv[])`.
- Argument Count (`argc`):
  - Learning what `argc` represents (the number of arguments).
- Argument Values (`argv`):
  - Learning what `argv` represents (an array of C-style strings, or `char*`,
    holding the arguments).
  - Accessing and interpreting the arguments, including the program name
    (`argv[0]`).
- Converting Arguments:
  - Techniques for converting argument strings (e.g., from `char*` or
    `std::string`) into numerical types (e.g., using `std::stoi`, `std::stod`,
    or `std::stringstream`).
- Basic Argument Validation:
  - Checking for the correct number of arguments.
  - Providing helpful usage messages when arguments are missing or incorrect.

# Exception Handling

This section introduces a robust way to manage runtime errors and unexpected
conditions gracefully.

- Motivation and Alternatives:
  - The problem with traditional error handling (e.g., returning magic numbers,
    setting global error codes).
  - Introduction to exceptions as a mechanism for separating error detection
    from error handling.

- The `try`, `catch`, and `throw` Keywords:
  - Defining the code block where exceptions might occur (`try`).
  - Defining the code block to handle a specific type of exception (`catch`).
  - Explicitly generating an exception (`throw`).

- The Standard Exception Hierarchy:
  - Understanding the base class `std::exception`.
  - Common standard exceptions like `std::runtime_error`, `std::out_of_range`, and `std::bad_alloc`.
  - Catching exceptions by reference (e.g., `catch (const std::exception& e)`).
  - Using the `what()` method to retrieve an error description.

- Custom Exceptions:
  - Defining simple custom exception classes that inherit from `std::exception`
    (or a derived class).

- Stack Unwinding and RAII:
  - Understanding the process of stack unwinding when an exception is thrown.
  - The importance of RAII (Resource Acquisition Is Initialization) and
    destructors for resource cleanup when exceptions occur.
  - The use of smart pointers (brief mention) in an exception-safe context.

- Catch-All Handlers:
  - Using the ellipsis (`catch (...)`) to catch any unhandled exception (with
    warnings about its general use).




## C++ namespaces

[Name collisions](https://en.wikipedia.org/wiki/Name_collision) are a general
problem in computing. Many projects will rely on functionality provided by
other projects, and even within a single project, one part of the code will
rely on functionality provided by some other part of the code. This makes it
difficult to avoid using the same names across different projects!

We can minimise the problem by avoiding global variables. But this doesn't help
with *functions*: regular functions are all declared at global scope! How do we
avoid naming collisions for large projects, especially when they rely on
functions included from other projects? This is where [C++
namespaces](https://www.geeksforgeeks.org/cpp/namespace-in-c/) can help. 

A namespace is essentially a named scope for your function and variable
declarations. We have already been using a namespace from the start: the `std`
namespace. This namespace is where all the functionality provided by the C++
standard is declared. For example, these are both declared within the `std` namespace:
- **`std::vector`:** the `vector` class (a type) declared within the `std` namespace
- **`std::cout`:** a variable (actually of type `std::ostream`) called `cout` declared within the `std` namespace

Accessing members of a namespace is done with the [*scope resolution
  operator*](https://www.geeksforgeeks.org/scope-resolution-operator-in-c/)
(`::`). This operator signifies that the element on the right-hand side is part of
the element on the left-hand side: `std::vector` can be read as "the `vector`
type within the `std` namespace.


The main purpose of C++ namespace is to avoid name collisions, but more
importantly to organise your code into logical units. For example, we may very
well want to declare a variable or function called `count` &ndash; but there is
already a [C++ STL `count()`
algorithm](https://www.geeksforgeeks.org/std-count-cpp-stl/)! Thankfully, it is
declared within the `std` namespace: we can declare our variable or function
`count` without the risk of name collisions with `std::count()`!

### Declaring namespaces

Declaring variables or functions within a namespace is simply a matter of
declaring them *within the scope of our namespace*. For example:
```cpp
namespace debug {

  bool verbose = false;

}
```

This declares a variable `verbose` to be within the `debug` namespace. This
also implicitly declares the `debug` namespace if it hadn't already been
encountered.


### Working with namespaces

Any code also declared within our `debug` namespace can already access our
`verbose` variable directly. When accessing our variable outside of the
`debug` namespace, we can refer to it using its *fully qualified name*:
```cpp
if (debug::verbose)
  ...
```
Alternatively, we can selectively bring one identifier (variable or function)
into the current scope with the `using` declaration:
```cpp
using debug::verbose;

...

if (verbose)
  ...
```

We can also bring *all* identifiers declared in a namespace into the current
scope with the `using namespace` directive: 
```cpp
using namespace debug;

...

if (verbose)
  ...
```

> [!WARNING]
> In practice, the `using namespace` directive is **strongly discouraged**: it
> bring *everything* from that namespace into the current scope, *including*
> variables or functions you might not have known about! This negates the name
> collision benefits that C++ namespaces were meant to address!
>
> It is particularly bad practice to make use of `using namespace` directives
> at *global scope* within *header files*. It is acceptable to use `using
> namespace` within your own `cpp` files, but it would still not be considered
> good practice! 
> 
> However, header files are supposed to be used by other code!  Any such global
> declaration will *pollute* the namespace of any code that `#include`s your
> header. This will affect the entire *translation unit* from the point your
> header is `#include`d, and this can lead to problems due to unexpected naming
> conflicts.


The general recommendation is therefore to avoid the `using namespace`
directive &ndash; especially at *global scope*.  It is much better to use the
fully qualified name, or if it really helps code readability, use the selective
`using` declaration for the specific identifiers you need. However, if you
really must use it, make sure to only use at *function* or *block* scope, where
it can't leak into the global scope of your program.

> [!NOTE]
> In spite of the general recommendation to avoid blanket `using namespace`
> directives, you will find that many (if not most) C++ tutorials make use of
> this directive from the very beginning, starting at 'hello world':
> ```cpp
> #include <iostream>
>
> *using namespace std;
>
> int main() {
>   cout << "Hello World!\n";
>   return 0;
> }
> ```
>
> This brings *everything* declared within the `std` namespace into the
> *global* scope. This does help to keep the code cleaner by avoiding the need
> for `std::` as a prefix for `std::cerr`, `std::vector`, `std::string`, etc.
> This makes it a bit easier when getting started with C++, but given that [its
> use is considered bad
> practice](https://www.geeksforgeeks.org/using-namespace-std-considered-bad-practice/),
> we have decided not to use it on this course to avoid picking up bad habits.



