The libMinecraftPing API has 2 major purposes and 1 secondary purpose. The first major purpose is obtaining the JSON response produced by the server query that contains information such as MOTD, players online, server version, etc, and the second is obtaining the latency of the server from the user (ping). The API can either do just the server list ping query, or both the SLP query and ping request. This is because Notchian Minecraft servers require a SLP request before accepting a ping packet. \
The secondary purpose of the API is obtaining the "backend" hostname of a Minecraft server that is behind a DDOS mitigation service or other security service. These protected servers usually use SRV records that allow a "hidden" IP to be relayed back by the DNS server when an SLP request is made. For example, 2b2t.org and hypixel.net both use SRV records to allow the actual domain to be forwarded back as connect.2b2t.org and mc.hympixel.net, respectively. This can be done without requesting a SLP or latency ping request by the user simply for logging or any other reason the user has. 

# C++ Linking

## Creating a Ping Object and Initialize the Connection
To create a `Ping` object to contain the connection and response information of the server, use the constructor as follows: \
`Ping ping = Ping("my.server.com", 25565);` \
To create a copy of another Ping object, simply call the copy constructor: \
`Ping ping2 = Ping(ping);` \
This sets up the object with placeholder information. The connection and SLP request has not been performed yet. To perform a connection:
`int Ping::connectMC()` \
This places an SLP request that gathers the server JSON response and calculates the latency ping internally. It returns an integer value that is 0 when the server is offline/not found, and 1 when the server is online and responding to requests. The function returns -1 when an internal failure results in a connection failure, which can be checked by calling `pingError Ping::getError()`. 
## Obtain JSON Response and Latency
Obtaining the JSON response is by processing the `char*` from: \
`char* Ping::getResponse()` \
This returns a c-string that contains the JSON response of the SLP request, and `nullptr` if the connection was not successful, whether it was from an internal failure or from the remote Minecraft server being offline. \
Calculating the ping of the server is internally completed with `connectMC()`, so to obtain the latency of the server is done simply by calling:
`long Ping::getPing()` \
This function returns the latency of the server in milliseconds and -1 when an internal failure occurs, however latency calculation errors are typically soft errors as an SPL request had to be previously called and succeeded for a ping latency calculation to be internally called.
## Error Handling
There are 2 functions that return information to the user about any errors produced by the API: \
`pingError Ping::getError()`
`DNS_ERROR Ping::getDNSerror()`
The first function returns an enum that refers to the error code produced by the internal socket connection attempt. The second function returns the enum that refers to the DNS error codes produced by the requesting the SRV record from the DNS server. \
The error codes for `getError()` are as follows: 

`OK`                            No error was found \
`SOCKET_INITIALIZATION_FAILURE` Reserved \
`SOCKET_OPEN_FAILURE`           Failed to open socket \
`RECEIVE_FAILURE`               Failed to receive incoming data on socket \
`MALFORMED_VARINT_PACKET`       Incoming packet contained a bad VarInt value \
`INITIALIZATION_FAILURE`        Failed to initialize the Windows Socket API (Windows only) \
`SEND_FAILURE`                  Failed to transmit data through socket \
`CONNECT_FAILURE`               Failed to connect to server through socket \
`PING_FAILURE`                  Failed to receive and process Pong packet (soft error) \
`SRV_FAILURE`                   Failed to request SRV record from DNS server \
`BAD_DOMAIN`                    A bad domain/host URL was provided to connect to

The error codes for `getDNSerror()` comply with the universal 4-bit DNS R-codes produced by DNS servers as standard, plus 3 extra error codes for errors pertaining to the internal socket processing of the request with the DNS server. Each enum has a value appended to it as listed below: 

