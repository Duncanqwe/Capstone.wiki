### Create a DLL Demon

Generate a new payload, only changes are format should be `Windows Shellcode`
![image](https://github.com/Duncanqwe/Capstone/assets/70866959/a34034af-edf9-40d9-9ff3-1174279303dc)

### Cross Compile with x86_64

Use [this](https://github.com/Duncanqwe/Capstone/blob/efaae028e8c3762bb94a25826ae160abe4012a36/new.loader.cpp) edited Meterpreter Reverse Shell [(original)](https://github.com/gemini-security/Bypass-Windows-Defender-with-CPP-.DLL-Payload-File---Meterpreter-Reverse-Shell/blob/main/template.cpp)
> **Meterpreter:** This is a type of payload within the Metasploit framework. Meterpreter stands for 'Meta-Interpreter' and is an advanced, dynamically extensible payload. It operates entirely in memory and provides extensive control over an exploited target machine, allowing for advanced functions such as uploading/downloading files, capturing screenshots, and controlling the system's webcam and microphone.

Next use the following [x86_64](https://github.com/Duncanqwe/Capstone/wiki/Tools-and-Command-Breakdown#x86_64) command to cross compile the reverse shell 

`x86_64-w64-mingw32-g++ -shared --static new.loader.cpp -o new.loader.dll -fpermissive`


### Hide Shellcode

The AES script allows you to hide the shell code of the demon payload

dll runs without setting off defender
![image](https://github.com/Duncanqwe/Capstone/assets/70866959/06c43518-32ea-43dc-82d6-751154c66e42)
