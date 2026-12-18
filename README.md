# libDoIP/libUDS — Modular Automotive Diagnostics Library

![C++17](https://img.shields.io/badge/C%2B%2B-17-blue)
![Boost](https://img.shields.io/badge/Boost-1.74%2B-orange)
![CMake](https://img.shields.io/badge/CMake-3.21%2B-green)
![Platform](https://img.shields.io/badge/Platform-Cross--Platform-blue)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow)

## Overview

**libDoIP** is a modular, multi-layered, portable C++17 automotive diagnostics library designed around the following international standards:

- **ISO 13400** — Diagnostics over Internet Protocol (DoIP)
- **ISO 14229** — Unified Diagnostic Services (UDS)
- **ISO 14229-5** — Unified Diagnostic Services over Internet Protocol (UDSonIP)

The project aims to provide a reusable, scalable and platform-independent diagnostic protocol library suitable for automotive, industrial and embedded systems.

DoIP and UDS are designed as independently deployable libraries, with an optional integration layer enabling UDS communication over DoIP.

## Design Principles

- Modular and multi-layered architecture
- Separation of concerns
- SOLID design principles
- Dependency inversion and dependency injection
- Event-driven communication
- Asynchronous networking using Boost.Asio
- Transport-independent UDS implementation
- Platform and hardware independence
- Configurable static and dynamic library generation
- Thread-safe communication and resource management
- Extensibility through established software design patterns
- Standards-based requirements traceability
- Automated testing and continuous integration
- No Qt dependencies

## Architecture

The following diagram illustrates the target layered architecture.

```mermaid
flowchart TD
    APP[Host Application]

    subgraph Application Layer
        UDS[UDS Application and Session Layer]
        PORT[Abstract Diagnostic Transport Interface]
        UDS --> PORT
    end

    subgraph Integration Layer
        ADAPTER[UDS over DoIP Adapter]
    end

    subgraph Protocol Layer
        DOIP[DoIP Protocol Engine]
    end

    subgraph Transport Layer
        TCP[Boost.Asio TCP Transport]
        UDP[Boost.Asio UDP Transport]
    end

    subgraph Platform Layer
        OS[Operating System and TCP/IP Stack]
    end

    APP --> UDS
    APP --> DOIP
    ADAPTER -. Implements .-> PORT
    ADAPTER --> DOIP
    DOIP --> TCP
    DOIP --> UDP
    TCP --> OS
    UDP --> OS
```

The architecture enforces dependency separation between UDS and DoIP. The adapter integrates the two libraries without introducing a direct dependency between their protocol implementations.

Networking and session-management components shown above are part of the target design and are under development.

## Library Components

| Library | Responsibility |
|---|---|
| `libdoip` | DoIP protocol framing, planned discovery, routing activation and network communication |
| `libuds` | Transport-independent UDS protocol and planned session and service management |
| `libuds_doip` | Integration adapter between UDS and DoIP |

### Deployment Options

| Configuration | Description |
|---|---|
| DoIP Only | Standalone DoIP library |
| UDS Only | Transport-independent UDS library |
| UDS over DoIP | Combined diagnostic protocol stack |

Each configuration can be built as either a static or shared library.

## Target Platforms

| Architecture | Target OS |
|---|---|
| ARM32 | Embedded Linux, Debian, Yocto |
| ARM64 / AArch64 | Embedded Linux, Debian, Yocto |
| x86 | Linux, Windows |
| x86_64 | Linux, Windows |

Additional platforms may be introduced through platform-specific toolchains and adapters.

Platform support is subject to compilation and runtime qualification.

## Technology Stack

| Technology | Purpose |
|---|---|
| C++17 | Core software implementation |
| Boost.Endian | Platform-independent binary encoding |
| Boost.Asio | Planned asynchronous networking |
| CMake | Build configuration and cross-compilation |
| Ninja | Build execution |
| CTest | Automated testing |
| GitHub Actions | Continuous integration |
| Mermaid | UML and C4 architecture diagrams |
| Claude Code | AI-assisted software development |
| Visual Studio Code | Development environment |

## Software Design Patterns

The architecture is intended to apply established design patterns where appropriate.

| Design Pattern | Application |
|---|---|
| Adapter | UDS and DoIP integration |
| Strategy | Configurable protocol and transport behaviour |
| Factory | Component creation and configuration |
| State | Protocol and session state management |
| Reactor | Asynchronous network event processing |
| Command | Diagnostic service dispatch |
| Facade | Simplified public library interfaces |
| Ports and Adapters | Platform and transport abstraction |
| RAII | Resource and lifecycle management |
| Dependency Injection | Component decoupling and testability |

## Getting Started

### Prerequisites

- C++17-compatible compiler
- CMake 3.21 or higher
- Ninja
- Boost 1.74 or higher for DoIP
- Git

Recommended development environment:

- Visual Studio Code
- Microsoft Visual Studio Build Tools for Windows
- GCC or Clang for Linux

### Clone the Repository

```bash
git clone <repository-url>
cd libDoIP
```

### Build Shared Libraries

```bash
cmake --preset host-shared
cmake --build --preset host-shared
ctest --preset host-shared
cmake --install build/host-shared
```

### Build Static Libraries

```bash
cmake --preset host-static
cmake --build --preset host-static
ctest --preset host-static
cmake --install build/host-static
```

### Build DoIP Only

```bash
cmake --preset doip-only
cmake --build --preset doip-only
ctest --preset doip-only
```

### Build UDS Only

```bash
cmake --preset uds-only
cmake --build --preset uds-only
ctest --preset uds-only
```

### Cross-Compile for ARM64

```bash
cmake --preset linux-arm64
cmake --build --preset linux-arm64
cmake --install build/linux-arm64
```

Cross-compilation requires an appropriate compiler, target dependencies and, where applicable, a target sysroot.

## Library Integration

Installed libraries can be integrated into external CMake projects.

### DoIP

```cmake
find_package(libDoIP CONFIG REQUIRED COMPONENTS doip)

target_link_libraries(my_application
    PRIVATE libdoip::doip
)
```

### UDS

```cmake
find_package(libDoIP CONFIG REQUIRED COMPONENTS uds)

target_link_libraries(my_application
    PRIVATE libdoip::uds
)
```

### UDS over DoIP

```cmake
find_package(libDoIP CONFIG REQUIRED COMPONENTS uds_doip)

target_link_libraries(my_application
    PRIVATE libdoip::uds_doip
)
```

## Project Structure

```text
libDoIP/
├── .claude/            # Claude Code agents and skills
├── .github/            # GitHub Actions and workflows
├── .vscode/            # VS Code configuration
├── artifacts/          # Generated library artifacts
├── cmake/              # CMake configuration and toolchains
├── Docs/               # Architecture and requirements
│   ├── ADR/            # Architecture decision records
│   └── design/         # UML and C4 architecture models
├── examples/           # Library integration examples
├── include/            # Public API headers
├── scripts/            # Development utilities
├── src/
│   ├── doip/           # DoIP protocol implementation
│   ├── uds/            # UDS protocol implementation
│   └── uds_doip/       # UDS over DoIP integration
├── tests/              # Automated tests
├── AGENTS.md           # Coding agent instructions
├── CLAUDE.md           # Claude Code project instructions
├── CMakeLists.txt      # Main build configuration
├── CMakePresets.json   # Build presets
└── README.md
```

## Documentation

- [Software Architecture — UML and C4](Docs/design/architecture.md)
- [Standards and Specifications](Docs/standards.md)
- [Requirements Traceability Matrix](Docs/requirements.md)
- [Architecture Decision Records](Docs/ADR/)
- [Development Roadmap](Docs/roadmap.md)
- [Verification and Test Plan](Docs/test-plan.md)
- [Validation Results](Docs/validation.md)

## Development Roadmap

### Phase 1 — Project Foundation

- [x] Repository structure
- [x] Modular architecture definition
- [x] CMake build infrastructure
- [x] Static and shared library configuration
- [x] AI development agent configuration
- [x] Generic DoIP frame codec
- [x] Raw UDS PDU codec
- [x] UDS over DoIP diagnostic message envelope

### Phase 2 — DoIP Protocol

- [ ] Asynchronous TCP communication
- [ ] UDP communication
- [ ] Generic header handling
- [ ] Vehicle discovery and identification
- [ ] Routing activation
- [ ] Alive check mechanism
- [ ] Diagnostic message acknowledgement
- [ ] Connection management
- [ ] DoIP client implementation
- [ ] DoIP entity/server implementation

### Phase 3 — UDS Protocol

- [ ] Diagnostic session management
- [ ] Diagnostic service registry
- [ ] Request and response handling
- [ ] Negative response handling
- [ ] Session timing management
- [ ] UDS client implementation
- [ ] UDS server implementation

### Phase 4 — Integration

- [ ] UDS over DoIP transport adapter
- [ ] End-to-end diagnostic communication
- [ ] Diagnostic simulator
- [ ] Integration testing
- [ ] Interoperability testing

### Phase 5 — Production Readiness

- [ ] Security and authentication
- [ ] Performance benchmarking
- [ ] Memory and resource optimisation
- [ ] Static code analysis
- [ ] Automated cross-platform verification
- [ ] Hardware-in-the-loop testing
- [ ] API documentation
- [ ] ISO requirements and conformance verification
- [ ] Production release

## Quality Assurance

The project aims to maintain software quality through:

- Unit and integration testing
- Protocol requirements traceability
- Static code analysis
- Automated build pipelines
- Cross-platform compilation
- Independent architecture and code reviews
- Security vulnerability assessment
- Performance and resource utilisation benchmarking
- Hardware and simulator-based verification

## AI-Assisted Development

The project includes specialised Claude Code agents supporting:

- Standards analysis
- Software architecture
- DoIP protocol engineering
- UDS protocol engineering
- Network transport engineering
- Build and portability engineering
- Integration engineering
- Software verification
- Cybersecurity review
- Technical documentation
- Release readiness assessment

Agent definitions and project development skills are maintained in the `.claude/` directory.

All AI-generated implementations remain subject to engineering review, standards verification and automated testing.

## Project Status

**Version:** 0.1.0  
**Maturity:** Early development

The project currently provides foundational protocol codecs and modular build infrastructure.

The standalone UDS libraries have been compiled and installed on Windows x86 and x64. Runtime validation, complete DoIP networking, full UDS service implementation and embedded Linux qualification remain outstanding.

This project does not currently claim ISO conformance or production readiness.

## Security

Diagnostic communication must only be performed on authorised systems. Development and verification should primarily use isolated diagnostic simulators and controlled test environments.

## License

Licensing and distribution terms are pending confirmation.

## Author

**Tony Mabasa**

Embedded Software Engineering | Software Architecture | Automotive and Industrial Diagnostics

---

*Building a modular, portable and extensible foundation for automotive diagnostic communication.*