`NOERROR_STATUS` **0**   No error was found \
`FORMERR_STATUS`  **1**   Request format error \
`SERVFAIL_STATUS` **2**   The DNS server failed to complete request \
`NXDOMAIN_STATUS` **3**   Domain does not exist \
`NOTIMP_STATUS` **4**     Function is not implemented \
`REFUSED_STATUS` **5**    DNS server refused to complete request \
`YXDOMAIN_STATUS` **6**   Domain that shouldn't exist, does \
`XRRSET_STATUS` **7**     RRset that shouldn't exist, does \
`NOTAUTH_STATUS` **8**    Server is not authorized to process in this zone \
`NOTZONE_STATUS` **9**    Domain is not in this zone \
_Values 9 through 15 are reserved_ \
`SEND_REQUEST_FAILURE` **16**  API could not send request (DNS server was not contacted) \
`RECV_REQUEST_FAILURE` **17**  API could not receive reply (DNS server couldn't transmit back) \
`WSA_INITIALIZE_FAILURE` **18** API could not initialize the Windows Socket API (Windows only)(DNS server was not contacted) \
`INVALID_DOMAIN` **19** An invalid domain was provided to look up \
_Source: https://support.umbrella.com/hc/en-us/articles/232254248-Common-DNS-return-codes-for-any-DNS-service-and-Umbrella-_

## Secondary Purpose: SRV Record lookups
Should the user need to, the function `Ping::SRV_Lookup(char* url, struct DNS_Response* dnsr)` can return the "backend" domain information of the Minecraft server that is provided in an SRV request, through the struct pointer `dnsr`: \
``DNS_Response dnsr; 
p.SRV_Lookup("my.server.org", &dnsr); 
printf("Server: %s", dnsr.url);`` \
As of Version 1.0, a pre-existing Ping object must be used to call `SRV_Lookup()`, but the call does not change any internal values of the Ping object. \
`DNS_Response` is a struct that contains 3 children: `char* url`, `DNS_ERROR dns_error`, `unsigned short port`. `url` is the "backend" domain received by the SRV record, `dns_error` is the error code produced by the DNS server, and `port` is the relayed port of the backend server. 90% of the time the backend port is the same number as the frontend port ie 25565, but in the case the port needs to be redirected, this struct relays this information. 

# C Linking
Compatibility for C is provided in the library through de-mangled named functions located in main_c.cpp . The functions provided in the C-compatibility layer call the backend C++ functions and provide the frontend of the API for the userspace. 

## Creating Ping structure and Initialize a connection
To create a ping structure, create one through the function:  
`Ping* pingObj =  createPing(const char* address, int p);`  
To create a copy of a ping structure, simply call the function: \
`Ping* copyPing = createPing(ping);` \
To free the memory used by the ping structure: \
`destroyPing(&ping);` 

The constructors set up the structure to contain all the needed properties to begin applying connections and queries. The actual connection and SPL request has not yet been performed. To do so, use the function: \
`int reply = ping_connectMC(&ping);` \
This performs the SLP request and gathers the server reply from the server as well as the latency ping duration internally. Like in it's C++ counterparts, this function returns the same status values. \
Should an error occur, use the function:
`enum pingError error = ping_getError(&ping);` 

## Obtain JSON Response and Latency
The JSON response will be contained in a char pointer returned from: \
`const char* json = ping_getResponse(&ping);` \
And the latency is returned from: \
`long lat = ping_getPing(&ping);` \
The latency function returns the ping value in milliseconds and -1 on an error, although those are typically soft errors and can happen on a server reset or other random network occurrence and can usually be ignored on rare occurrences. 
## Error handling 
There are 2 functions that return error information to the user: 
`enum pingError pError = ping_getError(&ping);` \
`enum DNS_ERROR dnse = ping_getDNSerror(&ping);` 

`ping_getError()` returns information about any socket processing errors that occur and `ping_getDNSerror()` returns information about any errors occured while attempting to perform SRV and A name requests to the DNS cache. \
Error codes that are returned are completely equivalent to the C++ layer. 

## Secondary Purpose: SRV Record lookups
Should the user need to, the function ` void ping_SRV_Lookup(char* domain, struct DNS_Response* dnsr);` will return information about the backend domain the minecraft server's SRV record points to, through the referenced DNS_Response struct. \
DNS_Response is a struct that contains 3 children: char url[], DNS_ERROR dns_error, unsigned short port. url is the "backend" domain received by the SRV record, dns_error is the error code produced by the DNS server, and port is the relayed port of the backend server. 90% of the time the backend port is the same number as the frontend port ie 25565, but in the case the port needs to be redirected, this struct relays this information. 

### Supplementary Information
There are supplementary values and defines that aren't necessarily important nor likely to be used, but are necessarily important to be aware of their existence: \
* ~~`minecraft_socket` is a type definition that defines the socket variable: `typedef signed int minecraft_socket;`~~
* `TIMEOUT` is a definition that defines a connection to timeout after 5 seconds: `#define TIMEOUT 5`
* `ID` is a definition for the packet ID (0x00) of an SLP request: `#define ID 0x00`
* `VERSION` is the definition of the requesting client Minecraft version of the API, defined as -1 in VarInt notation, which is interpreted as "undefined" by Notchian servers: `#define VERSION -1 `
* `NEXT_STATE` is a definition in VarInt that when appended to the end of an SLP request lets Notchian servers know the client is asking for status (1): `#define NEXT_STATE 1`
* `BUFFER_SIZE` definition of the default buffer size when receiving and sending data to the sockets: `#define BUFFER_SIZE 1024`
* `HANDSHAKE_MAX_SIZE` is the maximum size of a handshake packet
* `DOMAIN_MAX_SIZE` is the maximum length of a domain of a minecraft server (my.server.com)
* If the version of C++ used does not define `nullptr`, then it is defined in accordance to it's definition in C++11