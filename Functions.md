in this page, i will give you information about functions in GTProxy

# Utils Function
## Utils Function list
- `char** strsplit(const char* s, const char* delim, size_t* nb)`
- `char* CatchMessage(const char *message, ...)`
- `int findArray(char** array, char* val)`
- `char* arrayJoin(char** array, char* joinVal, char autoRemove)`
- `char* generateHex(int len)`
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
```

Output
```
Hello World 
```