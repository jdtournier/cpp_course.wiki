[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/jdtournier/cpp_course?quickstart=1)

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

This is a very small project, and yet our `cpp` file is already over 80 lines of code. For any reasonably sized project, this will grow and eventually become difficult to manage.

In practice, C++ projects are spread over many files, which has distinct advantages:
- it helps to keep our **code logically organised**
- it keeps **each individual file small enough to manage**
- it allows for **incremental and/or parallel compilation**
- it allows for **code re-use**

Of these, the last two points are probably the most important!


# Splitting a project over multiple files

In C & C++, we can use the `#include` directive to import another file into our
current code. Files designed to be included in this way are called *header files*. They typically have the `.h` extension (though `.hpp` is also commonly used).


We have already imported such header files in our project:
- `<iostream>`
- `<fstream>`
- `<string>`
- `<vector>`
- ...

These are *system header files*, which are provided as part of the standard C++ library. These C++ standard system headers do not have the `.h` extension. System headers should be included within *angled brackets*, e.g.: 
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

The [`#pragma once` preprocessor directive](https://en.wikipedia.org/wiki/Pragma_once) ensures that our header file will only be included once. This is to avoid *double inclusion* problems due to the inclusion of multiple header files, each of which may also include any number of other header files that it might need. If one of our header files includes another header file that our main program has already included, we could end up including the same header file twice. This is a problem, since the `#include` directive really is as simple as it sounds: it will blindly insert the contents of the matching file at this point, without checking whether that file may already have been included! 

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

We can replace the previous function definition with a single `#include` statement!

> [!IMPORTANT]
> Make sure to always use angled brackets (`<>`) for system headers, and inverted commas (`""`) for your own project headers ([as recommended here](https://gcc.gnu.org/onlinedocs/cpp/Include-Syntax.html), for example). This will become especially important when we start using our C++ build system later on in this course.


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

Compiling everyting in one go works, but it negates the benefits of incremental or parallel builds: we still have to recompile everything even if we have only made a small change in one file. In practice, build times for large projects can run into several minutes or even hours when compiling everything from scratch! Thankfully, there are smarter ways to deal with this.


# Building a multi-file project

In practice, the typical process to build a multi-file project is the following:

- We *compile* each `cpp` file independently, and store the output into an intermediate file format called an *object file*. These files contain the functions and symbols defined in our `cpp` file, translated into machine (binary) code. 

- We *link* the resulting object files together to generate the final *executable*. This process involves tracking all the references to the different functions used, making sure their implementations can all be found among the various objects and libraries, and producing the final executable. 

> [!Note]
> During the *link* stage, we may also link our code with external (static or dynamic) libraries (we will not cover this in great detail, interested readers can [read up on this online](https://www.geeksforgeeks.org/static-and-dynamic-linking-in-operating-systems/)).

The following diagram illustrates the process of compiling and linking for our project:

![the compile and link process](assets/compile_link.png)

Why bother when this could all be done with one command? The advantage of building our project this way is that each compile task can be done independently in parallel: this allows for *much* faster builds for large projects. 

Moreover, each of these tasks only needs to be performed if there has been a change in its inputs. For example, if we edit `load_data.cpp`, we do not need to re-compile `compute_mean.cpp`: one does not include the other. This allows for *incremental builds*: the only files we need re-generate are those whose inputs have been modified. This can save huge amounts of time when working on large projects, as it greatly cuts down the time between making an edit to the code and being able to test it.

## The translation unit

You'll note that each compile task has knowledge of the specific `cpp` file that it is compiling, *and* any header files it might have included &ndash; and any header files *they* might have included, and so on. What happens behind the scenes is that the input files are collated together by the [preprocessor](https://www.geeksforgeeks.org/c/cc-preprocessors/) before being fed to the compiler proper, by expanding all the `#include` directives (amongst other things). This combined preprocessor output is called a [translation unit](https://en.wikipedia.org/wiki/Translation_unit_%28programming%29), and consitutes the fundamental unit of processing for each independent run of the compiler. 

Understanding what goes into each translation unit makes it much easier to figure out what is going on when things go wrong.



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

> [!TIP]
> You may be wondering whether you really need to know all this &ndash; and that is a fair question! In practice, as you will find out shortly, you will rarely need to run any of these commands manually. But having a basic understanding of what is going on will really help when things go wrong &ndash; as they inevitably will! Whichever system you end up using to build your project, these are the commands that the system will use behind the scenes (or some variation of these). Having an understand of *which* command failed, and whether the error relates to the *compile* or *link* stage, will allow you to pinpoint the problem and fix it much more quickly.


<br>

> ▶️ Our code currently also contains a function `compute_mean()`, which we have left in the main `compute_mean.cpp` file. As our code grows, we will probably find that we have many such functions (maybe to compute the standard deviation, or the median, etc). It would be a good idea to group these functions into their own header file & matching `cpp` file to allow them to be re-used in other parts of the project. 
>
> Split off the `compute_mean()` function into another header file called `stats.h`, with a matching `stats.cpp` file, as shown above. Then compile each `cpp` file separately and link the resulting objects together to produce your final executable. Run it and verify it works as expected.
>
> To get started, you'll find the [original code here](../tree/main/examples/3B/process_patient_data).
> 
> *[🔍 check your answer](../tree/3B_split_compute_mean_function/examples/3B/process_patient_data) (or check the [diff](../commit/3B_split_compute_mean_function))*

<br>


> [!NOTE]
> When checking your answer to the above exercise, you will see that we now have a *folder* with all the required files. Increasingly, this is what our code is going to look like, as we start working on larger projects. 
>
> Often, the exercises will require you to make small changes to the project, to apply what you have just learned. In this case, it can be difficult to focus on what *changes* were made to the code as part of the exercise. To help with this, you'll note we also provide a link to the [diff](https://dev.to/shrsv/understanding-diff-formats-a-developers-guide-to-making-sense-of-changes-414o): a compact representation of the *difference* between two files, or in our case, between two *versions* of the same file. We are hosting the files used in this course on GitHub, and we can view the changes made to the code the last time it was changed (during the last [commit](https://docs.github.com/en/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/about-commits)).
>
> If you click on that link, you will see a page showing two columns, corresponding to the code before the last set of changes on the left, and the current state of the code on the right. Any lines that have been changed are shown in red (for deletion) or green for additions. Hopefully this will make it easier for you to understand exactly how we have solved these exercises!
>
> It is a very good idea to get used to navigating code this way, if you never use C++ again: this is how almost all modern code projects are hosted and managed, whether written in Matlab, Python, Java, C, C++, markdown, LaTex, etc. A good handle on how `git` and GitHub work is a very useful and highly transferable skill! If you're interested, GitHub provide a [good overview of the topic](https://docs.github.com/en/get-started/using-git/about-git).

## Automating the build

When we make changes to a file, it is not necessarily trivial to determine which `.cpp` files need to be recompiled. For example:
- If we edit `load_data.h`, we will need to recompile both `load_data.cpp` and `compute_mean.cpp`: both of these include `load_data.h`, so a change in `load_data.h` could have an impact on the code they produce.
- If we edit `load_data.cpp`, we only need to recompile `load_data.cpp`: `compute_mean.cpp` does not include any part of `load_data.cpp`.
- Likewise, if we edit `compute_mean.cpp`, we only need to recompile `compute_mean.cpp`.

The situation becomes much more complex for large projects: a header file can `#include` other header files, which themselves can `#include` other header files, etc. This can create a complex web of *dependencies*, which quickly becomes impossible to manage manually. Instead, we rely on *C++ build systems* to manage this.

There are *many* C++ build systems in current use, and very few that can be considered 'standard'. Different projects decide to use different build systems, on the basis of reputation, perceived ease of use, level of support, previous experience, etc. There are however a few well-known build systems: `GNU make`, `cmake`, `qmake`, `ninja`, `meson`, `scons`, ...

C++ build systems can themselves be very complex, difficult to understand and hard to manage well. Some of these tools handle many other tasks that are relevant in software engineering, such as managing external dependencies, handling different operating systems, testing, packaging, deployment, etc. The complexity and lack of standardisation around C++ build systems is probably the single biggest hurdle for beginners!


## How do C++ build systems work?

A comprehensive overview of C++ build systems is beyond the scope of this course, but it helps to have at least an understanding of what is involved. 

At their most basic, build systems work by:
- Working out which *target files* depends on which inputs: for any given *target* file that the build system needs to regenerate (whether by compiling or linking), which *input* files are involved in the process? Modifications to any of these input files should therefore trigger the regeneration of that target file. For example:
  - `load_data.o` depends on `load_data.cpp` & `load_data.h`
  - `compute_mean` depends on `compute_mean.o`, `load_data.o`, and `stats.o`
- Working out the exact command needed to regenerate any given *target* file when it needs to be regenerated. This could be an explicit command for each target, or a more generic *rule* for each *type* of target file.
- For every *target*  file in the project, establishing whether any of the inputs it depends on have been modified since the target file was last generated. This is most commonly done via *timestamps*: the time of last modification of each file. If the *target* file is older than any of its input files (or doesn't exist yet), then it need to be regenerated to bring it up to date.

This process needs to be done *recursively*: all dependencies of a target must themselves be up to date before we can work out whether the *target* file needs to be regenerated. 
  - for example, `compute_mean.o`, `load_data.o` and `stats.o` must all be up to date (relative to their own input files) before we can decide whether the `compute_mean` executable needs to be regenerated. 

This process can become very complex in large projects &ndash; hence the need for build systems!


## What C++ build system is used in this course?

To keep things as simple as possible on this course, we will use a simple script of our own design (the [simple_build](https://github.com/jdtournier/simple_build) project). On the environment we have set up for you, this script has already been made available as the command `build`. This script is capable of handling small projects, and does not require any setting up or configuration. 

To use it: simply change directory (using `cd`) to your project folder, and run `build`. For example:
```sh
@user ➜ /workspaces/oop_codespace (main) $ cd project
@user ➜ /workspaces/oop_codespace/project (main) $ build
[CC] g++ -D_GLIBCXX_DEBUG -D_GLIBCXX_DEBUG_PEDANTIC -g -std=c++20 -iquote . -c stats.cpp -o stats.o
[CC] g++ -D_GLIBCXX_DEBUG -D_GLIBCXX_DEBUG_PEDANTIC -g -std=c++20 -iquote . -c load_data.cpp -o load_data.o
[CC] g++ -D_GLIBCXX_DEBUG -D_GLIBCXX_DEBUG_PEDANTIC -g -std=c++20 -iquote . -c compute_mean.cpp -o compute_mean.o
[LD] g++ -g stats.o load_data.o compute_mean.o -o compute_mean
```
As you can see, the `build` command prints one line for each task that it is undertaking, prefixed with `[CC]` for compile tasks, and `[LD]` for link tasks. By default, the command includes a number of additional options, mostly to help with debugging, and also to ensure the compiler uses the expected version of the C++ standard (C++20). You do not need to understand or remember these options on this course!

To remove all intermediate outputs (i.e. the object files and the executable), you can run `build clean`. This is sometimes required to reset the project, in case it ends up in an inconsistent state. If you have trouble compiling your project, it may be sufficient to `build clean` first, then `build` afresh.


<br>

> ▶️ Use the `build` command to compile the project as it currently stands. 
>
> Try running `build clean` and list the contents of the folder, before and after running `build` again.

<br>

For the build script to work as intended, the project must follow some simple rules:
- `cpp` files have the extension `.cpp`.
- system headers are *all* included within angled brackets (`<>`).
- local project headers are *all* included within inverted commas (`""`).
- any `cpp` file that contains a `main()` function will produce a matching   executable of the same name (minus the `.cpp` extension).
- any `cpp` file that needs to be compiled and linked into other executables needs to have a matching header of the same name, and this header needs to be included in at least one other `cpp` file.

You'll note that the project we've set up already follows these rules. In practice, this will be true for any simple project. 

<br>

> ▶️ Try adding a mistake in one of the file, and running `build` again. What happens then?

<br>

Any errors that might have happened in the build will be recorded in the `build_log.txt` file for you to refer to later if necessary. You can view the contents using either:
  - `cat build_log.txt` (straight dump of file contents to terminal).
  - `less build_log.txt` (interactive viewer if the output is too long) &ndash; press `q` to exit and return to the terminal.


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
[LD] g++ -g stats.o load_data.o compute_mean.o -o compute_mean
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

<br>

> ▶️ We have a program that loads arrays of values from two separate text files, adds the values element-by-element to produce a new array of values, and stores the values produced in another text file. The program is currently written as a single file. Your task is to split it over multiple files in a suitable structure, as shown above.
> 
> **[Click here to access the initial project files](../tree/main/examples/3B/split_single_file)**
>
> *[🔍 check your answer](../tree/3B_split_program/examples/3B/split_single_file) (or check the [diff](../commit/3B_split_program))*

<br>

> ▶️ We have been given a project to list prime numbers up to 100. The program doesn't work. Find out what is wrong, and apply any fixes required to make it work correctly.
>
> **[Click here to access the initial project files](../tree/main/examples/3B/fix_compile_error1)**
> 
> *[🔍 check your answer](../tree/3B_primes/examples/3B/fix_compile_error1) (or check the [diff](../commit/3B_primes))*

<br>

> ▶️ We have a program to compute the square root of a number using the Babylonian method. The program doesn't work. Find out what is wrong, and apply any fixes required to make it work correctly.
>
> **[Click here to access the initial project files](../tree/main/examples/3B/fix_compile_error2)**
> 
> *[🔍 check your answer](../tree/3B_babylonian_sqrt/examples/3B/fix_compile_error2) (or check the [diff](../commit/3B_babylonian_sqrt))*

<br>


> ▶️ We have a program to compute $log(1+x)$ using its Maclaurin series. The program doesn't work. Find out what is wrong, and apply any fixes required to make it work correctly.
>
> **[Click here to access the initial project files](../tree/main/examples/3B/fix_compile_error3)**
> 
> *[🔍 check your answer](../tree/3B_log_one_plus_x/examples/3B/fix_compile_error3) (or check the [diff](../commit/3B_log_one_plus_x))*

<br>

> ▶️ We have a program to evaluate the Normal distribution. The program doesn't work. Find out what is wrong, and apply any fixes required to make it work correctly.
> 
> **[Click here to access the initial project files](../tree/main/examples/3B/fix_compile_error4)**
> 
> *[🔍 check your answer](../tree/3B_normal_distribution/examples/3B/fix_compile_error4) (or check the [diff](../commit/3B_normal_distribution))*

<br>

> ▶️ We have a program to compute the mean of its command-line arguments. The program doesn't work. Find out what is wrong, and apply any fixes required to make it work correctly.
> 
> **[Click here to access the initial project files](../tree/main/examples/3B/fix_link_error1)**
> 
> *[🔍 check your answer](../tree/3B_compute_argument_mean/examples/3B/fix_link_error1) (or check the [diff](../commit/3B_compute_argument_mean))*

<br>

> ▶️ We have a program to print each of its arguments backwards in upper case. The program doesn't work. Find out what is wrong, and apply any fixes required to make it work correctly.
> 
> **[Click here to access the initial project files](../tree/main/examples/3B/fix_link_error2)**
> 
> *[🔍 check your answer](../tree/3B_reverse_args/examples/3B/fix_link_error2) (or check the [diff](../commit/3B_reverse_args))*

<br>



There are a few issues you may have noticed when completing the exercises above:
 
- A function *declared* within a header file must be fully *defined* in some `cpp` file (ideally, though not necessarily, a file named according to the matching header): otherwise this causes *undefined reference* errors at the final link stage, because no objects include the implementation for that function.

- functions should be *declared* within a header file, but cannot be *defined* within the header file: this causes *multiple definition* errors at the final link stage, because multiple object files now include the full implementation for that function &ndash; one for each `cpp` file that includes that header file.

- The *definition* of a function must include the exact same *declaration* as was provided in the header. Otherwise, they are understood to refer to different functions (maybe overloads of the same function). This can also lead to *undefined reference* errors, since there is no implementation for the version of the function declared in your header file, which the rest of the program expects (even though you have provided an implementation, it's for a *different* function). 

- An error within a header file can lead to compile-time errors being reported elsewhere, for example in the `cpp` files that include that header. This is typically due to a missing semicolon (`;`) to end a function declaration, or a missing closing brace (`}`). This is a consequence of the way the compiler works: all `#include` directives are processed first, and the result is the fed into the compiler as one stream of code. At this point, the compiler will have a hard time figuring out exactly where the error originates from.

As you can appreciate, there a few additional considerations to take into account when working with a multi-file project, but with a bit of practice, you will soon learn how to spot these problems and avoid them in the first place! 


# Inline functions

We stated above that functions should only be *declared* in header files, and only *defined* in their matching `cpp` file. This is to ensure that the program meets the [one definition rule](https://en.wikipedia.org/wiki/One_Definition_Rule): functions cannot have more than one definition in the entire program. If functions are defined in header files, and subsequently included in multiple `cpp` files, then each of object files produced by the compiler will contain its own definition, and the linker will then produce a *multiple definition* error when it tries to bring everything together.

But we can in fact define functions in header files (and indeed sometimes *have* to). For this to work, we have to *annotate* that function to ensure the compiler and linker are both aware that this function may have more than one defintion and that all definitions should be identical, so that the linker can just pick the first one it comes across. We do this using the `inline` specifier.

To illustrate, let's first modify our project to also compute the standard deviation, in addition to the mean. To do this, we are going to use the standard formula:

$$ \sigma^2 = \frac{1}{N-1} \sum_{n=1}^{N} \left( x_n - \bar{x} \right)^2$$

where $\bar{x}$ is the mean.

<br> 

> ▶️ Starting from the current version of your `compute_mean()` program, write a function called `pow2()` to compute the square of a `float`. Place the declaration inside your `stats.h` file, and the definition inside your `stats.cpp` file.
> 
> Now write a function called `compute_stddev()` to compute the standard devation given an input `std::vector<float>`. Your function should make use of your existing `compute_mean()` function and your new `pow2()` function, and also be declared in the `stats.h` header file, and defined in the `stats.cpp` file. 
>
> Modify your `main()` function to display both the mean and standard deviation for each patient in the input file.
>
> *[🔍 check your answer](../tree/3B_compute_std_dev/examples/3B/process_patient_data) (or check the [diff](../commit/3B_compute_std_dev))*

<br>

We are now going to move the definition for our `pow2()` function inside our `stats.h` header file. In this case, the primary motivation for doing this is that it allows the compiler to replace a call to our function (`pow2(x)`) with the code that the function would have executed: just multiply the argument by itself (`x*x`). This avoids the computation and memory overhead associated with the function call (setting up the call stack frame, invoking the function, and then deleting the stack frame after the call), at the expense of inserting additional code at the point where we would have called the function. Hence, the primary (but not only) motivation for declaring a function `inline` is to improve performance.

For this to work, the compiler needs to know what code to substitute in place of the function call &ndash; and for that work, the full definition must be in the header file, so that it becomes available in any other `cpp` file that includes that header file. Ordinarily, this would break the [one definition rule](https://en.wikipedia.org/wiki/One_Definition_Rule) &ndash; which is why we have to use the `inline` keyword. 

<br>

> ▶️ Modify your code by moving the definition of your `pow2()` function within in the `stats.h` header file, and removing it from the `stats.cpp` file. Try to compile your project. What happens? 
> 
> Now add the `inline` keyword directly in front of the function signature for your `pow2()` function, as the first word on the same line. Can you compile your project now?
>
> *[🔍 check your answer](../tree/3B_declare_pow2_inline/examples/3B/process_patient_data) (or check the [diff](../commit/3B_declare_pow2_inline))*

<br>

As you will have noticed with the above examples, the `inline` keyword allows us to fully define a function within a header file. As a side effect, this makes it possible for the compiler to optimise out the function call if it deems it worthwhile. In fact, this is typically [how most online tutorials](https://www.geeksforgeeks.org/cpp/inline-functions-cpp/) will introduce the  `inline` keyword: as a hint to the compiler to optimise out that function call. However, bear in mind that the modern meaning of the `inline` keyword is really just to allow a specific function to have multiple, identical definitions across several [translation units](https://www.tutorialspoint.com/what-is-a-translation-unit-in-cplusplus). 

> [!TIP]
> It is not always obvious whether declaring a function `inline` will actually improve performance. First, note that declaring a function `inline` is merely a *hint* to the compiler that it can optimise out the function call &ndash; but it is under *no obligation* to do so. There are a few considerations that the compiler might take into account in its decision, which mostly come down to a compromise between the anticipated performance benefits weighed against the increased size of the executable ([larger code size can itself have a detrimental impact on performance](https://www.sandordargo.com/blog/2023/01/04/runtime-compiletime-binarysize)). 
> 
> In general, small functions are more likely to be expanded by the compiler, because doing so will not greatly increase the executable size, but also because the overhead of setting up the function call is much greater for a small function as a proportion of its overall runtime (for example, the `pow2()` function involves a single floating-point multiplication, which will probably complete in fewer clock cycles than it would take to set up and subsequently destroy the stack frame for the corresponding call!). Inlining large functions makes little sense as the overhead of the function call is only a small fraction of the overall runtime of the entire function &ndash; and it would greatly increase the size of the executable!
>
> Another consideration is how often the function is likely to be called. Inlining a function that is only called once or twice during a typical execution of our program will make no measurable difference to run time. But inlining a small function that is called repeatedly within a very tight loop can make a substantial difference. For example, if we were to square the image intensity for every pixel in a large image, inlining our `pow2()` function could potentially halve the overall run time, since this operation would be performed repeatedly many thousands of times.


# Debugging 

Debugging refers to the process of identifying and fixing errors in our program. There are many types of errors, broadly split into *compile-time* errors and *runtime* errors. 

Compile-time errors are errors reported by the compiler while building our project. While often frustrating, these are actually the least problematic: the compiler has identified a problem *before* we even try to run the program, and that's a good thing! As a general rule, we want mistakes to be identified as early as possible, *before* we release our program to our users. 

On the other hand, runtime errors can be very difficult to figure out and fix. If the program crashes or misbehaves, there will rarely be any indication of *why*. At this point, it is up to us to work out what might be happening: this is when we have to start actively *debugging*.

There are many tools available to programmers to assist with debugging: we can use [static analysis tools](https://en.wikipedia.org/wiki/Static_program_analysis) to inspect our code, we can run the program within a [debugger](https://en.wikipedia.org/wiki/Debugger), we can use various [code sanitizers](https://en.wikipedia.org/wiki/Code_sanitizer), we can run the program within an dynamic analysis framework (e.g. [valgrind](https://en.wikipedia.org/wiki/Valgrind)), and many others besides. 

On this course, we suggest relying on two simple approaches:
- Printing out the values of various variables at different points in the program, to make sure all the values are as you were expecting. If you can identify some variable with an unexpected value, you can backtrack to where that variable was set, and inspect what happened at that point, and hopefully figure out the problem.
- Adding a [verbose mode](https://www.lenovo.com/gb/en/glossary/what-is-verbose-mode/) to your program. The idea is to provide a way to activate a special debugging mode for our program, which will cause it to produce a much more [detailed *log*](https://en.wikipedia.org/wiki/Logging_%28computing%29) of what it is doing. This allows you and your users to figure out the exact sequence of events leading up to the crash. It also has the advantage of being built into your program: you should not need to recompile your program to enable it. This kind of functionality becomes especially important as your project grows in size and complexity, and starts being used more widely by other people.
- Plotting the data that you are currently working with is also a good way to identify issues that may not be so easy to spot simply by printing out the values on the terminal. This is important particularly when processing signals or images. 

## Printing out variables 

Printing out the value of variables like this is also referred to a [printf debugging](https://www.computer-dictionary-online.org/definitions-d/debugging-by-printf), and is often the simplest way to debug a problem (though not necessarily the most efficient!). It serves two purposes:
- It gives us an indication of how far the program got before crashing or misbehaving, and how it got there.
- It allows us to identify variables with unexpected values.

Let's consider the example below, the purpose of which is to find the roots of the function $f(x) = x^3-3x+3$ (i.e. the value of $x$ for which $f(x) = 0$) using the [Newton-Raphson method](https://en.wikipedia.org/wiki/Newton%27s_method). To do this, we need to also evaluate the derivate of our function: $f'(x) = 3x^2-3$. The algorithm starts from an initial guess, evaluates both $f(x)$ and $f'(x)$ at that point, computes the step $\delta x = -f(x)/f'(x)$, and updates $x$ accordingly until $\delta x = 0$. 

```cpp
#include <iostream>

float eval_function (float x)     { return x*x*x - 3.0*x + 3.0; }
float eval_derivative (float x)   { return 3.0*x*x - 3.0; }

int main()
{
  float dx, x = 0.0;
  int n = 0;

  do {
    dx = -eval_function (x) / eval_derivative (x);
    x += dx;
  } while (dx != 0.0);

  std::cout << "solution is at x = " << x << "\n";

  return 0;
}
```

<br>

> ▶️ Create a new project folder for this code, copy the code above into it, compile it, and run it. Does it work as expected?

<br>

> [!TIP]
> When a program is not responding or misbehaving, you can use the [Ctrl-C keyboard sequence](https://itsfoss.com/stop-program-linux-terminal/) to *interrupt* it. You will often need to do this, so it's a good idea to get familiar with this!

To understand what is going on, we can start by adding statements to print out the values within the loop:
```cpp
  ...
  do {
    dx = -eval_function (x) / eval_derivative (x);
    x += dx;
    std::cerr << "x = " << x << ", dx = " << dx << "\n";
  } while (dx != 0.0);
  ...
```

<br>

> ▶️ Add printing statements such as the one above to your code. Compile your program and test it. Does this help to figure out the problem?

<br>

You'll note that your program is stuck in a loop and keeps printing values to the terminal, making it impossible to see what the values might have been in the first few iterations. It might be a good idea to stop the algorithm after a few iterations, so we can see what happens early on.

<br>

> ▶️ Modify your code to halt the loop after 10 iterations. Can you see what the problem is? 
>
> Modify your code to print out the values of $f(x)$ and $f'(x)$ in addition to $x$ and $\delta x$.
>
> Now can you see what the problem is?

<br>

> ▶️ Having identified the issue, modify your code to detect when this issue is going to happen, in which case it should stop execution and provide a helpful error message to the user with some suggestion as to what to do.
>
> *[🔍 check your answer](../blob/3B_cubic_roots_check_zero_gradient/examples/3B/find_roots/main.cpp) (or check the [diff](../commit/3B_cubic_roots_check_zero_gradient))*

<br>

> ▶️ Modify your code to allow the user to specify the initial guess as the first command-line argument. If unspecified, the initial guess should be left at zero. 
>
> *[🔍 check your answer](../blob/3B_cubic_roots_initial_guess_as_first_argument/examples/3B/find_roots/main.cpp) (or check the [diff](../commit/3B_cubic_roots_initial_guess_as_first_argument))*

<br>

Unfortunately, even with these changes, the program still seems to be stuck... We need to keep debugging! But first, let's have a look at how we could make our lives a little bit easier when debugging in this way.

### Defining convenience macro functions

Printing out the value of some variable while developing or debugging a program is something that is done so often that it can become cumbersome to add `std::cerr` statements everywhere, only to then delete them again once we have found the issue. To ease the process, it is helpful to add some simple convenience functionality using [function-like preprocessor macros](https://www.geeksforgeeks.org/c/macros-and-its-types-in-c-cpp/) (this is in fact one of the few remaining legitimate uses for such macros). Such macros are a feature of the [preprocessor](https://www.geeksforgeeks.org/c/cc-preprocessors/), and are expanded before the compiler is invoked. Macros originate from the introduction of the C preprocessor back in 1973 (!), and are generally considered outdated and are strongly discouraged in modern C++. However, they do allow us to define this particularly useful macro:
```cpp
#define VAR(x) std::cerr << __FILE__ << ", in " << __func__ << "(), line " << __LINE__  << ": " << #x << " = " << x << "\n"
```
which we can then use at any point in the code to print out a given variable, for example:
```cpp
  ...
    x += dx;
    VAR(x);
    VAR(dx);
  } while (dx != 0.0);
  ...
```
This prints the variable name and its value, but also the exact file, function, and line number at the point we printed it, which allows us to also *trace* execution through our program:
```sh
@jdtournier ➜ /workspaces/cpp_course_private (main) $ build && ./solve 2
solve.cpp, in main(), line 21: x = 1.44444
solve.cpp, in main(), line 22: dx = -0.555556
solve.cpp, in main(), line 21: x = 0.928872
solve.cpp, in main(), line 22: dx = -0.515572
...
```

> [!TIP]
> We recommend you copy the above line into your own projects to help debug your programs from this point on. A good place to insert it is within the `debug.h` header that we will be adding shortly. 


Back to debugging our program:

<br>

> ▶️ Use the `VAR()` macro as suggested above, by copying its definition (the `#define` line above) near the top of your program (after the `#include` line, for example). Does this help to figure out what the problem is?

<br>

> [!TIP]
> To appreciate what the problem is, we need to talk about [machine precision](https://en.wikipedia.org/wiki/Machine_epsilon) and the impact it can have on calculations as performed on a computer ([click here for a detailed description of this topic](https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html)). In our case, the value of $x$ is as close to the true solution as the machine precision will allow, but just far enough that $f(x)$ does not evaluate to zero exactly. This means that the value of $\delta x$ will never be strictly zero, and the algorithm cannot converge. 

One way to fix this problem is to check for changes in the value of `x` *after* we have added `dx`: if there has been no change in `x` *even though `dx` was non-zero*, this must mean that we are as close to the solution as we can get, given the limitations of machine precision.

<br>

> ▶️ Modify the program to terminate when there is no difference between `x` and its previous value. Verify that this does resolve the issue.
>
> *[🔍 check your answer](../blob/3B_cubic_roots_update_convergence_check/examples/3B/find_roots/main.cpp) (or check the [diff](../commit/3B_cubic_roots_update_convergence_check))*

<br>


## Adding a verbose mode to our program

[Verbose mode](https://www.lenovo.com/gb/en/glossary/what-is-verbose-mode/) adds some form of [logging](https://en.wikipedia.org/wiki/Logging_%28computing%29) functionality to your program, which allows you and your users to immediately get detailed information about what your program was doing before it crashed. In many cases, this provides enough information to work out the problem. For your users, this is often the only way they can obtain any information to help them figure out a problem they may be having with your program (since they will rarely be in a position to recompile your code). When users report a problem, most of the time the only course of action is to ask them to run in verbose mode and then send you the output. It is a good idea to ensure your program is capable of running like this and that its verbose output is sufficiently detailed to be useful. 

### Checking for command-line options

The best way to enable verbose mode is via a [command-line option]((1A)-Getting-started-with-programming-with-C++#command-line-options): `-v` or `--verbose` are very commonly used for this purpose. The best place to check for the presence of a command-line option is at the very beginning of our `main()` function, before we start processing anything else. To help us with this, we are going to define a function called `set_verbose_mode()`, which is going to check for the presence of a specific option in the argument list, and if found, remove it from the argument list and set a global variable called `verbose_mode` to `true`:
```cpp
// We define a global variable to specify whether verbose mode is enabled.
// By default, this should be false.
bool verbose_mode = false;

// check for presence of option_name in command-line arguments.
// If found, remove the option from the argument list, and set the verbose_mode global variable to true.
void set_verbose_mode (int& argc, char* argv[])
{
  for (int n = 1; n < argc; n++) {
    if (argv[n] == std::string("-v")) {
      argc--;
      // shuffle remaining arguments back one place:
      for (int m = n; m < argc; m++)
        argv[m] = argv[m+1];
      verbose_mode = true;
      break;
    }
  }
}
```
There a few things to note to understand the code above:
- We need to convert the `"-v"` C-style string to a `std::string` so that the comparison operator (`==`) behaves as expected (otherwise we will be comparing *pointers*, which will *not* do what we want). 
- We are passing `argc` by reference, which allows us to *modify* it if necessary (as [explained in an earlier session]((2A)-Functions#pass-by-reference)). We will need this to reduce the number of arguments by one if we encounter the specific option we are looking for. 
- We are passing `argv` as originally provided to `main()`, which is sufficient for us to modify its contents. This is because `argv` is a *C-style array*, and is passed by *pointer* (as [explained in another earlier session]((2B)-Arrays-and-Standard-Library-containers.md)). 
- We loop through the argument list starting from 1 (no point in checking `argv[0]`, as this is the name of our command). If the option is encountered, we reduce the argument count (`argc`) by one, we shuffle all the remaining arguments down the list by one position (this happens in the nested loop), we set the global variable `verbose_mode` to `true`, and break out of the loop.

This allows us to check for the presence of the `-v` option in the argument list, and afterwards still treat the argument list as if the option hadn't been there. This allows the rest of the code to remain unmodified: the first argument is still `argv[1]`, even if in fact we have passed the `-v` option as the first *actual* command-line argument. 

We can use this function within `main()` as follows:

```cpp
...

int main (int argc, char* argv[])
{
  try {
    // main processing block:

    set_verbose_mode (argc, argv);

    // just to check:
    if (verbose_mode)
      std::cerr << "verbose mode enabled\n";

    if (argc < 2)
      throw std::out_of_range ("expected at least one argument for filename of input file");

    auto data = load_patient_data (argv[1]); // <- note we can still assume argv[1] is the filename!
    ...
```

<br>

> ▶️ Coming back to the previous `compute_mean` project, modify your code by adding the `set_verbose_mode()` function to your project, and make use of it within your `main()` function to check for the presence of the `-v` option. For now, the simplest approach is to place the function within the `compute_mean.cpp` file, along with the `verbose_mode` global variable definition. Later, we will move it to a more suitable location.
> 
> Verify that your project compiles and runs, and check that the program correctly identifies when it has been provided with the `-v` option. 
>
> Spend some time to make sure you understand how this all works!
>
> *[🔍 check your answer](../tree/3B_check_for_cmdline_option/examples/3B/process_patient_data) (or check the [diff](../commit/3B_check_for_cmdline_option))*

<br>



> [!NOTE]
> There are [many external libraries](https://hackingcpp.com/cpp/libs/cmdline_args_parsing.html) available to simplify the process of command-line parsing ([parsing](https://en.wikipedia.org/wiki/Parsing) refers to the process of interpreting or making sense of some input). The approach we are suggesting in the example above is only one of many different ways this could be done!


We can now detect when the `-v` option has been provided, and use that to turn on verbose mode by setting the `verbose_mode` variable to `true`. We can now rely on this variable to selectively print relevant information to the terminal as required. However, athough the `verbose_mode` variable is a [global variable]((2A)-Functions#global-scope), we have declared it within `compute_mean.cpp`: this means none of our other code files will be aware of its existence. To make it more widely usable, we need to declare it *within a header file*. 

<br>

> ▶️ Create a new header file called `debug.h`, and move the definition of the `verbose_mode` variable and the declaration of the `set_verbose_mode()` function into it. Create a new matching `cpp` file called `debug.cpp` and place the *definition* of the `set_verbose_mode()` function into it. Include the `debug.h` header file in `compute_mean.cpp`. 

<br>

It would make sense to print out information about the file we are loading when in verbose mode, and the best place to do this is within the `load_data()` function. Let's have a go at doing that.

<br>

> ▶️ Modify your code to include the `debug.h` header file in your `load_data.cpp` file, and to print out information about the file you're about to load when in verbose mode. Also print out information about the file you have just loaded before returning from your data loading function. 
>
> *[🔍 check your answer](../tree/3B_add_verbose_mode/examples/3B/process_patient_data) (or check the [diff](../commit/3B_add_verbose_mode))*

<br>

> [!TIP]
> Did you encounter a *multiple definition* error when trying to complete the exercises above? This can be solved in the same way as for functions: using the `inline` keyword &ndash; see below:


### Inline variables

In C++, global variables must also meet the [one definition rule](https://en.wikipedia.org/wiki/One_Definition_Rule): a global variable should only be *defined* once throughout the entire program (though it can be declared multiple times, as long as the declarations are all identical) &ndash; unless it is also declared `inline`:

**`debug.h`**:
```cpp
...
inline bool verbose_mode = false;
...
```

> [!NOTE]
> If you need to define a global variable within a header file, this is the simplest approach. An alternative approach would be to *declare only* in `debug.h`, and add a matching `debug.cpp` to *define* it. In this case however, we need to specify the variable as `extern` to ensure it is considered purely as a *declaration*:
>
> **`debug.h`**:
> ```cpp
> #pragma once
>
> extern bool verbose_mode;
> ...
>```
>
> **`debug.cpp`**:
> ```cpp
> #include "debug.h"
> 
> bool verbose_mode = false;
> ...
> ```
>
> While this is an option, using `inline` is simpler and cleaner, and is the recommended approach here.


### Adding a convenience logging function

To ease the process of printing logging information when verbose mode is enabled, it makes sense to define a convenience function to avoid having `if (verbose_mode)` statements everywhere:

<br>

> ▶️ Add a function called `log()` to your `debug.h` header file taking a single argument of type `std::string`, which will print the text provided to `std::cerr` with a leading `[DEBUG]` prefix, but *only* if verbose mode is enabled. 
> 
> In this case, it makes sense to declare this function `inline`, since most of the time our program will not be running in debug mode, and the function should essentially do nothing. If the compiler can inline our function, the only runtime performance overhead will be a simple `if` statement, rather than a full-blown function call.
>
> *[🔍 check your answer](../tree/3B_add_logging_function/examples/3B/process_patient_data) (or check the [diff](../commit/3B_add_logging_function))*

<br>

## Plotting data

When working with signals, it is often very useful to plot vectors of numbers, rather than printing the values to terminal. Unfortunately, plotting data is not trivial in C++: there is no standard functionality to do this. There are [many external libraries](https://en.wikipedia.org/wiki/List_of_platform-independent_GUI_libraries) that can be used for this &ndash; and none that will work in the specific cloud-based environment we are using on this course. Moreover, most of them are far too complex for this course. Many of them are also platform-specific, and will only work on a specific operating system. To keep things simple, we have produced a very simple, header-only library that provides just the functionality we need: the [terminal_graphics library](https://github.com/jdtournier/terminal_graphics).

### Using external libraries

> [!NOTE]
> This section is included for completeness. You will not need to know any of this on this course &ndash; but it is very useful information, whether you use C++ or not!

Before we start using the [terminal_graphics library](https://github.com/jdtournier/terminal_graphics), it is worth explaining what we mean by *external libraries*. 

We often need to perform certain tasks for which code already exists. For example, we may wish to perform matrix multiplications, or perform Fourier transforms. We could write the code to do all of this ourselves, but that is rarely a good use of our time &ndash; and often, it is simply not possible, or at best highly impractical. For example, it is [remarkably difficult to write efficient code for matrix multiplications](https://gist.github.com/nadavrot/5b35d44e8ba3dd718e595e40184d03f0) &ndash; and what if we need to solve more complex matrix problems, involving matrix inversions, etc?

In such cases, it is much better to use an external, well-maintained library, written by experts:
- it saves us time
- it means (a lot) fewer bugs
- less code for us to maintain, document, etc
- other developpers will likely already be familiar with well-known libraries
- ... and it often means we can do something that we simply wouldn't be able to do otherwise!

Libraries come in many formats, but will typically fall into one of the following categories:

#### [Header-only libraries](https://en.wikipedia.org/wiki/Header-only)

This is the simplest form. The library consists only of a set of header files. To use such a library, we only need to `#include` the appropriate header in our own code, and compile and link as before.

#### [Static libraries](https://en.wikipedia.org/wiki/Static_library)

In this case, the library consists of a set of header files, and a *static archive* file. This archive file is essentially formed by merging multiple object files together into a single file, typically with the suffix `.a`. To use it, we only need to:
  - `#include` the appropriate header in our own code and compile.
  - inform the linker to include the archive file when linking, along with our project's object files.

#### [Shared (dynamic) libraries](https://en.wikipedia.org/wiki/Shared_library)

In this case, the library consists of a set of header files, and a *shared library* file. This shared library file is also formed by merging multiple object files into a single file, but in this case the object files need to be produced using additional compiler options to allow them to be linked into our program at runtime. These libraries typically have with the suffix `.dll` (Windows), `.dylib` (macOS), or `.so` (Unix/Linux). To use them, we now need to:
  - `#include` the appropriate header in our own code and compile.
  - inform the linker to include the dynamic library file when linking, along with our project's object files.
  - ensure the dynamic library is available in the expected location at
    run-time on the target system.

With dynamic libraries, the executable *does not contain the functionality* provided by the library. Instead, when we launch our program, the operating system will need to locate all the shared library files that our program requires, and load them into our program before our program can be started. This means that if we wish to deploy our program on other computers, we need to make sure the required shared libraries are also installed and available on those systems, otherwise the program will not run!

This differs from header-only and static libraries, where all the required functions from these libraries has already been included into our executable: the libraries are no longer required after we have built our program, and do not need to be installed on the system where our program will run.


### The terminal_graphics library

We would like to plot the data we are operating on, so we can verify that it has been loaded correctly, or the operation we have just performed has been applied correctly, etc. One way to do this is to output the data to file, and display it using a different program. For example, we could write the values to a file, load that file in Matlab or Excel, and plot it from there. But that can rapidly become cumbersome. Thankfully, we can use our [terminal_graphics library](https://github.com/jdtournier/terminal_graphics) instead.

This library consists of a single header, which has already been installed on the systems you are using on this course. All we need to do is to `#include <termviz.h>`, and then invoke plotting commands as required. 

For now, we are going to stick to plotting vectors of data, which can be done using the `termviz::figure()` statement and related functionality. You can refer to the [online documentation](https://jdtournier.github.io/terminal_graphics/) for additional details. However, the following examples will hopefully illustrate the main features.

We can plot a `std::vector` of data with this line:
```cpp
termviz::figure().plot (vec);
```

<br>

> ▶️ Modify the code we have been working on so far to plot the data for the first patient in the file.
>
> *[🔍 check your answer](../tree/3B_plot_patient_data/examples/3B/process_patient_data) (or check the [diff](../commit/3B_plot_patient_data))*

<br>

This is what the above exercise should produce:

![terminal graphics, single line](assets/single_plot.png)

We can provide arguments to the main `termviz::figure()` call to provide the size of the plotting area, in pixels:
```cpp
termviz::figure(800,256).plot (vec);
```
We can also add more lines to the plot with additional `.plot()` calls:
```cpp
termviz::figure(800,256).plot(vec).plot(vec2,3);
```
The `.plot()` call accepts additional arguments to set the colour and other attributes if necessary. The colours are *indexed*: 0 for the background colour, 1 for the colour of the axes and text, 2 for the default plot colour, and higher numbers represent different colours. 

For clarity, we can split this over multiple lines. This is perfectly valid since in C++, statements end with a semicolon (`;`): the newline has no special meaning. This is what this might look like:
```cpp
termviz::figure(800,256)
  .plot(vec)
  .plot(vec2,3);
```

We can also set the *limits* on the axes using the `.xlim()` and `.ylim()` methods:

```cpp
termviz::figure (800,256)
  .ylim (80, 120)
  .plot (vec)
  .plot (vec2,3);
```

If necessary, we can also create a *named* instance of the figure, and invoke methods as required in separate statements. This is useful for example if we want to add multiple plots to the figure, but we don't know how many we're going to add ahead of time. This can be done like this:
```cpp
// let's assume our data consists of a list (vector) of vectors:
std::vector<std::vector<float>> list_of_data; 

...

auto fig = termviz::figure();
for (const auto& y : list_of_data)
  fig.plot (y);
fig.show();
```
In the above, note that the final `.show()` call can typically be left out: this will be called anyway as soon as the `fig` variable goes out of scope (when the variable is destroyed). 

<br>

> ▶️ Modify the plotting call to also plot the data for all the other patients in the file.
>
> *[🔍 check your answer](../tree/3B_plot_all_patient_data/examples/3B/process_patient_data) (or check the [diff](../commit/3B_plot_all_patient_data))*

<br>

This is what the above exercise should produce:

![terminal graphics, multiple lines](assets/multi_plot.png)

There are many more options available in this library. Take a look at [the demo code](https://github.com/jdtournier/terminal_graphics/blob/main/demo.cpp), or the [online documentation](https://jdtournier.github.io/terminal_graphics/) if necessary.



# C++ namespaces

You will have noticed that whenever we have used functionality from the C++ standard library, the objects and functions have had the prefix `std::`. And in the previous section, all the functionality provided by the `terminal_graphics` library has been prefixed with `termviz::`. These are *C++ namespaces*. 

## Why do we need namespaces?

[Name collisions](https://en.wikipedia.org/wiki/Name_collision) are a general problem in computing. Many projects will rely on functionality provided by other projects, and even within a single project, one part of the code will rely on functionality provided by some other part of the code. This makes it difficult to avoid using the same names across different projects!

We can minimise the problem by avoiding global variables. But this doesn't help with *functions*: regular functions are all declared at global scope! How do we avoid naming collisions for large projects, especially when they rely on functions included from other projects? This is where [C++ namespaces](https://www.geeksforgeeks.org/cpp/namespace-in-c/) can help. 

## How does a namespace work?

A namespace is essentially a *named scope* for your function and variable declarations. We have already been using a namespace from the start: the `std` namespace. This namespace is where all the functionality provided by the C++ standard is declared. For example, these are both declared within the `std` namespace:
- **`std::vector`:** the `vector` class (a type) declared within the `std` namespace
- **`std::cout`:** a variable (actually of type `std::ostream`) called `cout` declared within the `std` namespace

Accessing members of a namespace is done with the [*scope resolution   operator*](https://www.geeksforgeeks.org/scope-resolution-operator-in-c/) (`::`). This operator signifies that the element on the right-hand side is part of the element on the left-hand side: `std::vector` can be read as "the `vector` type within the `std` namespace.

The main purpose of C++ namespaces is to avoid name collisions. For example, we may very well want to declare a variable or function called `count` &ndash; but there is already a [C++ STL `count()` algorithm](https://www.geeksforgeeks.org/std-count-cpp-stl/)! Thankfully, it is declared within the `std` namespace: we can declare our variable or function `count` without the risk of name collisions with `std::count()`!

But perhaps more importantly, namespaces can be used to organise your code into logical units. You can think of them as *folders* for your functions. Using the example above, you can see how many different parts of your code may end up needing to define something like a `count()` function. If we place each one within its corresponding namespace, we can have as many versions of the `count()` function as we have namespaces, and refer to each uniquely as `std::count()`, `stats::count()`, `payroll::count()`, etc (assuming the `stats` and `payroll` namespaces have been defined). We can define these without worrying about naming conflicts in case this function has already been declared elsewhere, because we are declaring it as part of our own namespace.

## Declaring namespaces

Declaring variables or functions within a namespace is simply a matter of declaring them *within the scope of our namespace*. This also implicitly declares the namespace if it hadn't already been encountered.

For example:
```cpp
#pragma once

#include <iostream>
#include <string>

namespace debug {

  inline bool verbose_mode = false;

  void set_verbose_mode (int& argc, char* argv[]);

  inline void log (const std::string& text)
  {
    if (verbose_mode)
      std::cerr << "[DEBUG] " << text << "\n";
  }

}
```
And that's it! The global variable `verbose_mode` is now within the `debug` namespace, as are the `set_verbose_mode()` and `log()` functions.


## Working with namespaces

Any code declared within the same namespace can access other variables and functions within that namespace directly. This means our `log()` function can still use `verbose_mode` without modification. 

However, when accessing our variable or function from *outside* of the `debug` namespace, we can refer to it using its *fully qualified name*:
```cpp
  ...
  debug::log ("something happened");
  ...
```

<br>

> ▶️ Modify the `debug.h` header file for your current version of the `compute_mean()` project to declare all debugging and logging functionality within the `debug` namespace. Now make any further changes to your code necessary for your program to compile and run correctly.
>
> *[🔍 check your answer](../tree/3B_add_debug_namespace/examples/3B/process_patient_data) (or check the [diff](../commit/3B_add_debug_namespace))* 

<br>

There are however other ways to interact with namespaces. We can selectively bring one identifier (variable or function) into the current scope with the `using` declaration:
```cpp
using debug::log;

...

log ("something happened");
...
```

We can also bring *all* identifiers declared in a namespace into the current scope with the `using namespace` directive: 
```cpp
using namespace debug;

...

log ("something happened");
...
```

> [!WARNING]
> In practice, the `using namespace` directive is **strongly discouraged**: it bring *everything* from that namespace into the current scope, *including* variables or functions you might not have known about! This negates the name collision benefits that C++ namespaces were meant to address!
>
> It is particularly bad practice to make use of `using namespace` directives at *global scope* within *header files*. It is acceptable to use `using namespace` within your own `cpp` files, but it would still not be considered good practice.
> 
> However, header files are supposed to be used by other code!  Any such global declaration will *pollute* the namespace of any code that `#include`s your header. This will affect the entire [translation unit](https://en.wikipedia.org/wiki/Translation_unit_%28programming%29) from the point your header is `#include`d, and this can lead to problems due to unexpected naming conflicts.


The general recommendation is to avoid the `using namespace` directive &ndash; especially at *global scope*.  It is much better to use the fully qualified name, or if it really helps code readability, use the selective `using` declaration for the specific identifiers you need. However, if you really must use it, make sure to only use at *function* or *block* scope, where it can't leak into the global scope of your program.

> [!NOTE]
> In spite of the general recommendation to avoid blanket `using namespace` directives in any serious project, you will find that many (if not most) C++ tutorials make use of this directive from the very beginning, starting at 'hello world':
> ```cpp
> #include <iostream>
>
> using namespace std;
>
> int main() {
>   cout << "Hello World!\n";
>   return 0;
> }
> ```
>
> This brings *everything* declared within the `std` namespace into the *global* scope. This does help to keep the code cleaner by avoiding the need for `std::` as a prefix for `std::cerr`, `std::vector`, `std::string`, etc.  This makes it a bit easier when getting started with C++, but given that [its use is considered bad practice](https://www.geeksforgeeks.org/using-namespace-std-considered-bad-practice/), we have decided not to use it on this course to avoid picking up bad habits.


# Recommended structure for new projects

We have covered a lot of ground in this session, and made a lot of recommendations! To help going forward, we recommend you use the structure set up at the link below when starting new projects. It includes the debugging tools, logging functions with verbose mode, and exception handling framework all set up and ready to go, allowing you to focus on the additional functionality required for your program. 


**[Click here for our recommended structure for new projects](../tree/main/examples/3B/recommended_structure)**

> [!TIP]
> Bear in mind that there are many ways to set up software projects, and the recommended structure provided above will not always be suitable by any means! This is a simple structure meant as a starting point for simple command-line projects on this course. If you do anything more complicated in C++, you will no doubt be using different structures and external libraries, etc. 

# Summary

- For any serious project, the code will need to be split up over multiple files
  - files can be `cpp` files or header files.
  - header files are destined to be *included* in other header or `cpp` files.
  - header files typically contain *declarations* of functions, but not their definitions.
  - `cpp` files rely on the functions declared in any header files they include, and typically provide the *definitions* of the functions declared in their matching header file (or the `main()` function).
- When compiling multi-file projects:
  - Each `cpp` file will be *compiled* independently into a corresponding *object* file
  - All the required object files are then *linked* together to produce the final executable.
  - Managing the different interactions between all these files, and keeping track of what modifications have been made to any of our files, and whether this should trigger re-compilation of one or more files, etc. is complicated.
  - This is why any serious project will rely on a *C++ build system*.
  - On this course, we are using a very simple, zero-configuration solution: `build` &ndash; make sure you know how to use it!
- We can use the `inline` keyword to *define* a function or global variable within a header file, to get around the *one definition rule*.
- Debugging a program is a fundamental skill in programming.
  - There are many tools that can be used to assist with debugging, but to keep things manageable on this course, we will rely on very simple strategies.
  - The compiler will catch many errors before we even try to run the code. 
  - When we have runtime errors, we can use *printf debugging* to track the value of specific variables at various points in our program.
    - we can use our convenience `VAR` macro to help with this.
  - We can also build some logging functionality into our program, which we can activate when required with a command-line option. This becomes especially useful when other people start using our program.
  - We can plot arrays of data in various ways to ensure the correct operation of various stages of our program. For this, we can use our own `terminal_graphics` library &ndash; make sure you are familiar with its use!
- C++ namespaces are a way to organise our code into distinct sub-units and avoid naming conflicts.
  - The `std::` prefix refers to the `std` namespace, where all the standard C++ functionality is declared.
  - We can declare our own namespace if we wish to better organise our code and avoid the potential for naming conflicts with other parts of the code, the standard library, or any other external library that we might be using.


