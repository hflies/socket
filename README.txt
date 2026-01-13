TCP CLIENT–SERVER BANDWIDTH AND LATENCY TEST TOOL (PYTHON)

OVERVIEW
This project implements a simple TCP client–server application in Python designed to measure basic network performance metrics such as bandwidth and latency. It uses raw socket communication to send large data blocks from a client to a server and calculates transmission time and throughput.

The solution is lightweight, easy to run, and useful for quick network testing, experimentation, and educational purposes.

OBJECTIVE

Measure point-to-point TCP bandwidth

Estimate network latency (ping approximation)

Test data transmission performance between two hosts

Provide a simple and extensible socket-based test framework

ARCHITECTURE

The project is composed of two independent scripts:

Server

Listens on a configurable TCP port

Accepts incoming client connections

Receives data until the client closes the connection

Client

Connects to the server via TCP

Sends fixed-size data blocks multiple times

Measures transmission time and calculates bandwidth

TECHNOLOGY STACK

Python 3

TCP sockets (socket library)

Blocking I/O model

Client–server architecture

PROJECT STRUCTURE

server.py
client.py
README.txt

HOW IT WORKS

Server side

Opens a TCP socket on the specified port

Waits for incoming client connections

Receives data in large buffers

Closes the connection once transmission ends

Client side

Creates a TCP socket

Connects to the server IP and port

Sends large data buffers repeatedly

Measures send and receive timestamps

Calculates latency and bandwidth

CONFIGURATION

Server

Port: configurable (default 5002)

Client

Server IP address

Server port

Buffer size

Number of transmissions

Example parameters inside the scripts:

BUFSIZE = 1024000
count = 100
port = 5002

OUTPUT METRICS

The client prints the following metrics:

Estimated latency (ping)

Total transmission time

Calculated bandwidth in Mb/sec

Example output:

ping: 0.0123
Time: 0.845
Bandwidth: 968.45 Mb/sec

USE CASES

Network performance testing

Bandwidth benchmarking in local or remote networks

Socket programming demonstrations

Educational labs for networking fundamentals

LIMITATIONS

Blocking socket implementation

No error recovery or retries

No encryption or authentication

Single connection at a time

Not intended for production-grade benchmarking

DISCLAIMER

This tool is intended for testing, experimentation, and educational use only. Results may vary depending on system load, network conditions, and operating system behavior.

AUTHOR

Developed by a Data Scientist and Engineer with experience in networking, Python automation, and performance analysis.