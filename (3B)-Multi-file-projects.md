We've barely started with C++, and already our projects are getting quite large. For example, here is the code to load [our multi-row patient data file]((3A)-Working-with-files,-command-line-arguments,-and-error-handling#reading-data-line-by-line) and compute the mean for each patient, with a bit more error checking where relevant. 

<details>
<summary><b><code>compute_mean.cpp</code></b> <em>(click to expand)</em></summary>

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

</details>
<br>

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

Moreover, each of these tasks only needs to be performed if there has been a change in its inputs. For example, if we edit `load_data.cpp`, we do not need to re-compile `compute_mean.cpp`: one does not include the other. This allows for *incremental builds*: the only files we need re-generate are those whose inputs have been modified. This can save huge amounts of time when working on large projects, as it greatly cuts down the time between making an edit to the code and being able to test it.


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

> ▶️ Use the commands above to compile and link your project manually. 

<br>


<br>

> ▶️ Our code currently also contains a function `compute_mean()`, which we have left in the main `compute_mean.cpp` file. As our code grows, we will probably find that we have many such functions (maybe to compute the standard deviation, or the median, etc). It would be a good idea to group these functions into their own header file & matching `cpp` file to allow them to be re-used in other parts of the project. 
>
> Split off the `compute_mean()` function into another header file called `stats.h`, with a matching `stats.cpp` file, as shown above. Then compile each `cpp` file separately and link the resulting objects together to produce your final executable. Run it and verify it works as expected.
> 
> *[🔍 check your answer](_Solutions-3B#split-function-into-separate-files)*

<br>


## Automating the build

When we make changes to a file, it is not necessarily trivial to determine
which `.cpp` files need to be recompiled. For example:
- If we edit `load_data.h`, we will need to recompile both `load_data.cpp` and `compute_mean.cpp`: both of these include `load_data.h`, so a change in `load_data.h` could have an impact on the code they produce.
- If we edit `load_data.cpp`, we only need to recompile `load_data.cpp`: `compute_mean.cpp` does not include any part of `load_data.cpp`.
- Likewise, if we edit `compute_mean.cpp`, we only need to recompile `compute_mean.cpp`.

The situation becomes much more complex for large projects: a header file can `#include` other header files, which themselves can `#include` other header files, etc. This can create a complex web of *dependencies*, which quickly becomes impossible to manage manually. Instead, we rely on *C++ build systems* to manage this.

There are *many* C++ build systems in current use, and very few that can be considered 'standard'. Different projects decide to use different build systems, on the basis of reputation, perceived ease of use, the level of support, previous experience, etc. There are however a few well-known build systems: `GNU make`, `cmake`, `qmake`, `ninja`, `meson`, `scons`, ...

C++ build systems can themselves be very complex, difficult to understand and hard to manage well. Some of these tools handle many other tasks that are relevant in software engineering, such managing external dependencies, handling different operating systems, testing, packaging, deployment, etc. The complexity and lack of standardisation around C++ build systems is probably the single biggest problem for beginners!


## How do C++ build systems work?

A comprehensive overview of C++ build systems is beyond the scope of this course, but it helps to have at least an understanding of what is involved. 

At their most basic, build systems work by:
- Working out which *target files* depends on which inputs: for any given *target* file that the build system needs to regenerate (whether by compiling or linking), which *input* files are involved in the process? Modifications to any of these input files should therefore trigger the regeneration of that target file. For example:
  - `load_data.o` depends on `load_data.cpp` & `load_data.h`
  - `compute_mean` depends on `compute_mean.o`, `load_data.o`, and `stats.o`
- Working out the exact command needed to regenerate any given *target* when it needs to be regenerated. This could be an explicit command for each target, or a more generic *rule* for each *type* of target file.
- For every *target* in the project, establishing whether any of the inputs it depends on have been modified since the target file was last generated. This is most commonly done via *timestamps*: the time of last modification of each file. If the *target* file is older than any of its input files (or doesn't exist yet), then it need to be regenerated to bring it up to date.

This process needs to be done *recursively*: all dependencies of a target must themselves be up to date before we can work out whether the *target* file needs to be regenerated. 
  - for example, `compute_mean.o`, `load_data.o` and `stats.o` must all be up to date (relative to their own input files) before we can decide whether the `compute_mean` executable needs to be regenerated. 

This process can become very complex in large projects &ndash; hence the need for build systems!


## What C++ build system is used in this course?

To keep things as simple as possible on this course, we will use a simple script of our own design (the [simple_build](https://github.com/jdtournier/simple_build) project). On the environment we have set up for you, this script has already been made available as the command `build`. This script is capable of handling small projects, and does not require any setting up or configuration. 

To use it: simply change directory (using `cd`) to your project folder, and run `build`.

To remove all intermediate outputs (i.e. the object files and the executable), you can run `build clean`. This is sometimes required to reset the project, in case it ends up in an inconsistent state. If you have trouble compiling your project, it may be sufficient to `build clean` first, then `build` afresh.


<br>

> ▶️ Use the `build` command to compile the project as it currently stands. 
>
> Try running `build clean` and list the contents of the folder, before and after running `build` again.

<br>

For the build script to work as intended, the project must follow some simple rules:
- `cpp` files have the extension `.cpp`.
- system headers are *all* `#include`d within angled brackets (`<>`).
- local project headers are *all* `#include`d within inverted commas (`""`).
- any `cpp` file that contains a `main()` function will produce a matching   executable of the same name (minus the `.cpp` extension).
- any `cpp` file that needs to be compiled and linked into other executables needs to have a matching header of the same name, and this header needs to be `#include`d in at least one other `cpp` file.

You'll note that the project we've set up already follows these rules. In practice, this will be true for any simple project. 

<br>

> ▶️ Try adding a mistake in one of the file, and running `build` again. What happens then?

<br>

Any errors that might happened in the build will be recorded in the `build_log.txt` file for you to refer to later if necessary. You can view the contents using either:
  - `cat build_log.txt` (straight dump of file contents to terminal)
  - `less build_log.txt` (interactive viewer if the output is too long)


Try using the `build` command's `-verbose` option to see the rationale behind the script's actions:
```sh
$ build -verbose
# target executables detected: compute_mean
# using 16 jobs
# stats.o depends on stats.cpp stats.h
# - stats.o is already up to date
# load_data.o depends on load_data.cpp load_data.h
# - load_data.o is older than dependency load_data.h - needs update
[CC] g++ -D_GLIBCXX_DEBUG -D_GLIBCXX_DEBUG_PEDANTIC -g -std=c++20 -I. -c load_data.cpp -o load_data.o
# compute_mean.o depends on compute_mean.cpp load_data.h stats.h
# - compute_mean.o is older than dependency load_data.h - needs update
[CC] g++ -D_GLIBCXX_DEBUG -D_GLIBCXX_DEBUG_PEDANTIC -g -std=c++20 -I. -c compute_mean.cpp -o compute_mean.o
# compute_mean depends on stats.o load_data.o compute_mean.o
# - compute_mean is older than dependency load_data.o - needs update
[LD] g++ -g stats.o load_data.o compute_mean.o -o compute_mean```
```

You'll note there are more options in these commands than we've used so far. You don't need to know about them &ndash; but if interested, feel free to [look them up online](https://github.com/jdtournier/simple_build/blob/main/README.md), or using the `-help` option:
```
$ build -help
```


> [!IMPORTANT]
> From now on, please **use the `build` command to compile your code**. There is no need to invoke the compiler directly any more, and you will never be required to invoke the compiler directly in any serious project. It's a good idea to get familiar with using a C++ build system &ndash; even one as simple as the one we've provided for you here. 

> [!NOTE] 
> If you find anything isn't working as it should, please get in touch with [J-Donald Tournier](mailto:jacques-donald.tournier@kcl.ac.uk)!

## Exercises

TODO 

<br>

> ▶️ take an existing `main.cpp` and split it off into different files

<br>

> ▶️ take an existing project with a compile-time error (missing header), and fix it. 

<br>

> ▶️ take an existing project with a compile-time error (mismatched definition), and fix it. 

<br>

> ▶️ take an existing project with a compile-time error (missing closing semicolon on declaration), and fix it. 

<br>

> ▶️ take an existing project with a link-time error (unresolved symbol), and fix it. 

<br>

> ▶️ take an existing project with a link-time error (multiple definitions), and fix it. 

<br>



There are a few issues you may have noticed when completing the exercises above:
 
- A function *declared* within a header file must be fully *defined* in some `cpp` file (ideally, though not necessarily, a file named according to the matching header): otherwise this causes *undefined reference* errors at the final link stage, because no objects include the implementation for that function.

- functions should be *declared* within a header file, but cannot be *defined* within the header file: this causes *multiple definition* errors at the final link stage, because multiple object files now include the full implementation for that function.

- The *definition* of a function must include the exact same *declaration* as was provided in the header. Otherwise, they are understood to refer to different functions (maybe overloads of the same function). This can also lead to *undefined reference* errors, since there is no implementation for the version of the function that the rest of the program uses (even if you have provided an implementation, it's for a *different* function). 

- An error within a header file can lead to compile-time errors being reported elsewhere in, the `cpp` files that include that header. This is typically due to a missing semicolon (`;`) to end a function declaration, or a missing closing brace (`}`). This is a consequence of the way the compiler works: all `#include` directives are processed first, and the result is the fed into the compiler as one stream of code. At this point, the compiler will have a hard time figuring out exactly where the error lies.

As you can appreciate, there a few additional considerations to take into account when working with a multi-file project, but with a bit of practice, you will soon learn how to spot these problems and avoid them in the first place! 


# Inline functions & variables

We stated above that functions should only be *declared* in header files, and only *defined* in their matching `cpp` file. This isn't quite true: we can define functions in header files (and indeed sometimes *have* to), but we have to annotate that function to ensure the compiler and linker are aware that this function may have more than one defintion and that all definitions should be identical, so that the linker can just pick the first one it comes across. We do this using the `inline` specifier.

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





