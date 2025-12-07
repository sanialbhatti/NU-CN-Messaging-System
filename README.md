Overview

This project implements a distributed communication system using:

TCP for login and routed messages

UDP for heartbeats and broadcast announcements

C/C++ socket programming

Cisco Packet Tracer WAN topology

The central server runs in Ubuntu and multiple campus clients connect from different networks.I used std::thread on both server and client.

Server Threads

1 thread accepts TCP connections

1 thread per connected client

1 thread listens for UDP heartbeats

1 admin thread sends UDP broadcasts

Shared structures (like client lists) use std::mutex to avoid data races.

Client Threads

1 thread reads TCP messages

1 thread sends UDP heartbeat every 10 seconds

1 thread listens for UDP broadcasts
