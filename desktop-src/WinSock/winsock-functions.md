---
description: The following list provides concise descriptions of each Winsock function. For additional information on any function, click the function name.
ms.assetid: edafb5f9-09fe-4f8e-9651-4002b6f622f4
title: Winsock functions
ms.topic: reference
ms.date: 10/01/2019
---

# Winsock functions

The following list provides concise descriptions of each Winsock function. For additional information on any function, click the function name.

| Function | Description |
|-|-|
| [**:::no-loc text="accept":::**](/windows/win32/api/Winsock2/nf-winsock2-accept) | Permits an incoming connection attempt on a socket. |
| [**:::no-loc text="AcceptEx":::**](/windows/win32/api/mswsock/nf-mswsock-acceptex) | Accepts a new connection, returns the local and remote address, and receives the first block of data sent by the client application. |
| [**:::no-loc text="bind":::**](/windows/win32/api/winsock/nf-winsock-bind) | Associates a local address with a socket. |
| [**:::no-loc text="closesocket":::**](/windows/win32/api/winsock/nf-winsock-closesocket) | Closes an existing socket. |
| [**:::no-loc text="connect":::**](/windows/win32/api/Winsock2/nf-winsock2-connect) | Establishes a connection to a specified socket. |
| [**:::no-loc text="ConnectEx":::**](/windows/win32/api/Mswsock/nc-mswsock-lpfn_connectex) | Establishes a connection to a specified socket, and optionally sends data once the connection is established. Only supported on connection-oriented sockets. |
| [**:::no-loc text="DisconnectEx":::**](/previous-versions/windows/desktop/legacy/ms737757(v=vs.85)) | Closes a connection on a socket, and allows the socket handle to be reused. |
| [**:::no-loc text="EnumProtocols":::**](/windows/win32/api/Nspapi/nf-nspapi-enumprotocolsa) | Retrieves information about a specified set of network protocols that are active on a local host. |
| [**:::no-loc text="freeaddrinfo":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-freeaddrinfo) | Frees address information that the [**:::no-loc text="getaddrinfo":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-getaddrinfo) function dynamically allocates in [**:::no-loc text="addrinfo":::**](/windows/win32/api/ws2def/ns-ws2def-addrinfoa) structures. |
| [**:::no-loc text="FreeAddrInfoEx":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-freeaddrinfoex) | Frees address information that the [**:::no-loc text="GetAddrInfoEx":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-getaddrinfoexa) function dynamically allocates in [**:::no-loc text="addrinfoex":::**](/windows/win32/api/Ws2def/ns-ws2def-addrinfoexw) structures. |
| [**:::no-loc text="FreeAddrInfoW":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-freeaddrinfow) | Frees address information that the [**:::no-loc text="GetAddrInfoW":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-getaddrinfow) function dynamically allocates in [**:::no-loc text="addrinfoW":::**](/windows/win32/api/Ws2def/ns-ws2def-addrinfow) structures. |
| [**:::no-loc text="gai\_strerror":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-gai_strerrora) | Assists in printing error messages based on the EAI\_\* errors returned by the [**:::no-loc text="getaddrinfo":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-getaddrinfo) function. |
| [**:::no-loc text="GetAcceptExSockaddrs":::**](/windows/win32/api/mswsock/nf-mswsock-getacceptexsockaddrs) | Parses the data obtained from a call to the [**:::no-loc text="AcceptEx":::**](/windows/win32/api/mswsock/nf-mswsock-acceptex) function. |
| [**:::no-loc text="GetAddressByName":::**](/windows/win32/api/Nspapi/nf-nspapi-getaddressbynamea) | Queries a namespace, or a set of default namespaces, to retrieve network address information for a specified network service. This process is known as service name resolution. A network service can also use the function to obtain local address information that it can use with the [**:::no-loc text="bind":::**](/windows/win32/api/winsock/nf-winsock-bind) function. |
| [**:::no-loc text="getaddrinfo":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-getaddrinfo) | Provides protocol-independent translation from an ANSI host name to an address. |
| [**:::no-loc text="GetAddrInfoEx":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-getaddrinfoexa) | Provides protocol-independent name resolution with additional parameters to qualify which name space providers should handle the request. |
| [**:::no-loc text="GetAddrInfoExCancel":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-getaddrinfoexcancel) | Cancels an asynchronous operation by the [**:::no-loc text="GetAddrInfoEx":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-getaddrinfoexa) function. |
| [**:::no-loc text="GetAddrInfoExOverlappedResult":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-getaddrinfoexoverlappedresult) | Gets the return code for an **:::no-loc text="OVERLAPPED":::** structure used by an asynchronous operation for the [**:::no-loc text="GetAddrInfoEx":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-getaddrinfoexa) function. |
| [**:::no-loc text="GetAddrInfoW":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-getaddrinfow) | Provides protocol-independent translation from a Unicode host name to an address. |
| [**:::no-loc text="gethostbyaddr":::**](/windows/win32/api/wsipv6ok/nf-wsipv6ok-gethostbyaddr) | Retrieves the host information corresponding to a network address. |
| [**:::no-loc text="gethostbyname":::**](/windows/win32/api/wsipv6ok/nf-wsipv6ok-gethostbyname) | Retrieves host information corresponding to a host name from a host database. Deprecated: use [**:::no-loc text="getaddrinfo":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-getaddrinfo) instead. |
| [**:::no-loc text="gethostname":::**](/windows/win32/api/winsock/nf-winsock-gethostname) | Retrieves the standard host name for the local computer. |
| [**:::no-loc text="GetHostNameW":::**](/windows/win32/api/Winsock2/nf-winsock2-gethostnamew) | Retrieves the standard host name for the local computer as a Unicode string. |
| [**:::no-loc text="getipv4sourcefilter":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-getipv4sourcefilter) | Retrieves the multicast filter state for an IPv4 socket. |
| [**:::no-loc text="GetNameByType":::**](/windows/win32/api/Nspapi/nf-nspapi-getnamebytypea) | Retrieves the name of a network service for the specified service type. |
| [**:::no-loc text="getnameinfo":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-getnameinfo) | Provides name resolution from an IPv4 or IPv6 address to an ANSI host name and from a port number to the ANSI service name. |
| [**:::no-loc text="GetNameInfoW":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-getnameinfow) | Provides name resolution from an IPv4 or IPv6 address to a Unicode host name and from a port number to the Unicode service name. |
| [**:::no-loc text="getpeername":::**](/windows/win32/api/winsock/nf-winsock-getpeername) | Retrieves the address of the peer to which a socket is connected. |
| [**:::no-loc text="getprotobyname":::**](/windows/win32/api/winsock/nf-winsock-getprotobyname) | Retrieves the protocol information corresponding to a protocol name. |
| [**:::no-loc text="getprotobynumber":::**](/windows/win32/api/winsock/nf-winsock-getprotobynumber) | Retrieves protocol information corresponding to a protocol number. |
| [**:::no-loc text="getservbyname":::**](/windows/win32/api/winsock/nf-winsock-getservbyname) | Retrieves service information corresponding to a service name and protocol. |
| [**:::no-loc text="getservbyport":::**](/windows/win32/api/winsock/nf-winsock-getservbyport) | Retrieves service information corresponding to a port and protocol. |
| [**:::no-loc text="GetService":::**](/windows/win32/api/Nspapi/nf-nspapi-getservicea) | Retrieves information about a network service in the context of a set of default namespaces or a specified namespace. |
| [**:::no-loc text="getsockname":::**](/windows/win32/api/winsock/nf-winsock-getsockname) | Retrieves the local name for a socket. |
| [**:::no-loc text="getsockopt":::**](/windows/win32/api/winsock/nf-winsock-getsockopt) | Retrieves a socket option. |
| [**:::no-loc text="getsourcefilter":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-getsourcefilter) | Retrieves the multicast filter state for an IPv4 or IPv6 socket. |
| [**:::no-loc text="GetTypeByName":::**](/windows/win32/api/Nspapi/nf-nspapi-gettypebynamea) | Retrieves a service type GUID for a network service specified by name. |
| [**:::no-loc text="htond":::**](/windows/win32/api/Winsock2/nf-winsock2-htond) | Converts a **:::no-loc text="double":::** from host to TCP/IP network byte order (which is big-endian). |
| [**:::no-loc text="htonf":::**](/windows/win32/api/Winsock2/nf-winsock2-htonf) | Converts a **:::no-loc text="float":::** from host to TCP/IP network byte order (which is big-endian). |
| [**:::no-loc text="htonl":::**](/windows/win32/api/winsock/nf-winsock-htonl) | Converts a **:::no-loc text="u\_long":::** from host to TCP/IP network byte order (which is big-endian). |
| [**:::no-loc text="htonll":::**](/windows/win32/api/Winsock2/nf-winsock2-htonll) | Converts an **:::no-loc text="unsigned \_\_int64":::** from host to TCP/IP network byte order (which is big-endian). |
| [**:::no-loc text="htons":::**](/windows/win32/api/winsock/nf-winsock-htons) | Converts a **:::no-loc text="u\_short":::** from host to TCP/IP network byte order (which is big-endian). |
| [**:::no-loc text="inet\_addr":::**](/windows/win32/api/winsock2/nf-winsock2-inet_addr) | Converts a string containing an (Ipv4) Internet Protocol dotted address into a proper address for the [**:::no-loc text="in\_addr":::**](/windows/win32/api/winsock2/ns-winsock2-in_addr) structure. |
| [**:::no-loc text="inet\_ntoa":::**](/windows/win32/api/winsock2/nf-winsock2-inet_ntoa) | Converts an (IPv4) Internet network address into a string in Internet standard dotted format. |
| [**:::no-loc text="InetNtop":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-inetntopw) | converts an IPv4 or IPv6 Internet network address into a string in Internet standard format. The ANSI version of this function is [**:::no-loc text="inet\_ntop":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-inetntopw). |
| [**:::no-loc text="InetPton":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-inetptonw) | Converts an IPv4 or IPv6 Internet network address in its standard text presentation form into its numeric binary form. The ANSI version of this function is [**:::no-loc text="inet\_pton":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-inetptonw). |
| [**:::no-loc text="ioctlsocket":::**](/windows/win32/api/winsock/nf-winsock-ioctlsocket) | Controls the I/O mode of a socket. |
| [**:::no-loc text="listen":::**](/windows/win32/api/Winsock2/nf-winsock2-listen) | Places a socket a state where it is listening for an incoming connection. |
| [**:::no-loc text="ntohd":::**](/windows/win32/api/Winsock2/nf-winsock2-ntohd) | Converts an **:::no-loc text="unsigned \_\_int64":::** from TCP/IP network order to host byte order (which is little-endian on Intel processors) and returns a **:::no-loc text="double":::**. |
| [**:::no-loc text="ntohf":::**](/windows/win32/api/Winsock2/nf-winsock2-ntohf) | Converts an **:::no-loc text="unsigned \_\_int32":::** from TCP/IP network order to host byte order (which is little-endian on Intel processors) and returns a **:::no-loc text="float":::**. |
| [**:::no-loc text="ntohl":::**](/windows/win32/api/winsock/nf-winsock-ntohl) | Converts a u\_long from TCP/IP network order to host byte order (which is little-endian on Intel processors). |
| [**:::no-loc text="ntohll":::**](/windows/win32/api/Winsock2/nf-winsock2-ntohll) | Converts an **:::no-loc text="unsigned \_\_int64":::** from TCP/IP network order to host byte order (which is little-endian on Intel processors). |
| [**:::no-loc text="ntohs":::**](/windows/win32/api/winsock/nf-winsock-ntohs) | Converts a u\_short from TCP/IP network byte order to host byte order (which is little-endian on Intel processors). |
| [**:::no-loc text="recv":::**](/windows/win32/api/winsock/nf-winsock-recv) | Receives data from a connected or bound socket. |
| [**:::no-loc text="recvfrom":::**](/windows/win32/api/winsock/nf-winsock-recvfrom) | Receives a datagram and stores the source address. |
| [**:::no-loc text="RIOCloseCompletionQueue":::**](/previous-versions/windows/desktop/legacy/hh448837(v=vs.85)) | Closes an existing completion queue used for I/O completion notification by send and receive requests with the Winsock registered I/O extensions. |
| [**:::no-loc text="RIOCreateCompletionQueue":::**](/windows/win32/api/mswsock/nc-mswsock-lpfn_riodequeuecompletion) | Creates an I/O completion queue of a specific size for use with the Winsock registered I/O extensions. |
| [**:::no-loc text="RIOCreateRequestQueue":::**](/windows/win32/api/mswsock/nc-mswsock-lpfn_riocreaterequestqueue) | Creates a registered I/O socket descriptor using a specified socket and I/O completion queues for use with the Winsock registered I/O extensions. |
| [**:::no-loc text="RIODequeueCompletion":::**](/windows/win32/api/mswsock/nc-mswsock-lpfn_riodequeuecompletion) | Removes entries from an I/O completion queue for use with the Winsock registered I/O extensions. |
| [**:::no-loc text="RIODeregisterBuffer":::**](/windows/win32/api/mswsock/nc-mswsock-lpfn_rioderegisterbuffer) | Deregisters a registered buffer used with the Winsock registered I/O extensions. |
| [**:::no-loc text="RIONotify":::**](/windows/win32/api/mswsock/nc-mswsock-lpfn_rionotify) | Registers the method to use for notification behavior with an I/O completion queue for use with the Winsock registered I/O extensions. |
| [**:::no-loc text="RIOReceive":::**](/windows/win32/api/mswsock/nc-mswsock-lpfn_rioreceive) | Receives network data on a connected registered I/O TCP socket or a bound registered I/O UDP socket for use with the Winsock registered I/O extensions. |
| [**:::no-loc text="RIOReceiveEx":::**](/windows/win32/api/mswsock/nc-mswsock-lpfn_rioreceiveex) | Receives network data on a connected registered I/O TCP socket or a bound registered I/O UDP socket with additional options for use with the Winsock registered I/O extensions. |
| [**:::no-loc text="RIORegisterBuffer":::**](/previous-versions/windows/desktop/legacy/hh437199(v=vs.85)) | Registers a [**:::no-loc text="RIO\_BUFFERID":::**](rio-bufferid.md), a registered buffer descriptor, with a specified buffer for use with the Winsock registered I/O extensions. |
| [**:::no-loc text="RIOResizeCompletionQueue":::**](/previous-versions/windows/desktop/legacy/hh437202(v=vs.85)) | Resizes an I/O completion queue to be either larger or smaller for use with the Winsock registered I/O extensions. |
| [**:::no-loc text="RIOResizeRequestQueue":::**](/previous-versions/windows/desktop/legacy/hh437204(v=vs.85)) | Resizes a request queue to be either larger or smaller for use with the Winsock registered I/O extensions. |
| [**:::no-loc text="RIOSend":::**](/windows/win32/api/mswsock/nc-mswsock-lpfn_riosend) | Sends network data on a connected registered I/O TCP socket or a bound registered I/O UDP socket for use with the Winsock registered I/O extensions. |
| [**:::no-loc text="RIOSendEx":::**](/previous-versions/windows/desktop/legacy/hh437216(v=vs.85)) | Sends network data on a connected registered I/O TCP socket or a bound registered I/O UDP socket with additional options for use with the Winsock registered I/O extensions. |
| [**:::no-loc text="select":::**](/windows/win32/api/Winsock2/nf-winsock2-select) | Determines the status of one or more sockets, waiting if necessary, to perform synchronous I/O. |
| [**:::no-loc text="send":::**](/windows/win32/api/Winsock2/nf-winsock2-send) | Sends data on a connected socket. |
| [**:::no-loc text="sendto":::**](/windows/win32/api/winsock/nf-winsock-sendto) | Sends data to a specific destination. |
| [**:::no-loc text="SetAddrInfoEx":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-setaddrinfoexa) | Registers a host and service name along with associated addresses with a specific namespace provider. |
| [**:::no-loc text="setipv4sourcefilter":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-setipv4sourcefilter) | Sets the multicast filter state for an IPv4 socket. |
| [**:::no-loc text="SetService":::**](/windows/win32/api/Nspapi/nf-nspapi-setservicea) | Registers or removes from the registry a network service within one or more namespaces. Can also add or remove a network service type within one or more namespaces. |
| [**:::no-loc text="SetSocketMediaStreamingMode":::**](/windows/win32/api/Socketapi/nf-socketapi-setsocketmediastreamingmode) | Indicates whether the network is to be used for transferring streaming media that requires quality of service. |
| [**:::no-loc text="setsockopt":::**](/windows/win32/api/winsock/nf-winsock-setsockopt) | Sets a socket option. |
| [**:::no-loc text="setsourcefilter":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-setsourcefilter) | Sets the multicast filter state for an IPv4 or IPv6 socket. |
| [**:::no-loc text="shutdown":::**](/windows/win32/api/winsock/nf-winsock-shutdown) | Disables sends or receives on a socket. |
| [**:::no-loc text="socket":::**](/windows/win32/api/Winsock2/nf-winsock2-socket) | Creates a socket that is bound to a specific service provider. |
| [**:::no-loc text="TransmitFile":::**](/windows/win32/api/mswsock/nf-mswsock-transmitfile) | Transmits file data over a connected socket handle. |
| [**:::no-loc text="TransmitPackets":::**](/windows/win32/api/Mswsock/nc-mswsock-lpfn_transmitpackets) | Transmits in-memory data or file data over a connected socket. |
| [**:::no-loc text="WSAAccept":::**](/windows/win32/api/Winsock2/nf-winsock2-wsaaccept) | Conditionally accepts a connection based on the return value of a condition function, provides quality of service flow specifications, and allows the transfer of connection data. |
| [**:::no-loc text="WSAAddressToString":::**](/windows/win32/api/Winsock2/nf-winsock2-wsaaddresstostringa) | Converts all components of a [**:::no-loc text="sockaddr":::**](sockaddr-2.md) structure into a human-readable string representation of the address. |
| [**:::no-loc text="WSAAsyncGetHostByAddr":::**](/windows/win32/api/winsock/nf-winsock-wsaasyncgethostbyaddr) | Asynchronously retrieves host information that corresponds to an address. |
| [**:::no-loc text="WSAAsyncGetHostByName":::**](/windows/win32/api/winsock/nf-winsock-wsaasyncgethostbyname) | Asynchronously retrieves host information that corresponds to a host name. |
| [**:::no-loc text="WSAAsyncGetProtoByName":::**](/windows/win32/api/winsock/nf-winsock-wsaasyncgetprotobyname) | Asynchronously retrieves protocol information that corresponds to a protocol name. |
| [**:::no-loc text="WSAAsyncGetProtoByNumber":::**](/windows/win32/api/winsock/nf-winsock-wsaasyncgetprotobynumber) | Asynchronously retrieves protocol information that corresponds to a protocol number. |
| [**:::no-loc text="WSAAsyncGetServByName":::**](/windows/win32/api/winsock/nf-winsock-wsaasyncgetservbyname) | Asynchronously retrieves service information that corresponds to a service name and port. |
| [**:::no-loc text="WSAAsyncGetServByPort":::**](/windows/win32/api/winsock/nf-winsock-wsaasyncgetservbyport) | Asynchronously retrieves service information that corresponds to a port and protocol. |
| [**:::no-loc text="WSAAsyncSelect":::**](/windows/win32/api/winsock/nf-winsock-wsaasyncselect) | Requests Windows message-based notification of network events for a socket. |
| [**:::no-loc text="WSACancelAsyncRequest":::**](/windows/win32/api/winsock/nf-winsock-wsacancelasyncrequest) | Cancels an incomplete asynchronous operation. |
| [**:::no-loc text="WSACleanup":::**](/windows/win32/api/winsock/nf-winsock-wsacleanup) | Terminates use of the Ws2\_32.DLL. |
| [**:::no-loc text="WSACloseEvent":::**](/windows/win32/api/Winsock2/nf-winsock2-wsacloseevent) | Closes an open event object handle. |
| [**:::no-loc text="WSAConnect":::**](/windows/win32/api/Winsock2/nf-winsock2-wsaconnect) | Establishes a connection to another socket application, exchanges connect data, and specifies needed quality of service based on the specified [**:::no-loc text="FLOWSPEC":::**](/windows/win32/api/qos/ns-qos-flowspec) structure. |
| [**:::no-loc text="WSAConnectByList":::**](/windows/win32/api/Winsock2/nf-winsock2-wsaconnectbylist) | Establishes a connection to one out of a collection of possible endpoints represented by a set of destination addresses (host names and ports). |
| [**:::no-loc text="WSAConnectByName":::**](/windows/win32/api/Winsock2/nf-winsock2-wsaconnectbynamea) | Establishes a connection to another socket application on a specified host and port |
| [**:::no-loc text="WSACreateEvent":::**](/windows/win32/api/Winsock2/nf-winsock2-wsacreateevent) | Creates a new event object. |
| [**:::no-loc text="WSADeleteSocketPeerTargetName":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-wsadeletesocketpeertargetname) | Removes the association between a peer target name and an IP address for a socket. |
| [**:::no-loc text="WSADuplicateSocket":::**](/windows/win32/api/Winsock2/nf-winsock2-wsaduplicatesocketa) | Returns a structure that can be used to create a new socket descriptor for a shared socket. |
| [**:::no-loc text="WSAEnumNameSpaceProviders":::**](/windows/win32/api/Winsock2/nf-winsock2-wsaenumnamespaceprovidersa) | Retrieves information about available namespaces. |
| [**:::no-loc text="WSAEnumNameSpaceProvidersEx":::**](/windows/win32/api/Winsock2/nf-winsock2-wsaenumnamespaceprovidersexa) | Retrieves information about available namespaces. |
| [**:::no-loc text="WSAEnumNetworkEvents":::**](/windows/win32/api/Winsock2/nf-winsock2-wsaenumnetworkevents) | Discovers occurrences of network events for the indicated socket, clear internal network event records, and reset event objects (optional). |
| [**:::no-loc text="WSAEnumProtocols":::**](/windows/win32/api/Winsock2/nf-winsock2-wsaenumprotocolsa) | Retrieves information about available transport protocols. |
| [**:::no-loc text="WSAEventSelect":::**](/windows/win32/api/Winsock2/nf-winsock2-wsaeventselect) | Specifies an event object to be associated with the specified set of FD\_XXX network events. |
| [**:::no-loc text="\_\_WSAFDIsSet":::**](/windows/win32/api/winsock/nf-winsock-__wsafdisset) | Specifies whether a socket is included in a set of socket descriptors. |
| [**:::no-loc text="WSAGetFailConnectOnIcmpError":::**](/windows/win32/api/ws2tcpip/nf-ws2tcpip-wsagetfailconnectonicmperror) | Queries the state of the [**:::no-loc text="TCP_FAIL_CONNECT_ON_ICMP_ERROR":::**](./ipproto-tcp-socket-options.md) socket option. |
| [**:::no-loc text="WSAGetIcmpErrorInfo":::**](/windows/win32/api/ws2tcpip/nf-ws2tcpip-wsageticmperrorinfo) | Queries the source address of an ICMP error received on a TCP socket during connection setup. |
| [**:::no-loc text="WSAGetIPUserMtu":::**](/windows/win32/api/ws2tcpip/nf-ws2tcpip-wsagetipusermtu) | Retrieves the user-defined IP layer MTU for a socket. |
| [**:::no-loc text="WSAGetLastError":::**](/windows/win32/api/winsock/nf-winsock-wsagetlasterror) | Returns the error status for the last operation that failed. |
| [**:::no-loc text="WSAGetOverlappedResult":::**](/windows/win32/api/Winsock2/nf-winsock2-wsagetoverlappedresult) | Retrieves the results of an overlapped operation on the specified socket. |
| [**:::no-loc text="WSAGetQOSByName":::**](/windows/win32/api/Winsock2/nf-winsock2-wsagetqosbyname) | Initializes a [**:::no-loc text="QOS":::**](/windows/win32/api/winsock2/ns-winsock2-qos) structure based on a named template, or it supplies a buffer to retrieve an enumeration of the available template names. |
| [**:::no-loc text="WSAGetServiceClassInfo":::**](/windows/win32/api/Winsock2/nf-winsock2-wsagetserviceclassinfoa) | Retrieves the class information (schema) pertaining to a specified service class from a specified namespace provider. |
| [**:::no-loc text="WSAGetServiceClassNameByClassId":::**](/windows/win32/api/Winsock2/nf-winsock2-wsagetserviceclassnamebyclassida) | Retrieves the name of the service associated with the specified type. |
| [**:::no-loc text="WSAGetUdpRecvMaxCoalescedSize":::**](/windows/win32/api/ws2tcpip/nf-ws2tcpip-wsagetudprecvmaxcoalescedsize) | Retrieves the maximum size of a received, coalesced message for a UDP socket. |
| [**:::no-loc text="WSAGetUdpSendMessageSize":::**](/windows/win32/api/ws2tcpip/nf-ws2tcpip-wsagetudpsendmessagesize) | Retrieves the segmentation message size for a UDP socket. |
| [**:::no-loc text="WSAHtonl":::**](/windows/win32/api/Winsock2/nf-winsock2-wsahtonl) | Converts a u\_long from host byte order to network byte order. |
| [**:::no-loc text="WSAHtons":::**](/windows/win32/api/Winsock2/nf-winsock2-wsahtons) | Converts a u\_short from host byte order to network byte order. |
| [**:::no-loc text="WSAImpersonateSocketPeer":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-wsaimpersonatesocketpeer) | Used to impersonate the security principal corresponding to a socket peer in order to perform application-level authorization. |
| [**:::no-loc text="WSAInstallServiceClass":::**](/windows/win32/api/Winsock2/nf-winsock2-wsainstallserviceclassa) | Registers a service class schema within a namespace. |
| [**:::no-loc text="WSAIoctl":::**](/windows/win32/api/Winsock2/nf-winsock2-wsaioctl) | Controls the mode of a socket. |
| [**:::no-loc text="WSAJoinLeaf":::**](/windows/win32/api/Winsock2/nf-winsock2-wsajoinleaf) | Joins a leaf node into a multipoint session, exchanges connect data, and specifies needed quality of service based on the specified structures. |
| [**:::no-loc text="WSALookupServiceBegin":::**](/windows/win32/api/Winsock2/nf-winsock2-wsalookupservicebegina) | Initiates a client query that is constrained by the information contained within a [**:::no-loc text="WSAQUERYSET":::**](/windows/win32/api/Winsock2/ns-winsock2-wsaquerysetw) structure. |
| [**:::no-loc text="WSALookupServiceEnd":::**](/windows/win32/api/Winsock2/nf-winsock2-wsalookupserviceend) | Frees the handle used by previous calls to [**:::no-loc text="WSALookupServiceBegin":::**](/windows/win32/api/Winsock2/nf-winsock2-wsalookupservicebegina) and [**:::no-loc text="WSALookupServiceNext":::**](/windows/win32/api/Winsock2/nf-winsock2-wsalookupservicenexta). |
| [**:::no-loc text="WSALookupServiceNext":::**](/windows/win32/api/Winsock2/nf-winsock2-wsalookupservicenexta) | Retrieve the requested service information. |
| [**:::no-loc text="WSANSPIoctl":::**](/windows/win32/api/Winsock2/nf-winsock2-wsanspioctl) | Developers to make I/O control calls to a registered namespace. |
| [**:::no-loc text="WSANtohl":::**](/windows/win32/api/Winsock2/nf-winsock2-wsantohl) | Converts a u\_long from network byte order to host byte order. |
| [**:::no-loc text="WSANtohs":::**](/windows/win32/api/Winsock2/nf-winsock2-wsantohs) | Converts a u\_short from network byte order to host byte order. |
| [**:::no-loc text="WSAPoll":::**](/windows/win32/api/winsock2/nf-winsock2-wsapoll) | Determines status of one or more sockets. |
| [**:::no-loc text="WSAProviderConfigChange":::**](/windows/win32/api/Winsock2/nf-winsock2-wsaproviderconfigchange) | Notifies the application when the provider configuration is changed. |
| [**:::no-loc text="WSAQuerySocketSecurity":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-wsaquerysocketsecurity) | Queries information about the security applied to a connection on a socket. |
| [**:::no-loc text="WSARecv":::**](/windows/win32/api/Winsock2/nf-winsock2-wsarecv) | Receives data from a connected socket. |
| [**:::no-loc text="WSARecvDisconnect":::**](/windows/win32/api/Winsock2/nf-winsock2-wsarecvdisconnect) | Terminates reception on a socket, and retrieves the disconnect data if the socket is connection oriented. |
| [**:::no-loc text="WSARecvEx":::**](/windows/win32/api/mswsock/nf-mswsock-wsarecvex) | Receives data from a connected socket. |
| [**:::no-loc text="WSARecvFrom":::**](/windows/win32/api/Winsock2/nf-winsock2-wsarecvfrom) | Receives a datagram and stores the source address. |
| [**:::no-loc text="LPFN_WSARECVMSG (WSARecvMsg)":::**](/windows/win32/api/mswsock/nc-mswsock-lpfn_wsarecvmsg) | Receives data and optional control information from connected and unconnected sockets. |
| [**:::no-loc text="WSARemoveServiceClass":::**](/windows/win32/api/Winsock2/nf-winsock2-wsaremoveserviceclass) | Permanently removes the service class schema from the registry. |
| [**:::no-loc text="WSAResetEvent":::**](/windows/win32/api/Winsock2/nf-winsock2-wsaresetevent) | Resets the state of the specified event object to nonsignaled. |
| [**:::no-loc text="WSARevertImpersonation":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-wsarevertimpersonation) | Terminates the impersonation of a socket peer. |
| [**:::no-loc text="WSASend":::**](/windows/win32/api/Winsock2/nf-winsock2-wsasend) | Sends data on a connected socket. |
| [**:::no-loc text="WSASendDisconnect":::**](/windows/win32/api/Winsock2/nf-winsock2-wsasenddisconnect) | Initiates termination of the connection for the socket and sends disconnect data. |
| [**:::no-loc text="WSASendMsg":::**](/windows/win32/api/winsock2/nf-winsock2-wsasendmsg) | Sends data and optional control information from connected and unconnected sockets. |
| [**:::no-loc text="WSASendTo":::**](/windows/win32/api/Winsock2/nf-winsock2-wsasendto) | Sends data to a specific destination, using overlapped I/O where applicable. |
| [**:::no-loc text="WSASetEvent":::**](/windows/win32/api/Winsock2/nf-winsock2-wsasetevent) | Sets the state of the specified event object to signaled. |
| [**:::no-loc text="WSASetFailConnectOnIcmpError":::**](/windows/win32/api/ws2tcpip/nf-ws2tcpip-wsasetfailconnectonicmperror) | Sets the state of the [**:::no-loc text="TCP_FAIL_CONNECT_ON_ICMP_ERROR":::**](./ipproto-tcp-socket-options.md) socket option. |
| [**:::no-loc text="WSASetIPUserMtu":::**](/windows/win32/api/ws2tcpip/nf-ws2tcpip-wsasetipusermtu) | Sets the user-defined IP layer MTU on a socket. |
| [**:::no-loc text="WSASetLastError":::**](/windows/win32/api/winsock/nf-winsock-wsasetlasterror) | Sets the error code. |
| [**:::no-loc text="WSASetService":::**](/windows/win32/api/Winsock2/nf-winsock2-wsasetservicea) | Registers or removes from the registry a service instance within one or more namespaces. |
| [**:::no-loc text="WSASetSocketPeerTargetName":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-wsasetsocketpeertargetname) | Used to specify the peer target name (SPN) that corresponds to a peer IP address. This target name is meant to be specified by client applications to securely identify the peer that should be authenticated. |
| [**:::no-loc text="WSASetSocketSecurity":::**](/windows/win32/api/Ws2tcpip/nf-ws2tcpip-wsasetsocketsecurity) | Enables and applies security for a socket. |
| [**:::no-loc text="WSASetUdpRecvMaxCoalescedSize":::**](/windows/win32/api/ws2tcpip/nf-ws2tcpip-wsasetudprecvmaxcoalescedsize) | Sets the maximum size of a coalesced message set on a UDP socket. |
| [**:::no-loc text="WSASetUdpSendMessageSize":::**](/windows/win32/api/ws2tcpip/nf-ws2tcpip-wsasetudpsendmessagesize) | Sets the segmentation message size on a UDP socket. |
| [**:::no-loc text="WSASocket":::**](/windows/win32/api/Winsock2/nf-winsock2-wsasocketa) | Creates a socket that is bound to a specific transport-service provider. |
| [**:::no-loc text="WSAStartup":::**](/windows/win32/api/winsock/nf-winsock-wsastartup) | Initiates use of WS2\_32.DLL by a process. |
| [**:::no-loc text="WSAStringToAddress":::**](/windows/win32/api/Winsock2/nf-winsock2-wsastringtoaddressa) | Converts a numeric string to a [**:::no-loc text="sockaddr":::**](sockaddr-2.md) structure. |
| [**:::no-loc text="WSAWaitForMultipleEvents":::**](/windows/win32/api/Winsock2/nf-winsock2-wsawaitformultipleevents) | Returns either when one or all of the specified event objects are in the signaled state, or when the time-out interval expires. |
