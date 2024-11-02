# ABI Network


The Application Binary Interface (ABI) is a fundamental concept in computing that relates to how applications (or programs) interact at the binary level with the operating system, libraries, or other applications. A network ABI (Network ABI) refers to the conventions and specifications that define how applications interact with network protocols at the binary level.


A network ABI is essential for network protocols, especially in environments such as online gaming or distributed systems. It ensures that each party understands the messages exactly as intended, regardless of platform. Without a standardized network ABI, each component could misinterpret data, causing errors or incompatibilities.

In summary, the network ABI is a crucial convention for any application or system that depends on reliable and consistent binary interactions over a network.


***

ABINetwork is a network interface for managing communication between the server and clients in the R-Type project. It provides tools to manage connection information, data packets, and the organization of rooms and users. The ABI allows developers to manage client connections, transmit session information and set up entities in-game.


#### Table of contents

1. Namespace structure

    1.     Namespace structure
    2.     Functions of Package Management
    3.     User Management and Authentication
    4.     Room and Communication Management
    5.     Package Formats and Dependencies

***

## Namespace structure

The ABINetwork namespace centralizes network functions, and each function manages a specific aspect of client-server communication:

    *createServer: Initializes a network unit that acts as a server, allowing connections and the creation of game rooms.
    *createClient: Initializes a network unit that acts as client, allowing to receive information from the server and update the graph 