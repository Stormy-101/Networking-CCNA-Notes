# OSI Model -- Huawei Network Track Revision

## Learning objectives

By the end of this lesson, you should be able to: - Name the seven OSI
layers in order. - Explain the main responsibility of each layer. -
Identify common protocols, devices, addresses and PDUs. - Explain
encapsulation and decapsulation. - Apply the OSI model when
troubleshooting network problems.

## 1. What is the OSI model?

The **Open Systems Interconnection (OSI) model** is a conceptual
framework that describes how data moves between networked devices. It
divides network communication into seven layers. Each layer has specific
responsibilities and works with the layers above and below it.

## 2. The seven layers

  -----------------------------------------------------------------------
  Layer             Name              Main              Examples /
                                      responsibility    concepts
  ----------------- ----------------- ----------------- -----------------
  7                 Application       Provides network  HTTP, HTTPS, FTP,
                                      services used by  SMTP, DNS
                                      applications      

  6                 Presentation      Data              Character
                                      representation,   encoding, JPEG,
                                      translation,      encryption
                                      encryption and    
                                      compression       

  5                 Session           Establishes,      Session
                                      manages and       management and
                                      terminates        synchronization
                                      communication     
                                      sessions          

  4                 Transport         End-to-end        TCP, UDP
                                      delivery,         
                                      segmentation,     
                                      reliability and   
                                      port addressing   

  3                 Network           Logical           IPv4, IPv6, ICMP;
                                      addressing and    routers
                                      routing between   
                                      networks          

  2                 Data Link         Framing, MAC      Ethernet, MAC
                                      addressing and    addresses, VLAN
                                      local-link        tagging; switches
                                      delivery          

  1                 Physical          Transmits raw     Copper cable,
                                      bits as           fibre, radio;
                                      electrical,       hubs and
                                      optical or radio  repeaters
                                      signals           
  -----------------------------------------------------------------------

**Mnemonic, Layer 7 to Layer 1:** All People Seem To Need Data
Processing.

**Mnemonic, Layer 1 to Layer 7:** Please Do Not Throw Sausage Pizza
Away.

## 3. Each layer explained

### Layer 7 -- Application

The layer closest to the user. It provides network services that
applications use to communicate.

Examples: - **HTTP / HTTPS:** web communication. - **FTP:** file
transfer. - **SMTP:** sending email. - **DNS:** resolves domain names to
IP addresses.

Remember: the application layer is not simply the application itself; it
provides the network services and interface used by applications.

### Layer 6 -- Presentation

Deals with how data is represented so that communicating systems can
interpret it. Its traditional responsibilities include: - Translation
and data-format conversion. - Encryption and decryption. - Compression
and decompression.

Examples include character encoding, image formats and encryption
mechanisms. In real-world TCP/IP implementations, these functions may be
handled by application libraries and protocols rather than a separate
layer.

### Layer 5 -- Session

Establishes, manages and terminates communication sessions. Its
conceptual responsibilities include: - Session establishment. - Session
maintenance. - Synchronization. - Session termination.

In modern networks, session management is often implemented within
application protocols and libraries.

### Layer 4 -- Transport

Provides communication between processes running on different hosts.

Key responsibilities and concepts: - Segmentation and reassembly. - Port
numbers. - Multiplexing and demultiplexing. - Flow control. -
Reliability and retransmission when provided by the protocol.

**TCP vs UDP**

  -----------------------------------------------------------------------
  TCP                                 UDP
  ----------------------------------- -----------------------------------
  Connection-oriented                 Connectionless

  Provides reliable, ordered delivery Does not guarantee delivery or
                                      ordering

  Uses acknowledgements and           No built-in acknowledgement or
  retransmission                      retransmission

  More protocol overhead              Lower protocol overhead
  -----------------------------------------------------------------------

Examples: TCP and UDP.

### Layer 3 -- Network

Provides logical addressing and forwards packets between networks.

Key concepts: - IPv4 and IPv6 addressing. - Routing and route
selection. - Packet forwarding. - ICMP for network diagnostics and error
reporting.

A router commonly operates at Layer 3. The Network-layer PDU is a
**packet**.

### Layer 2 -- Data Link

Provides delivery across a local link. It organizes data into frames and
uses link-layer addressing.

Key concepts: - Ethernet framing. - MAC addresses. - Error detection. -
Media access. - VLAN tagging (IEEE 802.1Q).

A traditional Layer 2 switch forwards Ethernet frames using its MAC
address table. The Data Link PDU is a **frame**.

### Layer 1 -- Physical

Transmits raw bits over a physical medium or wireless signal.

Key concepts: - Electrical, optical and radio signals. - Cables and
connectors. - Signal characteristics and transmission rates. - Physical
interfaces.

Examples: copper Ethernet cable, fibre-optic cable and radio
transmission. The Physical-layer PDU is **bits**.

## 4. OSI layers: quick reference

  Layer               Common clue in an exam question
  ------------------- ---------------------------------------
  7 -- Application    HTTP, FTP, SMTP, DNS
  6 -- Presentation   Translation, encryption, compression
  5 -- Session        Establishing and managing sessions
  4 -- Transport      TCP, UDP, port numbers
  3 -- Network        IP addresses, routing, packets
  2 -- Data Link      MAC addresses, Ethernet frames, VLANs
  1 -- Physical       Cables, connectors, signals, bits

