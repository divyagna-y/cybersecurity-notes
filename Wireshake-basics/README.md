# Wireshark Basics: TCP Handshake and HTTP vs HTTPS

## Aim
To see how a TCP connection is set up, and compare what is visible in HTTP and HTTPS traffic.

## Tools
- Wireshark
- Windows Command Prompt (`curl`)
- My own laptop and Wi-Fi

## Steps
1. Started a capture on the Wi-Fi interface.
2. Ran `curl http://neverssl.com` in Command Prompt.
3. Stopped the capture.
4. Used the `http` filter and opened **Follow > TCP Stream** on the GET request.
5. In another capture, used `tcp.flags.syn == 1` to find handshakes, then `tcp.port == <port>` to view one connection.

## What I saw

### TCP three-way handshake (an HTTPS connection, port 443)
| Packet | Direction | Flag |
|---|---|---|
| 126 | Laptop to server | SYN |
| 413 | Server to laptop | SYN, ACK |
| 414 | Laptop to server | ACK |

This connection was Windows contacting Microsoft in the background.

![TCP handshake](handshake.png)

### HTTP (port 80)
I could read the request (`GET / HTTP/1.1`), the reply (`200 OK`) and the page code in plain text.

![HTTP stream](http-stream.png)

### HTTPS (port 443)
After the TCP handshake came the TLS messages (Client Hello, Server Hello), then encrypted "Application Data" that I could not read.

## What I learned
- TCP connects using SYN, SYN-ACK and ACK.
- HTTP can be read by anyone who captures the traffic.
- HTTPS encrypts the content.

*All captures were made on my own device.*
