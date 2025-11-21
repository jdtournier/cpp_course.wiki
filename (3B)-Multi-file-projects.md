We've barely started with C++, and already our projects are getting quite large. For example, here is the code to load [our multi-row patient data file]((3A)-Working-with-files,-command-line-arguments,-and-error-handling#reading-data-line-by-line) and compute the mean for each patient, with a bit more error checking where relevant:
```cpp
#include <iostream>
#include <fstream>
#include <sstream>
#include <string>
#include <vector>
#include <stdexcept>

std::vector<std::vector<float>> load_patient_data (const std::string& filename)
{
  std::ifstream infile (filename);
  if (!infile)
    throw std::runtime_error ("failed to open file \"" + filename + "\" for reading");

  int n = 0;
  std::string line;
  std::vector<std::vector<float>> data;
  while (std::getline (infile, line)) {
    std::istringstream line_stream (line);

    std::string patient_ID;
    line_stream >> patient_ID;

    // ignore blank lines:
    if (!line_stream)
      continue;

    std::vector<float> pat_data;
    float value;
    while (line_stream >> value)
      pat_data.push_back (value);

    if (pat_data.empty())
      throw std::runtime_error ("no data for patient \"" + patient_ID + "\"");

    data.push_back (pat_data);
  }

  if (data.empty())
    throw std::runtime_error ("file \"" + filename + "\" contains no usable data");

  return data;
}


float compute_mean (const std::vector<float>& data)
{
  float sum = 0.0;
  for (const auto& value : data)
    sum += value;
  return sum / data.size();
}


int main (int argc, char* argv[])
{
  try {
    // main processing block:

   if (argc < 2)
      throw std::out_of_range ("expected at least one argument for filename of input file");

    auto data = load_patient_data (argv[1]);

    for (const auto& pat : data)
      std::cout << compute_mean (pat)<< "\n";

    // end of main processing block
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

This is a very small project, and yet our `cpp` file is already over 80 lines of code. For any reasonably project, this will grow and eventually become difficult to manage.

In practice, C++ projects are spread over many files, which has distinct advantages:
- it helps to keep our **code logically organised**
- it keeps **each individual file small enough to manage**
- it allows for **incremental and/or parallel compilation**
- it allows for **code re-use**

Of these, the last two points are probably the most important!


# Splitting a project over multiple files

In C & C++, we can use the `#include` directive to import another file into our
current code. Files designed to be `#include`d in this way are called *header files*. They typically have the `.h` extension (though `.hpp` is also commonly used).


We have already imported such header files in our project:
- `<iostream>`
- `<fstream>`
- `<string>`
- `<vector>`
- ...

These are *system header files*, which provided as part of the standard C++ library. These C++ standard system headers do not have the `.h` extension. System headers should be `#include`d within *angled brackets*, e.g.: 
  ```cpp
  #include <iostream>
  ```

We can write our own header files, and request they be included in some other file in the same way. To illustrate how this works, let's apply it to the code above:
- We start by creating a new *header file* called `load_data.h`, which will contain the *declaration* of our `load_data()` function. 
- We will then create a corresponding `load_data.cpp` file, which will contain the matching *definition* for our `load_data()` function.
- Finally, we can `#include` our header in our main `compute_mean.cpp` file, but this time using *inverted commas*, and with the `.h` extension.
- At this point, we can remove the definition of that function from the main `compute_mean.cpp` file, since we are now including it instead. 

Once this is all done, this is what the code should look like. We will have 3 files, with the following contents:




## The header file (`load_data.h`)

This is what the code should look like for our header file:

**`load_data.h`**:
```cpp
#pragma once

#include <string>
#include <vector>

std::vector<std::vector<float>> load_patient_data (const std::string& filename);
```
Let's go through the important points to note here:

### `#pragma once`

The `#pragma once` preprocessor directive ensures that our header file will only be included once. This is to avoid *double inclusion* problems due to the inclusion of multiple header files, each of which may also include other header files that it needs. If one of our header files includes another header file that our main program has already included, we could end up including the same header file twice. This is a problem, since the `#include` directive really is as simple as it sounds: it will blindly insert the contents of the matching file at this point, without checking whether that file may already have been included! 

The modern way to avoid this issue is to add the `#pragma once` directive at the start of every header file. Note that this is not actually part of the C++ standard, but it is universally supported by all major compilers and widely considered standard practice.

