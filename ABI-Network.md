The Application Binary Interface (ABI) is a fundamental concept in computing that relates to how applications (or programs) interact at the binary level with the operating system, libraries, or other applications. A network ABI (Network ABI) refers to the conventions and specifications that define how applications interact with network protocols at the binary level.


A network ABI is essential for network protocols, especially in environments such as online gaming or distributed systems. It ensures that each party understands the messages exactly as intended, regardless of platform. Without a standardized network ABI, each component could misinterpret data, causing errors or incompatibilities.

In summary, the network ABI is a crucial convention for any application or system that depends on reliable and consistent binary interactions over a network.


***

ABINetwork is a network interface for managing communication between the server and clients in the R-Type project. It provides tools to manage connection information, data packets, and the organization of rooms and users. The ABI allows developers to manage client connections, transmit session information and set up entities in-game.

Table des Matières

    [Structure du Namespace](https://github.com/FppEpitech/R-Type/wiki/ABI-Network/_edit#structure-du-namespace)
    [Fonctions de Gestion de Paquets](https://github.com/FppEpitech/R-Type/wiki/ABI-Network/_edit#fonctions-de-gestion-de-paquets)
    [Gestion des Utilisateurs et Authentification](https://github.com/FppEpitech/R-Type/wiki/ABI-Network/_edit#gestion-des-utilisateurs-et-authentification)
    [Gestion des Salles et de la Communication](https://github.com/FppEpitech/R-Type/wiki/ABI-Network/_edit#gestion-des-salles-et-de-la-communication)
    [Formats de Paquets et Dépendances](https://github.com/FppEpitech/R-Type/wiki/ABI-Network/_edit#formats-de-paquets-et-d%C3%A9pendances)

***

Namespace structure

The ABINetwork namespace centralizes network functions, and each function manages a specific aspect of client-server communication:

    *createServer: Initializes a network unit that acts as a server, allowing connections and the creation of game rooms.
    *createClient: Initializes a network unit that acts as client, allowing to receive information from the server and update the graph 