**Important:** The OSI model is a teaching and troubleshooting
framework. Real network protocols do not always map perfectly to one OSI
layer.

## 5. Protocol Data Units (PDUs)

A Protocol Data Unit is the name given to the data at a particular
layer.

  OSI layer           PDU
  ------------------- ----------------------------
  Layers 7, 6 and 5   Data
  Layer 4             TCP segment / UDP datagram
  Layer 3             Packet
  Layer 2             Frame
  Layer 1             Bits

Memorize the sequence when moving down the layers:

**Data → Segment / Datagram → Packet → Frame → Bits**

## 6. Encapsulation and decapsulation

**Encapsulation** happens as data moves down the sending device's
networking stack. Each layer adds the control information needed for its
part of communication. For example: 1. Application data is created. 2.
The Transport layer adds transport information, such as TCP or UDP
ports. 3. The Network layer adds IP addressing information. 4. The Data
Link layer adds link-layer framing information. 5. The Physical layer
transmits the bits.

**Decapsulation** happens at the receiving device as the data moves up
its networking stack. Each layer processes and removes the information
relevant to that layer before passing the remaining data upward.

## 7. Devices, addresses and layers

  Item             Typical OSI layer   What to remember
  ---------------- ------------------- -------------------------------------------
  Hub / repeater   Layer 1             Regenerates or repeats physical signals
  Layer 2 switch   Layer 2             Forwards frames using MAC addresses
  Router           Layer 3             Routes packets using IP information
  IP address       Layer 3             Logical address
  MAC address      Layer 2             Link-layer address
  TCP / UDP port   Layer 4             Identifies an application process/service

Some devices operate across multiple layers. For example, multilayer
switches can perform both Layer 2 switching and Layer 3 routing.

## 8. Troubleshooting with the OSI model

A useful approach is to check from the bottom upward:

1.  **Physical:** Is the device powered on? Is the cable connected? Are
    link lights present?
2.  **Data Link:** Is the correct VLAN configured? Is the switch
    learning the expected MAC address?
3.  **Network:** Is the IP address, subnet mask and default gateway
    correct? Can the destination be reached?
4.  **Transport:** Are the required TCP or UDP ports reachable? Is a
    firewall blocking traffic?
5.  **Application:** Is the service running? Is DNS resolving the
    correct name? Is the application configured correctly?

This is a troubleshooting guide, not a rule that every problem must be
solved strictly in this order.

## 9. Practice CAT -- 15 multiple-choice questions

Try answering before checking the answer key.

1.  How many layers are in the OSI model?
    -   A. 4
    -   B. 5
    -   C. 7
    -   D. 8
2.  Which layer is responsible for logical addressing and routing?
    -   A. Data Link
    -   B. Network
    -   C. Transport
    -   D. Physical
3.  At which layer does TCP operate?
    -   A. Layer 2
    -   B. Layer 3
    -   C. Layer 4
    -   D. Layer 5
4.  Which layer is responsible for MAC addressing?
    -   A. Physical
    -   B. Data Link
    -   C. Network
    -   D. Application
5.  What is the PDU at the Network layer?
    -   A. Segment
    -   B. Frame
    -   C. Packet
    -   D. Bits
6.  Which layer is traditionally associated with encryption, compression
    and translation?
    -   A. Application
    -   B. Presentation
    -   C. Session
    -   D. Transport
7.  Which device primarily operates at Layer 3?
    -   A. Hub
    -   B. Layer 2 switch
    -   C. Router
    -   D. Repeater
8.  What is the PDU at the Data Link layer?
    -   A. Packet
    -   B. Frame
    -   C. Segment
    -   D. Bits
9.  Which layer establishes, maintains and terminates sessions in the
    OSI model?
    -   A. Session
    -   B. Transport
    -   C. Network
    -   D. Presentation
10. What is the correct encapsulation sequence?
    -   A. Data, Packet, Segment, Frame, Bits
    -   B. Data, Segment / Datagram, Packet, Frame, Bits
    -   C. Bits, Frame, Packet, Segment, Data
    -   D. Data, Frame, Packet, Segment, Bits
11. Which two protocols operate at the Transport layer?
    -   A. IP and ICMP
    -   B. TCP and UDP
    -   C. HTTP and FTP
    -   D. ARP and DNS
12. Which layer transmits raw bits?
    -   A. Network
    -   B. Data Link
    -   C. Physical
    -   D. Transport
13. What is the reverse of encapsulation at the receiving device?
    -   A. Routing
    -   B. Decapsulation
    -   C. Switching
    -   D. Encryption
14. A traditional Layer 2 switch forwards Ethernet frames using which
    address?
    -   A. IP address
    -   B. MAC address
    -   C. Port number
    -   D. Domain name
15. Which layer provides services such as HTTP and FTP?
    -   A. Application
    -   B. Presentation
    -   C. Session
    -   D. Transport

