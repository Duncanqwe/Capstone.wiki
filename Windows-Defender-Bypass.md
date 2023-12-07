### Create a DLL Demon

Generate a new payload, only changes are format should be `Windows Shellcode`
![image](https://github.com/Duncanqwe/Capstone/assets/70866959/a34034af-edf9-40d9-9ff3-1174279303dc)

### Cross Compile with x86_64

Use [this](https://github.com/Duncanqwe/Capstone/blob/efaae028e8c3762bb94a25826ae160abe4012a36/new.loader.cpp) edited Meterpreter Reverse Shell [(original)](https://github.com/gemini-security/Bypass-Windows-Defender-with-CPP-.DLL-Payload-File---Meterpreter-Reverse-Shell/blob/main/template.cpp)
> **Meterpreter:** This is a type of payload within the Metasploit framework. Meterpreter stands for 'Meta-Interpreter' and is an advanced, dynamically extensible payload. It operates entirely in memory and provides extensive control over an exploited target machine, allowing for advanced functions such as uploading/downloading files, capturing screenshots, and controlling the system's webcam and microphone.

Next use the following x86_64 command to cross compile the reverse shell 

`x86_64-w64-mingw32-g++ -shared --static new.loader.cpp -o new.loader.dll -fpermissive`

> * **x86_64-w64-mingw32-g++:** This specifies the compiler being used. As mentioned earlier, this is the GCC (GNU Compiler Collection) C++ compiler for cross-compiling applications for 64-bit Windows systems, using the MinGW-w64 toolchain.

> * **-shared:** This option tells the compiler to create a shared library. Shared libraries (on Windows, these are DLLs - Dynamic Link Libraries) are libraries that are loaded by applications at runtime, as opposed to being compiled into the applications.

> * **--static:** This option instructs the compiler to statically link libraries that are usually dynamically linked. This means that any library code used by the program will be included directly in the final executable, rather than being kept in separate library files. This can increase the size of the final executable but makes it more self-contained.

> * **new.loader.cpp:** This is the name of the source file that you're compiling. It's a C++ source file, as indicated by the .cpp extension.

> * **-o new.loader.dll:** The -o option specifies the output file's name. In this case, the compiled output will be named "new.loader.dll", which will be a DLL file due to the -shared option mentioned earlier.

> * **-fpermissive:** This flag tells the compiler to be more permissive about non-standard C++ code. This can be useful for compiling legacy code or code that doesn't strictly adhere to the C++ standards.


### Hide Shellcode

The AES script allows you to hide the shell code of the demon payload

dll runs without setting off defender
![image](https://github.com/Duncanqwe/Capstone/assets/70866959/06c43518-32ea-43dc-82d6-751154c66e42)
