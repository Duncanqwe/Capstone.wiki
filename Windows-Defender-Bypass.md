### Create a DLL Demon

* Generate a new payload, only changes are format should be `Windows Shellcode`
![image](https://github.com/Duncanqwe/Capstone/assets/70866959/a34034af-edf9-40d9-9ff3-1174279303dc)

### Cross Compile with X86_64

* Use [this](https://github.com/Duncanqwe/Capstone/blob/efaae028e8c3762bb94a25826ae160abe4012a36/new.loader.cpp) edited Meterpreter Reverse Shell [(original)](https://github.com/gemini-security/Bypass-Windows-Defender-with-CPP-.DLL-Payload-File---Meterpreter-Reverse-Shell/blob/main/template.cpp)
> * **Meterpreter:** This is a type of payload within the Metasploit framework. Meterpreter stands for 'Meta-Interpreter' and is an advanced, dynamically extensible payload. It operates entirely in memory and provides extensive control over an exploited target machine, allowing for advanced functions such as uploading/downloading files, capturing screenshots, and controlling the system's webcam and microphone.

* Next

### Hide Shellcode

* The AES script allows you to hide the shell code of the demon payload

dll runs without setting off defender
![image](https://github.com/Duncanqwe/Capstone/assets/70866959/06c43518-32ea-43dc-82d6-751154c66e42)