> [!NOTE]
> The standard way of dealing with the multiple header inclusion problem is via [*header guards*](https://www.geeksforgeeks.org/header-guard-in-c/):
> ```cpp
> #ifndef __my_header_h__
> #define __my_header_h__
>
> // header contents
>
> #endif
> ```
> We will not be using header guards on this course, but you will most likely encounter this form in other projects.
>
> The `#pragma once` directive is preferred since header guards require the use of three other preprocessor directives, and are more error prone. For example, there is no guarantee that the *preprocessor macro* we used (`__my_header_h__`) is not already in use in some other part of the code.

### The `#include` lines

Our header file should `#include` any headers required to make sense of the code *in our header file*. Here, we need to make sure the compiler knows about `std::string` and `std::vector`, since both are used in the function declaration. The corresponding system headers both need to be included, otherwise the compiler will complain about `std::vector` & `std::string` not being defined. 

While it is not an error to include header files that we do not need, it is considered bad practice and will slow down the compilation process. You should always try to keep the list of headers down to only those that are going to be used in that file.

### The function declaration(s)

Next, we list our function *declaration* (or *declarations*: we will typically have more than one function per header file!). Note that we do not include the full *definition* (function body) here, that will go in the matching `cpp` file.

This means any file that includes our header file will have knowledge of how to use our function. But since they will not be including the matching `cpp` file, they will not have access to the actual implementation for that function. It will be compiled separately, and provided to the program at a later stage. 

## The `cpp` file (`load_data.cpp`)

This is what the code should look like for the `cpp` file to match our header file:

**`load_data.cpp`**:
```cpp
#include <fstream>
#include <sstream>
#include <string>
#include <vector>
#include <stdexcept>

#include "load_data.h"

std::vector<std::vector<float>> load_patient_data (const std::string& filename)
{
  std::ifstream infile (filename);
  if (!infile)
    throw std::runtime_error ("failed to open file \"" + filename + "\" for reading");

  int n = 0;
  std::string line;
  std::vector<std::vector<float>> data;
  while (std::getline (infile, line)) {
    std::istringstream line_stream (line);

    std::string patient_ID;
    line_stream >> patient_ID;

    // ignore blank lines:
    if (!line_stream)
      continue;

    std::vector<float> pat_data;
    float value;
    while (line_stream >> value)
      pat_data.push_back (value);

    if (pat_data.empty())
      throw std::runtime_error ("no data for patient \"" + patient_ID + "\"");

    data.push_back (pat_data);
  }

  if (data.empty())
    throw std::runtime_error ("file \"" + filename + "\" contains no usable data");

  return data;
}
```

In this case, we do not need to include the `#pragma once` directive. This is because `cpp` files should not to be included in other files, and so there is no risk of double inclusion. 


### The `#include` lines

As was the case for our header file, we also need to include any system headers our code requires. Compared to what we needed to include for our header file, in this case we *also* need to use file streams, string streams and exceptions within the function, so we also need to include the corresponding headers (`<fstream>`, `<sstream>`, and `<stdexcept>`). 

We should then `#include` the matching header for our code file (`load_data.h` in our case). At this point, we may also need to include other *local* header files from our project if the code in our `cpp` file requires functionality declared in those header files. 

### The function definition(s)

We can then insert the full *definition* for our functions. The definitions need to match the declarations in the header file *exactly*, otherwise the compiler may throw an error, or assume you are defining
a different function altogether (which can lead to other seemingly unrelated errors and a fair bit of confusion).

## The main project file (`compute_mean.cpp`)

Finally, this is what the code should look like for our main `compute_mean.cpp` file:

**`compute_mean.cpp`**:
```cpp
#include <iostream>
#include <stdexcept>

#include "load_data.h"

float compute_mean (const std::vector<float>& data)
{
  float sum = 0.0;
  for (const auto& value : data)
    sum += value;
  return sum / data.size();
}


int main (int argc, char* argv[])
{
  try {
    // main processing block:

   if (argc < 2)
      throw std::out_of_range ("expected at least one argument for filename of input file");

    auto data = load_patient_data (argv[1]);

    for (const auto& pat : data)
      std::cout << compute_mean (pat)<< "\n";

    // end of main processing block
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

We can replace all the function definitions we had previously with a single `#include` statement!

> [!IMPORTANT]
> Make sure to always use angled brackets (`<>`) for system headers, and inverted commas (`""`) for your own project headers ([as recommended here](https://gcc.gnu.org/onlinedocs/cpp/Include-Syntax.html), for example)


However, we now have multiple files: how do we compile this project?

One simple option is to compile everything in one go:
```
$ g++ compute_mean.cpp load_data.cpp -o compute_mean
```

<br>

> ▶️ Set up the project as described above, compile it, and test it. 
> 
> To do this, start by creating a new folder to contain our project. Now that our project is starting to span multiple files, it is important to keep all the relevant files together into a well-defined structure. 
>
> Then create the 3 files required, named as above, and copy the relevant contents into them. 
>
> Finally, compile the project using the command shown above.

<br>

However, while this approach works, it negates the benefits of incremental or parallel builds: we still have to recompile everything even if we have only made a small change in one file. In practice, build times for large projects can run into several minutes or even hours when compiling everything from scratch! Thankfully, there are smarter ways to deal with this.


# Building a multi-file project

In practice, the typical process to build a multi-file project is the following:

- We *compile* each `cpp` file independently, and store the output into an intermediate file format called an *object file*. These files contain the functions and symbols defined in our `cpp` file, translated into machine (binary) code. 

- We *link* the resulting object files together to generate the final *executable*. This process involves tracking all the references to the different functions used, making sure their implementations can all be found among the various objects and libraries, and producing the final executable. 

> [!Note]
> During the *link* stage, we may also link our code with external (static or dynamic) libraries (we will not cover this in great detail, interested readers can [read up on this online](https://www.geeksforgeeks.org/static-and-dynamic-linking-in-operating-systems/))

The following diagram illustrates the process of compiling and linking for our project:

![the compile and link process](assets/compile_link.png)


Why bother when this could all be done with one command? The advantage of building our project this way is that each compile task can be done independently in parallel: this allows for *much* faster builds for large projects. 

Moreover, each of these tasks only needs to be performed if there has been a change in its inputs. For example, if we edit `load_data.cpp`, we do not need to re-compile `compute_mean.cpp`: one does not include the other. This allows for *incremental builds*: the only files we need re-generate are those whose inputs habe been modified. This can save huge amounts of time when working on large projects, as it greatly cuts down the time between making an edit to the code and being able to test it.


## Commands to compile & link

To compile each `ccp` file into an *object* file, we can use a modified version of the command we've been using to build so far:
```sh
$ g++ -c compute_mean.cpp -o compute_mean.o
$ g++ -c load_data.cpp -o load_data.o
```
Note the `-c` option: it instructs `g++` to *compile* only &ndash; otherwise it would both compile *and* link. Note that the output files (as specified with the `-o` option) from these commands are now *object files*, with the `.o` extension.


To link the object files together into the final executable, we can use another modified version of our command:
```sh
$ g++ load_data.o compute_mean.o -o compute_mean
```
This instructs `g++` to take all the input `.o` files and produce the output (`-o`) file `compute_mean`. 

<br>

▶️ Use the commands above to compile and link your project manually. 

<br>


<br>

> ▶️ Our code currently also contains a function `compute_mean()`, which we have left in the main `compute_mean.cpp` file. As our code grows, we will probably find that we have many such functions (maybe to compute the standard deviation, or the median, etc). It would be a good idea to group these functions into their own header file & matching `cpp` file to allow them to be re-used in other parts of the project. 
>
> Split off the `compute_mean()` function into another header file called `stats.h`, with a matching `stats.cpp` file, as shown above. Then compile each `cpp` file separately and link the resulting objects together to produce your final executable. Run it and verify it works as expected.
> 
> *[🔍 check your answer](_Solutions-3B#split-function-into-separate-files)*

<br>


## When do we need to recompile?

When we make changes to a file, it is not necessarily trivial to determine
which `.cpp` files need to be recompiled

- If we edit `fragments.h`, we will need to recompile both `fragments.cpp` and `shotgun.cpp`

- If we edit `fragments.cpp`, we only need to recompile `fragments.cpp`
  - `shotgun.cpp` does not include any part of `fragments.cpp`
  - similarly for `shotgun.cpp`

The situation becomes much more complex for large projects
- a header file can `#include` other header files, which themselves can `#include` other header files, etc.

To manage this web of dependencies, we use *C++ build systems* &ndash; of which there are many...
- well-known build systems include `GNU make`, `cmake`, `qmake`, `ninja`, `meson`, `scons`, ...
- these can be very complex to understand and manage well
- some of these tools handle different aspects as well as building
  - external dependencies, different operating systems, testing, packaging, ...

## How do C++ build systems work?

A comprehensive overview of C++ build systems is beyond the scope of this course

At their most basic, build systems work by:
- knowing which *targets* depends on which inputs, e.g.:
  - `shotgun.o` depends on `shotgun.cpp` & `fragments.h`
  - `shotgun` depends on `shotgun.o` & `fragments.o`
- knowing which command to use to regenerate each *target* when necessary
  - this could be an explicit command for each target, or a more generic *rule*
    for each type of target
- establishing whether any of the dependencies have been modified more recently than
  the *target*
  - this is typically done via *timestamps*: the time of last modification
- if the *target* is older than any of its dependencies (or doesn't exist yet), then
  it need to be regenerated

This needs to be done *recursively*:
- all dependencies of a target must themselves be up to date before working out
  if the target needs to be regenerated
  - e.g. both `shotgun.o` and `fragments.o` must be up to date
    before deciding whether we need to relink them
- this can become quite messy in large projects...


## What C++ build system is used in this course?

To keep things as simple as possible on this course, we will use a simple script of our own design (the [simple_build](https://github.com/jdtournier/simple_build) project)

On the environment we have set up for you, this script has already been made available as the command `build`

This script is capable of handling small projects, and does not require any
setting up or editing
- simply change directory (using `cd`) to your project folder, and run `build`


The project must however follow some simple rules:
- `cpp` files have the extension `.cpp`
- system headers are *all* `#include`d within angled brackets (`<>`)
- project headers are *all* `#include`d within inverted commas (`""`)
- any `cpp` file that contains a `main()` function will produce a matching
  executable of the same name (minus the `.cpp` extension)
- any `cpp` file that needs to be compiled and linked into other executables
  needs to have a matching header of the same name, and this header needs to be
  `#include`d in at least one other `cpp` file 


## Building our project using `build`

Make sure your code has been split up as shown in this session

The listing should show (at least) these files:
```
$ ls
fragments.cpp    fragments.h    shotgun.cpp
```


When ready, run the `build` command:
```
$ build
g++ -Wall -O2 -DNDEBUG -std=c++20 -I. -c shotgun.cpp -o shotgun.o
g++ -Wall -O2 -DNDEBUG -std=c++20 -I. -c fragments.cpp -o fragments.o
g++ shotgun.o fragments.o -o shotgun
```

You'll note there are more options in these commands than we've used so far
- you don't need to know about them &ndash; but if interested, feel free to look
  them up online!


Try running `build` again
- the script should work out that everything is already up to date, and do nothing

Try modifying one of the project files, then run `build` again
- the script should only perform the minimum actions required to bring the project up to date

Have a look at the contents of the project folder after a successful `build` run:
```
$ ls
build_log.txt  fragments.cpp  fragments.h  fragments.o  shotgun  shotgun.cpp  shotgun.o
```

Use the `build clean` command to clear out all the temporary outputs:
```
$ build clean
removed 'shotgun'
removed 'shotgun.o'
removed 'fragments.o'
```


Try adding a mistake in one of the file, and running `build` again:
```
$ build
g++ -Wall -O2 -DNDEBUG -std=c++20 -I. -c shotgun.cpp -o shotgun.o
shotgun.cpp: In function ‘int main(int, char**)’:
shotgun.cpp:9:3: error: ‘wrong’ was not declared in this scope
    9 |   wrong;
      |   ^~~~~
```

These errors will also be recorded in the `build_log.txt` file for you to
refer to later if necessary
- You can view the contents using:
  - `cat build_log.txt` (straight dump of file contents to terminal)
  - `less build_log.txt` (interactive viewer if the output is too long)


Try using the `build` command's `-verbose` option to see the rationale behind the script's actions:
```
$ build -verbose
# target executables detected: shotgun
# shotgun.o depends on shotgun.cpp fragments.h
# - shotgun.o is older than dependency shotgun.cpp - needs update
g++ -Wall -O2 -DNDEBUG -std=c++20 -I. -c shotgun.cpp -o shotgun.o
# fragments.o depends on fragments.cpp fragments.h
# - fragments.o is already up to date
# shotgun depends on shotgun.o fragments.o
# - shotgun is older than dependency shotgun.o - needs update
g++ shotgun.o fragments.o -o shotgun
```

You can view the help page for the script
[online](https://github.com/jdtournier/simple_build), or using the special `help`
argument:
```
$ build help
```

> [!IMPORTANT] 
> If you find anything isn't working as it should, please get in touch with [J-Donald Tournier](mailto:jacques-donald.tournier@kcl.ac.uk)!


# Inline functions & variables


# Debugging functions

```cpp
#define VAR(x) std::cerr << __FILE__ << ", in " << __func__ << "(), line " << __LINE__  << ": " << #x << " = " << x << "\n"
```





# C++ namespaces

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





