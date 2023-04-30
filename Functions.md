in this page, i will give you information about functions in GTProxy

# Utils Function
## Utils Function list
- [`char** strsplit(const char* s, const char* delim, size_t* nb)`](https://github.com/GuckTubeYT/GTProxy/wiki/Functions/#strplit)
- [`char* CatchMessage(const char *message, ...)`](https://github.com/GuckTubeYT/GTProxy/wiki/Functions#catchmessage)
- [`int findArray(char** array, char* val)`](https://github.com/GuckTubeYT/GTProxy/wiki/Functions#findarray)
- [`char* arrayJoin(char** array, char* joinVal, char autoRemove)`](https://github.com/GuckTubeYT/GTProxy/wiki/Functions#arrayjoin)
- [`char* generateHex(int len)`](https://github.com/GuckTubeYT/GTProxy/wiki/Functions#generatehex)
- `char* generateGID()`
- `char* generateKlv(char* gameVersion, char* hash, char* rid, char* protocol, char isAndroid)`
- `int findStr(char* str, char* toFind)`
- `char isStr(unsigned char* str, unsigned char* toFind, char isEndLine)`
- `char includeStr(const unsigned char* str, const unsigned char* toFind, int len)`
- `int32_t protonHash(const char* data)`

## strplit()

function = `char** strsplit(const char* s, const char* delim, size_t* nb)`

what is this for? this is for split the string

Example

```
char** split = strsplit("Hello World", " ", 0);
int a = 0;
while(split[a]) printf("%s ", split[a++]);
free(split) // if you are using strsplit, dont forget to free()
```

Output
```
Hello World 
```

- Back to [Utils Function List](https://github.com/GuckTubeYT/GTProxy/wiki/Functions#utils-function-list)

## CatchMessage()

function = `char* CatchMessage(const char *message, ...)`

What is it for? this is for format to string<br>
so, if you want to join the string using format, and you want to return it to string, you can use `CatchMessage()`

Example

```
printf("%s\n", CatchMessage("%s%s", "Hello ", "World"));
```

Output

```
Hello World
```

- Back to [Utils Function List](https://github.com/GuckTubeYT/GTProxy/wiki/Functions#utils-function-list)

## findArray()
function = `int findArray(char** array, char* val)`

what is it for? this is for find the array<br>
So, if you want to find find the array with string "blabla" (for example), and it will return integer

Example

```
char* split = strsplit("Hello World", " ", 0);
printf("%s\n", split[findArray(split, "World")]);
free(split) // if you are using strsplit, dont forget to free()
```

Output

```
World
```

- Back to [Utils Function List](https://github.com/GuckTubeYT/GTProxy/wiki/Functions#utils-function-list)

## arrayJoin()

function = `char* arrayJoin(char** array, char* joinVal, char autoRemove)`

What is it for? this is for join the array, into string<br>
if you set autoRemove to 1, if the array is empty, the arrayJoin will not put empty array to the result

Example (autoRemove = 0)
```
char** split = strsplit("Hello Hi World", " ", 0);
char* result = arrayJoin(split, " ", 0);

printf("%s\n", result);

free(split);
free(result);
```

Output
```
Hello Hi World 
```

Example (autoRemove = 1)
```
char** split = strsplit("Hello Hi World", " ", 0);
split[1] = ""; // "Hi" -> empty
char* result = arrayJoin(split, " ", 1);

printf("%s\n", result);

free(split);
free(result);
```

Output
```
Hello World 
```

- Back to [Utils Function List](https://github.com/GuckTubeYT/GTProxy/wiki/Functions#utils-function-list)

## GenerateHex()

function = `char* generateHex(int len)`

What is it for? this is for generating hex (2 character 1 len)

Example

```
char* hex = generateHex(16);
printf("%s\n", hex);
free(hex);
```

- Back to [Utils Function List](https://github.com/GuckTubeYT/GTProxy/wiki/Functions#utils-function-list)