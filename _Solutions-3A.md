### Compute mean from data in file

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

  double sum = 0.0;
  int count = 0;

  int n;
  while (infile >> n) {
    sum += n;
    count++;
  }

  std::cout << "Mean value computed from file \"" << filename << "\" = " << sum/count << "\n";

  return 0;
}
```


### Load data from file

```cpp
#include <iostream>
#include <fstream>
#include <string>
#include <vector>

int main()
{
  std::string filename = "data.txt";

  std::ifstream infile (filename);
  if (!infile) {
    std::cerr << "ERROR: failed to open file \"" << filename << "\" for reading - aborting\n";
    return 1;    // <- we return from main() with a non-zero exit code
  }

  std::cout << "File \"" << filename << "\" opened successfully\n";

  std::vector<int> data;

  int n;
  while (infile >> n)
    data.push_back (n);

  std::cout << "Loaded " << data.size() << " entries from the file \"" << filename << "\"\n";

  return 0;
}
```

### Load data from file using a function

```cpp
#include <iostream>
#include <fstream>
#include <string>
#include <vector>

std::vector<int> load_data (const std::string& filename)
{
  std::vector<int> data;

  std::ifstream infile (filename);
  if (!infile) {
    std::cerr << "ERROR: failed to open file \"" << filename << "\" for reading - aborting\n";
    return data;
  }

  int n;
  while (infile >> n)
    data.push_back (n);

  return data;
}



int main()
{
  std::string filename = "data.txt";

  auto data = load_data (filename);

  std::cout << "Loaded " << data.size() << " entries from the file \"" << filename << "\"\n";

  return 0;
}
```


### Write text to file

```cpp
#include <iostream>
#include <fstream>
#include <string>

int main()
{
  std::string filename = "data_out.txt";

  std::ofstream outfile (filename);
  if (!outfile) {
    std::cerr << "ERROR: failed to open file \"" << filename << "\" for writing - aborting\n";
    return 1;
  }

  outfile << "The demonstration code successfully wrote this line to the file \"" << filename << "\"\n";

  return 0;
}
```



### Write modified data to file

```cpp
#include <iostream>
#include <fstream>
#include <string>
#include <vector>

std::vector<int> load_data (const std::string& filename)
{
  std::vector<int> data;

  std::ifstream infile (filename);
  if (!infile) {
    std::cerr << "ERROR: failed to open file \"" << filename << "\" for reading - aborting\n";
    return data;
  }

  int n;
  while (infile >> n)
    data.push_back (n);

  return data;
}



int main()
{
  std::string filename_in = "data.txt";
  std::string filename_out = "data_out.txt";

  auto data = load_data (filename_in);

  std::ofstream outfile (filename_out);
  if (!outfile) { // <- error checking is the same of for std::ifstream
    std::cerr << "ERROR: failed to open file \"" << filename_out << "\" for writing - aborting\n";
    return 1;
  }

  for (int n = 0; n < data.size()-1; n++)
    outfile << data[n+1]-data[n] << " ";
  outfile << "\n";

  return 0;
}
```



### Write data to file using a function

```cpp
#include <iostream>
#include <fstream>
#include <string>
#include <vector>

std::vector<int> load_data (const std::string& filename)
{
  std::vector<int> data;

  std::ifstream infile (filename);
  if (!infile) {
    std::cerr << "ERROR: failed to open file \"" << filename << "\" for reading - aborting\n";
    return data;
  }

  int n;
  while (infile >> n)
    data.push_back (n);

  return data;
}


void write_data (const std::vector<int>& data, const std::string& filename)
{
  std::ofstream outfile (filename);
  if (!outfile) { // <- error checking is the same of for std::ifstream
    std::cerr << "ERROR: failed to open file \"" << filename << "\" for writing - aborting\n";
    return;
  }

  for (const auto& x : data)
    outfile << x << " ";
  outfile << "\n";
}



