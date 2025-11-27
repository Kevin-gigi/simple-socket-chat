# simple-socket-chat

This is a small C++17 project I built to learn basic TCP socket communication on Linux.  
It has two programs:

- `server` → waits for a client and echoes back anything it receives  
- `client` → connects to the server and sends text messages  

The purpose of the project is to practice:
- modern C++17 basics  
- RAII (simple resource management)  
- sockets (TCP/IP)  
- building with CMake  

## How to build

```bash
mkdir build
cd build
cmake ..
cmake --build .
