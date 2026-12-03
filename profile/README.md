# AdHoc protocol

AdHoc is a code generator for binary protocols. Describe your whole system in a C# file: the packs, the hosts, the
connections and the conversation on each connection. AdHoc generates the network code of each host in the languages that
you select: C++, Rust, C#, Java, Go, TypeScript, Swift, C, Dart and Python.

- **[AdHoc-protocol](https://github.com/AdHoc-Protocol/AdHoc-protocol)**: the description format, AdHocAgent and the
  documentation.
- Runtime libraries: **[InJAVA](https://github.com/AdHoc-Protocol/InJAVA)** ·
  **[InCS](https://github.com/AdHoc-Protocol/InCS)** · **[InTS](https://github.com/AdHoc-Protocol/InTS)** ·
  **[adhoc-crypto](https://github.com/AdHoc-Protocol/adhoc-crypto)** (the native part: ciphers, Noise, TLS 1.3 on
  BoringSSL).

## Open source

The organization also publishes other projects. Each repository is self-contained: fetch, build, run.

| Project | What it does |
|:--|:--|
| [AdHocRemoteDesk](https://github.com/AdHoc-Protocol/AdHocRemoteDesk) | See and control a Windows, Linux, Mac or Android device from a browser, also from a phone. The connection is end-to-end encrypted, and no company is in the middle. |
| [AdHocRelay](https://github.com/AdHoc-Protocol/AdHocRelay) | Two computers behind NAT meet at an OpenWrt router or a Linux server. The kernel joins their TCP connections, so no relay program is necessary. |
| [AStyle](https://github.com/AdHoc-Protocol/AStyle) | The Artistic Style formatter, with TypeScript, Go, Rust, Kotlin, Swift, Dart and Scala 3, column alignment and import sorting. |

### Converters to AdHoc protocol

If another schema language already describes your protocol, use the matching converter. It writes an AdHoc description with
packs, enums, hosts, connections and RPC. The result is idiomatic AdHoc from the first run, not a word-for-word copy. But
it is a start that you improve by hand, not a finished protocol, because AdHoc declares more than these formats can.

<details>
<summary>14 converters: REST, gRPC, Avro, Thrift, ASN.1, FIX, ROS 2, MAVLink, CAN, Matter and others</summary>

| Converter | Reads | Where such schemas are found |
|:--|:--|:--|
| [OpenAPI-to-AdHoc](https://github.com/AdHoc-Protocol/OpenAPI-to-AdHoc) | OpenAPI 3.x and Swagger 2.0 documents | REST APIs |
| [Protobuf-to-AdHoc](https://github.com/AdHoc-Protocol/Protobuf-to-AdHoc) | Protocol Buffers `.proto` and gRPC services | RPC services |
| [Thrift-to-AdHoc](https://github.com/AdHoc-Protocol/Thrift-to-AdHoc) | Apache Thrift IDL | services, the Hadoop stack |
| [Avro-to-AdHoc](https://github.com/AdHoc-Protocol/Avro-to-AdHoc) | Apache Avro schemas and protocols (`.avsc`, `.avpr`) | data pipelines, Kafka |
| [FlatBuffers-to-AdHoc](https://github.com/AdHoc-Protocol/FlatBuffers-to-AdHoc) | FlatBuffers schemas (`.fbs`) | games, Apache Arrow |
| [ASN1-to-AdHoc](https://github.com/AdHoc-Protocol/ASN1-to-AdHoc) | ASN.1 modules, X.880 operations included | telecom, PKI, X.500 |
| [FIX-to-AdHoc](https://github.com/AdHoc-Protocol/FIX-to-AdHoc) | FIX SBE schemas and QuickFIX dictionaries | electronic trading |
| [ROS2-to-AdHoc](https://github.com/AdHoc-Protocol/ROS2-to-AdHoc) | ROS 2 `.msg`, `.srv` and `.action` interfaces | robotics |
| [MAVLink-to-AdHoc](https://github.com/AdHoc-Protocol/MAVLink-to-AdHoc) | MAVLink dialect XML | drones, flight stacks |
| [DSDL-to-AdHoc](https://github.com/AdHoc-Protocol/DSDL-to-AdHoc) | OpenCyphal and DroneCAN DSDL | vehicle buses |
| [CRSF-MSP-to-AdHoc](https://github.com/AdHoc-Protocol/CRSF-MSP-to-AdHoc) | CRSF and MSP firmware headers | RC links, flight controllers |
| [DBC-to-AdHoc](https://github.com/AdHoc-Protocol/DBC-to-AdHoc) | Vector CAN databases (`.dbc`) | automotive CAN buses |
| [Matter-to-AdHoc](https://github.com/AdHoc-Protocol/Matter-to-AdHoc) | Matter (CSA) cluster XML | smart home devices |
| [LwM2M-to-AdHoc](https://github.com/AdHoc-Protocol/LwM2M-to-AdHoc) | OMA LwM2M object XML | IoT device management |

</details>

Each converter has the GitHub topic [`adhoc-converter`](https://github.com/topics/adhoc-converter).