int main()
{
  std::string filename_in = "data.txt";
  std::string filename_out = "data_out.txt";

  auto data = load_data (filename_in);

  std::vector<int> pairwise_diff (data.size()-1);
  for (int n = 0; n < pairwise_diff.size(); n++)
    pairwise_diff[n] = data[n+1]-data[n];

  write_data (pairwise_diff, filename_out);

  return 0;
}
```



### Read data line by line

```cpp

#include <iostream>
#include <fstream>
#include <sstream>
#include <string>

int main()
{
  std::string filename = "patient_data.txt";

  std::ifstream infile (filename);
  if (!infile) {
    std::cerr << "ERROR: failed to open file \"" << filename << "\" for reading - aborting\n";
    return 1;
  }

  int n = 0;
  std::string line;
  while (std::getline (infile, line)) {
    std::istringstream line_stream (line);

    std::string patient_ID;
    line_stream >> patient_ID;

    float val, measurement_count = 0;
    while (line_stream >> val)
      measurement_count++;

    std::cout << "line " << n++ << ": patient ID \"" << patient_ID << "\" has " << measurement_count << " measurements\n";
  }

  return 0;
}
```




### Read data line by line using a function

```cpp
#include <iostream>
#include <fstream>
#include <sstream>
#include <string>
#include <vector>

std::vector<std::vector<float>> load_patient_data (const std::string& filename)
{
  std::vector<std::vector<float>> data;

  std::ifstream infile (filename);
  if (!infile) {
    std::cerr << "ERROR: failed to open file \"" << filename << "\" for reading - aborting\n";
    return data;
  }

  int n = 0;
  std::string line;
  while (std::getline (infile, line)) {
    std::istringstream line_stream (line);

    std::string patient_ID;
    line_stream >> patient_ID;

    std::vector<float> pat_data;
    float value;
    while (line_stream >> value)
      pat_data.push_back (value);

    data.push_back (pat_data);
  }

  return data;
}


int main()
{
  std::string filename = "patient_data.txt";

  auto data = load_patient_data (filename);

  for (const auto& pat : data) {
    float sum = 0.0;
    for (const auto& value : pat)
      sum += value;
    std::cout << sum / pat.size() << "\n";
  }

  return 0;
}
```


### Using command-line arguments to read file

```cpp
#include <iostream>
#include <fstream>
#include <sstream>
#include <string>
#include <vector>

std::vector<std::vector<float>> load_patient_data (const std::string& filename)
{
  std::vector<std::vector<float>> data;

  std::ifstream infile (filename);
  if (!infile) {
    std::cerr << "ERROR: failed to open file \"" << filename << "\" for reading - aborting\n";
    return data;
  }

  int n = 0;
  std::string line;
  while (std::getline (infile, line)) {
    std::istringstream line_stream (line);

    std::string patient_ID;
    line_stream >> patient_ID;

    std::vector<float> pat_data;
    float value;
    while (line_stream >> value)
      pat_data.push_back (value);

    data.push_back (pat_data);
  }

  return data;
}


int main (int argc, char* argv[])
{
  if (argc < 2) {
    std::cerr << "ERROR: expected name of data file to be provided as first argument\n";
    return 1;
  }

  auto data = load_patient_data (argv[1]);

  for (const auto& pat : data) {
    float sum = 0.0;
    for (const auto& value : pat)
      sum += value;
    std::cout << sum / pat.size() << "\n";
  }

  return 0;
}
```


### Throwing exceptions

```cpp
#include <iostream>
#include <fstream>
#include <string>
#include <vector>
#include <stdexcept>

std::vector<int> load_data (const std::string& filename)
{
  std::ifstream infile (filename);
  if (!infile)
    throw std::runtime_error ("failed to open file \"" + filename + "\" for reading");

  int n;
  std::vector<int> data;
  while (infile >> n)
    data.push_back (n);

  return data;
}



int main(int argc, char* argv[])
{
  if (argc < 2)
    throw std::runtime_error ("expected at least one argument for filename of input file");

  auto data = load_data (argv[1]);

  std::cout << "Loaded data from \"" << argv[1] << "\" of size " << data.size() << "\n";

  return 0;
}
```