### Answer key

  Question   Answer   Question   Answer   Question   Answer
  ---------- -------- ---------- -------- ---------- --------
  1          C        6          B        11         B
  2          B        7          C        12         C
  3          C        8          B        13         B
  4          B        9          A        14         B
  5          C        10         B        15         A

## 10. Final revision checklist

-   [ ] Recall all seven OSI layers in order.
-   [ ] Explain the responsibility of each layer.
-   [ ] Differentiate TCP from UDP.
-   [ ] Differentiate IP addresses from MAC addresses.
-   [ ] Identify the PDU at each layer.
-   [ ] Explain encapsulation and decapsulation.
-   [ ] Identify common devices and protocols by layer.
-   [ ] Use the OSI model to approach network troubleshooting.

## 11. Illustrative diagrams

These diagrams use **Mermaid**, which GitHub can render directly in Markdown. They remain editable as text in this repository.

### Diagram A – The seven OSI layers

```mermaid
flowchart TB
    L7["7 · Application<br/>HTTP · HTTPS · DNS · FTP"]
    L6["6 · Presentation<br/>Translation · Encryption · Compression"]
    L5["5 · Session<br/>Establish · Manage · Terminate"]
    L4["4 · Transport<br/>TCP · UDP · Ports"]
    L3["3 · Network<br/>IP · Routing · Packets"]
    L2["2 · Data Link<br/>Ethernet · MAC · Frames"]
    L1["1 · Physical<br/>Cables · Signals · Bits"]

    L7 --> L6 --> L5 --> L4 --> L3 --> L2 --> L1
```

### Diagram B – Encapsulation and decapsulation

The sender adds protocol information as data moves down the stack. The receiver processes that information in reverse as data moves up its stack.

```mermaid
flowchart TB
    subgraph Sender["SENDER – encapsulation"]
        direction TB
        A["Application data"]
        B["Transport: TCP segment / UDP datagram"]
        C["Network: IP packet"]
        D["Data Link: Ethernet frame"]
        E["Physical: bits on the medium"]
        A --> B --> C --> D --> E
    end

    E2["Bits received"]
    D2["Frame inspected; link header/trailer processed"]
    C2["IP packet processed"]
    B2["TCP segment / UDP datagram processed"]
    A2["Application data delivered"]

    E --> E2
    E2 --> D2 --> C2 --> B2 --> A2
```

### Diagram C – Example: two computers communicating across routers

```mermaid
flowchart LR
    PC1["Computer A<br/>192.168.1.10"] --> SW1["Switch A<br/>Layer 2"]
    SW1 --> R1["Router A<br/>Layer 3"]
    R1 --> R2["Router B<br/>Layer 3"]
    R2 --> SW2["Switch B<br/>Layer 2"]
    SW2 --> PC2["Computer B<br/>192.168.2.20"]

    classDef end fill:#e8f2ff,stroke:#3977b8,color:#123;
    classDef switch fill:#eaf7ed,stroke:#39834b,color:#123;
    classDef router fill:#fff2df,stroke:#bd7a22,color:#123;
    class PC1,PC2 end;
    class SW1,SW2 switch;
    class R1,R2 router;
```

**What to notice:**
- Switches forward Ethernet frames within their local network using MAC addresses.
- Routers forward IP packets between different networks.
- The source and destination IP addresses generally remain the same end-to-end, while the Layer 2 frame addresses are rewritten for each link.

### Diagram D – A bottom-up troubleshooting path

```mermaid
flowchart TD
    A["Start: device cannot reach a service"] --> B["Layer 1: check power, cable, link and signal"]
    B --> C{"Physical link working?"}
    C -- "No" --> X["Fix cable, port, power or wireless signal"]
    C -- "Yes" --> D["Layer 2: check VLAN, switch port and MAC learning"]
    D --> E{"Local link configured correctly?"}
    E -- "No" --> Y["Correct VLAN or Layer 2 configuration"]
    E -- "Yes" --> F["Layer 3: check IP, mask, gateway and route"]
    F --> G{"IP connectivity working?"}
    G -- "No" --> Z["Correct addressing or routing"]
    G -- "Yes" --> H["Layer 4: check ports, transport and firewall"]
    H --> I{"Required port reachable?"}
    I -- "No" --> J["Investigate service port or filtering"]
    I -- "Yes" --> K["Layer 7: check DNS, application and service"]
    K --> L["Test the application again"]
```

### Diagram E – Quick device and address map

```mermaid
flowchart TB
    subgraph L1["Layer 1 · Physical"]
        HUB["Hub / Repeater"]
        MED["Copper · Fibre · Radio"]
    end
    subgraph L2["Layer 2 · Data Link"]
        SW["Layer 2 Switch"]
        MAC["MAC address · Ethernet frame"]
    end
    subgraph L3["Layer 3 · Network"]
        RTR["Router"]
        IP["IP address · Packet"]
    end
    L1 --> L2 --> L3
```

> **Exam reminder:** These are simplified teaching diagrams. Real equipment can implement functions across multiple layers; for example, a multilayer switch can perform Layer 2 switching and Layer 3 routing.
