# String Operation
### string -> integer
int stoi(string)


### integer to string
string to_string(int)
string to_string(double)

### char to integer
int a = "4" - "0";

### char to ascii
int("a")

***

# Tokenization

```
std::vector<std::string> split(const std::string& s, char delimiter)
{
   std::vector<std::string> tokens;
   std::string token;
   std::istringstream tokenStream(s);
   while (std::getline(tokenStream, token, delimiter))
   {
      tokens.push_back(token);
   }
   return tokens;
}
```
# Lower_bound and Upper_bound

lower_bound return the first element >= val;
upper_bound return the first element > val.
