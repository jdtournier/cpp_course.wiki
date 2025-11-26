### Split function into separate files


**`load_data.h`**:
```cpp
#pragma once

#include <string>
#include <vector>

std::vector<std::vector<float>> load_patient_data (const std::string& filename);
```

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


**`stats.h`**:
```cpp
#pragma once

#include <vector>

float compute_mean (const std::vector<float>& data);
```


**`stats.cpp`**:
```cpp
#include <vector>

#include "stats.h"

float compute_mean (const std::vector<float>& data)
{
  float sum = 0.0;
  for (const auto& value : data)
    sum += value;
  return sum / data.size();
}
```


**`compute_mean.cpp`**:
```cpp
#include <iostream>
#include <stdexcept>

#include "load_data.h"
#include "stats.h"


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

Compile with:
```sh
$ g++ -c compute_mean.cpp -o compute_mean.o
$ g++ -c load_data.cpp -o load_data.o
$ g++ -c stats.cpp -o stats.o
```

Then link with:
```sh
$ g++ load_data.o compute_mean.o stats.o -o compute_mean
```



### Compute standard deviation


**`stats.h`**:
```cpp
#pragma once

#include <vector>

float pow2 (float x);
float compute_mean (const std::vector<float>& data);
float compute_stddev (const std::vector<float>& data);
```


**`stats.cpp`**:
```cpp
#include <vector>
#include <cmath>

#include "stats.h"

float pow2 (float x)
{
  return x*x;
}


float compute_mean (const std::vector<float>& data)
{
  float sum = 0.0;
  for (const auto& value : data)
    sum += value;
  return sum / data.size();
}



float compute_stddev (const std::vector<float>& data)
{
  const float mean = compute_mean (data);
  float sum_diff = 0.0;
  for (const auto& value : data)
    sum_diff += pow2 (value-mean);
  return std::sqrt(sum_diff / (data.size()-1));
}
```


**`compute_mean.cpp`**:
```cpp
#include <iostream>
#include <stdexcept>

#include "load_data.h"
#include "stats.h"


int main (int argc, char* argv[])
{
  try {
    // main processing block:

   if (argc < 2)
      throw std::out_of_range ("expected at least one argument for filename of input file");

    auto data = load_patient_data (argv[1]);

    for (const auto& pat : data)
      std::cout << compute_mean (pat) << " ± " << compute_stddev (pat) << "\n";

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


### Declaring the pow2() function inline

**`stats.h`**:
```cpp
#pragma once

#include <vector>

inline float pow2 (float x) { return x*x; }

float compute_mean (const std::vector<float>& data);
float compute_stddev (const std::vector<float>& data);
```


**`stats.cpp`**:
```cpp
#include <vector>
#include <cmath>

#include "stats.h"

float compute_mean (const std::vector<float>& data)
{
  float sum = 0.0;
  for (const auto& value : data)
    sum += value;
  return sum / data.size();
}



float compute_stddev (const std::vector<float>& data)
{
  const float mean = compute_mean (data);
  float sum_diff = 0.0;
  for (const auto& value : data)
    sum_diff += pow2 (value-mean);
  return std::sqrt(sum_diff / (data.size()-1));
}
```

### Checking for a command-line option

**`compute_mean.cpp`**:
```cpp
#include <iostream>
#include <stdexcept>

#include "load_data.h"
#include "stats.h"

// We define a global variable to specify whether verbose mode is enabled.
// By default, this should be false.
bool verbose_mode = false;

// check for presence of option_name in command-line arguments.
// If found, remove the option from the argument list, and return true.
// If not, found return false.
bool check_for_option (const std::string& option_name, int& argc, char* argv[])
{
  for (int n = 1; n < argc; n++)
    if (argv[n] == option_name) {
      argc--;
      for (int m = n; m < argc; m++)
        argv[m] = argv[m+1];
      return true;
    }
  return false;
}




int main (int argc, char* argv[])
{
  try {
    // main processing block:

    verbose_mode = check_for_option ("-v", argc, argv);
    if (verbose_mode)
      std::cerr << "running in verbose mode\n";

   if (argc < 2)
      throw std::out_of_range ("expected at least one argument for filename of input file");

    auto data = load_patient_data (argv[1]);

    for (const auto& pat : data)
      std::cout << compute_mean (pat) << " ± " << compute_stddev (pat) << "\n";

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



### Checking for verbose mode

**`debug.h`**:
```cpp
#pragma once

// We define a global variable to specify whether verbose mode is enabled.
// By default, this should be false.
inline bool verbose_mode = false;
```

**`compute_mean.cpp`**:
```cpp
#include <iostream>
#include <stdexcept>

#include "debug.h"
#include "load_data.h"
#include "stats.h"

// check for presence of option_name in command-line arguments.
// If found, remove the option from the argument list, and return true.
// If not found, return false.
// Note that this function will modify argc & argv if the option is found
bool check_for_option (const std::string& option_name, int& argc, char* argv[])
{
  for (int n = 1; n < argc; n++)
    if (argv[n] == option_name) {
      // We remove the option from the list, which means one less argument:
      argc--;  
      // Shift all remaining arguments back one position in the list, 
      // overwriting the option we just matched in the process:
      for (int m = n; m < argc; m++)
        argv[m] = argv[m+1];

      return true;
    }
  return false;
}



int main (int argc, char* argv[])
{
  try {
    // main processing block:

    verbose_mode = check_for_option ("-v", argc, argv);
    if (verbose_mode)
      std::cerr << "running in verbose mode\n";

   if (argc < 2)
      throw std::out_of_range ("expected at least one argument for filename of input file");

    auto data = load_patient_data (argv[1]);

    for (const auto& pat : data)
      std::cout << compute_mean (pat) << " ± " << compute_stddev (pat) << "\n";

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

**`load_data.cpp`**:
```cpp
#include <iostream>
#include <fstream>
#include <sstream>
#include <string>
#include <vector>
#include <stdexcept>

#include "debug.h"
#include "load_data.h"

std::vector<std::vector<float>> load_patient_data (const std::string& filename)
{
  if (verbose_mode)
    std::cerr << "loading file \"" << filename << "\"...\n";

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

  if (verbose_mode)
    std::cerr << "found " << data.size() << " patients in file \"" << filename << "\"\n";


  return data;
}
```


### Convenience logging function

**`debug.h`**:
```cpp
#pragma once

#include <iostream>
#include <string>

// We define a global variable to specify whether verbose mode is enabled.
// By default, this should be false.
inline bool verbose_mode = false;

inline void log (const std::string& text)
{
  if (verbose_mode)
    std::cerr << "[DEBUG] " << text << "\n";
}
```


**`load_data.cpp`**:
```cpp
#include <iostream>
#include <fstream>
#include <sstream>
#include <string>
#include <vector>
#include <stdexcept>

#include "debug.h"
#include "load_data.h"

std::vector<std::vector<float>> load_patient_data (const std::string& filename)
{
  log ("loading file \"" + filename + "\"...");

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

  log ("found " + std::to_string(data.size()) + " patients in file \"" + filename + "\"");

  return data;
}
```