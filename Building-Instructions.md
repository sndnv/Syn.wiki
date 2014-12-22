### Introduction:
Instructions for building the server and client from source files.

### Description:
//TODO

#### Server
##### Windows

Required compiler & linker options:
* -D_WIN32_WINNT=0x0501 (required for networking)
* -DWINVER=0x0501 (required for networking)
* -static-libgcc 
* -static-libstdc++ 
* -std=c++11
* including all dependency files and libraries

For more info about the two -D options, see [this msdn article](http://msdn.microsoft.com/en-us/library/windows/desktop/aa383745%28v=vs.85%29.aspx).

###### Examples
Compiling [Connection](https://github.com/sndnv/Syn/wiki/Connection):<br>
`g++ -D_WIN32_WINNT=0x0501 -DWINVER=0x0501 -static-libgcc -static-libstdc++ -c -g -Wall -Iexternal -std=c++11 "build/NetworkManagement/Connections/Connection.o.d" -o build/NetworkManagement/Connections/Connection.o src/NetworkManagement/Connections/Connection.cpp`

Linking [Connection](https://github.com/sndnv/Syn/wiki/Connection) & _main_:<br>
`g++ -D_WIN32_WINNT=0x0501 -DWINVER=0x0501 -static-libgcc -static-libstdc++ -o dist/sync_server build/NetworkManagement/Connections/Connection.o build/main.o -Lexternal/boost_lib -Lexternal/cryptopp_lib -lboost_thread-mgw48-mt-1_55 -lboost_system-mgw48-mt-1_55 -lboost_regex-mgw48-mt-1_55 -lws2_32 -lwsock32 -lcryptopp -lboost_filesystem-mgw48-mt-1_55`

##### Linux
//TODO

### Client

##### Windows
//TODO

##### Windows Phone
//TODO

##### Linux
//TODO

##### Android
//TODO