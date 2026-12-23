<h1 align="center"> 📡 Minitalk </h1>
<p align="center"> Inter_process Communication Using UNIX Signals (SIGUSR1 and SIGUSR2)</p>

<h2>Overview</h2>

**minitalk** is a 42 School project focused on inter-process communication using UNIX signals.

The goal is to create a communication system between a client and a server, allowing the client to send a message to the server using only SIGUSR1 and SIGUSR2.

This project explores bitwise operations, signal handling, processes communication and low-level programming in C.

-------------------------------------------------------

<h2>🎯 Project Objectives</h2>

* Establish communication between two independent processes.
* Transmit text. messages using UNIx signals.
* Encode characters into binary representation.
* Decode received signals into readable text.
* Handle message length and transmission flow.

-------------------------------------------------------

<h2>⚙️ Technologies</h2>

- Language: C
- Operating System: UNIX / Linux
- Signals: (`SIGUSR1`, `SIGUSR2`)
- System Calls: `signal`, `kill`, `getpid`

-------------------------------------------------------

<h2> 🔍 Communication Protocol </h2>

The client converts the message into binary data and sends it to the server one bit at a time.

Each signal represents a binary value:

| Signal       | Binary Value |
|--------------|--------------|
| SIGUSR1      | 1            |
| SIGUSR2      | 0            |

The transmission follows a two_stage protocol:

1. Message Length
   * The client sends the message length in bits.
   * The server reconstructs the length from the received signals.
   * Once the length is complete, the server switches to message reception.
2. Message Content
   * The client sends each character as a sequence of bits.
   * The server reconstructs the character from the incoming signals.
   * Once the complete message is received, the server prints it to the terminal.

--------------------------------------------------------

<h2>🧭 Project Architecture</h2> 

<h3>📨 Client</h3>
The client is responsible for encoding and transmitting the message.

| Function       | Description                                                                          |
|----------------|--------------------------------------------------------------------------------------|
| `main`         | Validates the arguments, retrieves the server PID and starts the transmission.       |
| `send_size`    | Sends the message length as a sequence of bits using UNIX signals.                   |
| `send_message` | Converts each character into binary representation and sends its bits to the server. |

<h3>🖥️ Server</h3>

| Function          | Description                                                                                      |
|-------------------|--------------------------------------------------------------------------------------------------|
| `main`            | Displays the server PID and configures the signal handlers.                                      |
| `handler_signal`  | Receives the message length and switches the reception handler once the size is complete.        |
| `handler_message` | Reconstructs characters from received bits and prints the message once transmission is complete. |

--------------------------------------------------------

<h2>🔑 Key Concepts</h2>
<h3>UNIX Signals</h3>
SIGUSR1 and SIGUSR2 are user-defined signals used to transmit binary information between processes.

<h3>Process ID (PID)</h3>
A PID uniquely identifies a running process. The client uses the server's PID to. know where to send the signals.

<h3>kill</h3>

Despite its name, `kill` is used to send signals to a process identified by its PID. In this project, it transmits the individual bits of the message.

<h3>signal</h3>
Defines a signal handler that is executed when the process receives a specific signal.

<h3>Bitwise Operations</h3>
Characters are encoded Ito binary representation and transmitted bit by bit.

The server uses bitwise logic to rebuild each character from the received signals.

-----------------------------------------------------

<h2>🔄 Program Workflow</h2>

1. The server starts and displays its PID.
2. The client receives the server PID and the message as arguments.
3. The client sends the message length.
4. The server reconstructs the length and prepares to receive the message.
5. The client encodes each character into bits and sends them as signals.
6. The server reconstructs the character from the received bits.
7. Once the message is complete, the server prints it to the terminal.

-------------------------------------------------------

<h2> 🛠️ Skills Developed </h2>

* UNIX signal handling
* Inter-process communication
* Bitwise operations and binary encoding
* Process management and PID handling
* Low-level programming in C
* Data transmutation and protocol design
* Input validation and error handling

<h2>💡 Key Takeaways</h2>

The `minitalk` project demonstrates how UNIX signals can be used to build
a single communication proTOcol between independent processes.

It combines binary encoded, signal handling and process management to transmit information using a minimal set of system-level mechanisms.
