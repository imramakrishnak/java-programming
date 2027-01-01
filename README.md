# Java Programming

A hands-on, step-by-step journey from Java fundamentals to enterprise application development, JVM internals, networking, performance engineering, and test automation.

**Author:** Ramakrishna Kommineni  
**Development environment:** Linux Mint  
**Learning baseline:** OpenJDK 21 (LTS)  
**Status:** Not started — lessons and exercises will be added progressively.

## Objectives

- Understand Java SE (formerly J2SE), Java EE / Jakarta EE (formerly J2EE), and Java ME (formerly J2ME).
- Learn how Java source code is compiled, loaded, executed, debugged, and optimized by the JVM.
- Build applications manually with the JDK before using Apache Ant, Maven, and Gradle.
- Practice object-oriented programming, data structures, concurrency, network programming, and software design.
- Build desktop, enterprise, and distributed applications with proper automated testing.
- Develop an original JMeter-like TTCN-3 test execution and performance analysis platform as the capstone project.

## Learning roadmap

The roadmap is designed for approximately 36 weeks; progress is based on completing practical labs rather than meeting a fixed calendar.

| Week | Topic | Hands-on lab / milestone | Done |
| --- | --- | --- | --- |
| 1 | JDK, JRE, JVM, javac, java, javap | Compile Hello World and inspect bytecode | ☐ |
| 2 | Data types, variables, operators, control flow | Subscriber record validator | ☐ |
| 3 | Arrays, strings, methods, command-line arguments | Parse test inputs | ☐ |
| 4 | Classes, objects, constructors, packages, access modifiers | Test case data model | ☐ |
| 5 | Inheritance, abstraction, polymorphism, composition | Protocol handler hierarchy | ☐ |
| 6 | Interfaces, enums, records, generics | Test execution abstractions | ☐ |
| 7 | Collections, exceptions, equals/hashCode, sorting | Test case registry and queue | ☐ |
| 8 | I/O, NIO, streams, lambdas, annotations | Read configuration and write result files | ☐ |
| 9 | Class files, classpath, modules, class loaders, JAR | Inspect and package a multi-class application | ☐ |
| 10 | Stack, heap, references, garbage collection | Memory allocation and GC experiments | ☐ |
| 11 | JIT, JNI, JMX, JFR, jdb, jcmd, thread/heap analysis | Profile and debug a Java application | ☐ |
| 12 | Apache Ant, build.xml, targets, tasks | Compile, test and package with Ant | ☐ |
| 13 | Apache Maven, POM, repositories, lifecycle, dependencies | Build a Maven application | ☐ |
| 14 | Gradle, multi-module builds, JUnit, integration tests | Compare build systems and automate testing | ☐ |
| 15 | Threads, locks, synchronization, Java memory model | Identify and fix race conditions | ☐ |
| 16 | Executors, futures, virtual threads, cancellation | Concurrent task executor | ☐ |
| 17 | TCP, UDP, TLS, HTTP, LDAP and network clients | Local client/server and protocol tests | ☐ |
| 18 | Non-blocking NIO, asynchronous I/O, process management | Launch and monitor external processes | ☐ |
| 19 | Design patterns, reflection, logging, ServiceLoader, profiling | Extensible test runner plugins | ☐ |
| 20 | AWT and Swing, events and layout managers | Simple desktop test runner | ☐ |
| 21 | JavaFX, FXML, CSS, binding, controllers | Test plan editor | ☐ |
| 22 | MVC, charts, tables, trees, UI concurrency | Live test execution dashboard | ☐ |
| 23 | Java EE / Jakarta EE, servlets, JSP, sessions | Web application | ☐ |
| 24 | JDBC, JPA, SQL, transactions | Persistent test result storage | ☐ |
| 25 | REST, CDI, messaging, WebSockets | Remote execution API | ☐ |
| 26 | Spring Boot, security, configuration, deployment | Distributed test management service | ☐ |
| 27 | Java ME, CLDC, MIDP, CDC, MIDlets | Explore legacy Java ME architecture | ☐ |
| 28 | Java ME / embedded Java, resource constraints | Small device-oriented Java exercise | ☐ |
| 29 | Capstone requirements, architecture, data model | Define test plans and execution contracts | ☐ |
| 30 | Eclipse TITAN integration | Compile and execute a TTCN-3 suite | ☐ |
| 31 | Scheduling, concurrency, timeouts, cancellation | Sequential and parallel test plans | ☐ |
| 32 | JavaFX desktop UI and CLI | Select tests and control execution | ☐ |
| 33 | TTCN-3 verdicts, logs, statistics, reporting | HTML, CSV and JSON reports | ☐ |
| 34 | Remote agents, distributed runs, secure communication | Execute tests on Linux lab machines | ☐ |
| 35 | Prometheus, Node Exporter, log collection, comparisons | Release-over-release performance reports | ☐ |
| 36 | Plugin system, integration tests, packaging, documentation | Capstone release and demonstration | ☐ |

Java ME is a separate, largely legacy learning track requiring its own compatible SDK/emulator; it is not a prerequisite for the capstone. Spring Boot is a separate ecosystem from Jakarta EE. JavaFX is supplied separately from the JDK.

## Planned repository structure

Directories will be created as their lessons are completed.

```text
java-programming/
├── README.md
├── 01-java-fundamentals/
├── 02-object-oriented-programming/
├── 03-collections-and-functional-java/
├── 04-exceptions-and-io/
├── 05-jvm-internals/
├── 06-apache-ant/
├── 07-apache-maven/
├── 08-gradle-and-testing/
├── 09-concurrency/
├── 10-network-programming/
├── 11-design-patterns/
├── 12-swing-and-javafx/
├── 13-java-ee-jakarta-ee/
├── 14-spring-boot/
├── 15-java-me/
├── projects/
│   ├── cli-test-runner/
│   ├── concurrent-task-executor/
│   ├── network-protocol-tester/
│   └── test-results-dashboard/
└── capstone/
    └── ttcn3-test-studio/
```

Each lesson will include a README with concepts, example programs, build and run commands, debugging instructions, exercises, expected outputs, and lessons learned. Track completed topics in the roadmap only after the corresponding exercises have been run and verified.

## Linux Mint development setup

Install the initial tools:

```bash
sudo apt update
sudo apt install openjdk-21-jdk git make
java -version
javac -version
git --version
```

If the OpenJDK 21 package is unavailable, check the packages for your Linux Mint release before installing another JDK. Install Ant, Maven, Gradle and specialized SDKs when their respective lessons begin.

### Git configuration

```bash
git config --global user.name "Ramakrishna Kommineni"
git config --global user.email "93928324+imramakrishnak@users.noreply.github.com"

git config --global --get user.name
git config --global --get user.email
```

### Clone this repository

```bash
mkdir -p ~/workspace/learning
cd ~/workspace/learning
git clone https://github.com/imramakrishnak/java-programming.git
cd java-programming
```

### Compile and run manually

From a lesson directory containing Hello.java:

```bash
mkdir -p out
javac -d out Hello.java
java -cp out Hello
javap -classpath out -c Hello
```

Use Ant, Maven or Gradle only after understanding manual compilation and classpaths.

## Learning workflow

1. Study one concept at a time and write notes.
2. Develop examples from scratch using the terminal and an editor.
3. Compile, run, debug and test each example.
4. Complete the exercise and record expected versus actual results.
5. Update the corresponding lesson README and the roadmap.
6. Commit the verified source code and documentation.

Example commit workflow (after creating the relevant lesson):

```bash
git status
git add 01-java-fundamentals/ README.md
git diff --cached
git commit -m "learn(java): complete JDK and bytecode fundamentals"
git push origin main
```

Do not commit generated class files, build output, credentials, subscriber data, proprietary test cases, or employer-owned materials. Add appropriate ignore rules as the build systems are introduced.

## Practical projects

| Project | Main concepts |
| --- | --- |
| CLI test runner | OOP, interfaces, exceptions, files, configuration |
| Concurrent task executor | Threads, executors, timeouts, cancellation |
| Network protocol tester | TCP/UDP sockets, LDAP, HTTP, NIO |
| Test results dashboard | JavaFX, events, charts, persistence |
| Remote test execution service | Jakarta EE / Spring Boot, REST, secure remote agents |
| TTCN-3 Test Studio | All the above, plus TTCN-3 integration and performance engineering |

## Capstone: RK TTCN-3 Test Studio

An original test orchestration platform inspired by general load-testing and test-management workflows, developed for telecom functional, regression and performance testing.

### Proposed components

```text
Desktop UI / CLI / Web dashboard
              |
Test plan and configuration manager
              |
Java execution orchestrator
              |
   +----------+-----------+
   |                      |
TTCN-3 runtime adapter   Metrics and log adapters
   |                      |
Eclipse TITAN            Prometheus / Node Exporter / Fluentd
   |
Systems under test (personal lab)
```

### Planned features

- Import and select TTCN-3 modules and test cases.
- Manage test configurations, compilation, execution and timeouts.
- Run sequential, parallel and distributed test plans.
- Capture pass, fail, inconclusive, none and error verdicts from the runtime.
- Collect logs, execution timings, throughput and latency metrics where meaningful.
- Monitor CPU, memory and other infrastructure metrics during test runs.
- Compare performance across software releases and export reports.
- Provide extensible adapters for TTCN-3 runtimes and protocol integrations.
- Explore AI-assisted failure analysis as a later enhancement.

The Java application will initially orchestrate Eclipse TITAN as an external compiler/runtime, rather than implement a TTCN-3 compiler. All experiments will use personal lab systems, public open-source software and synthetic data.

## Reference resources

- [Java documentation](https://dev.java/)
- [OpenJDK](https://openjdk.org/)
- [Apache Ant](https://ant.apache.org/)
- [Apache Maven](https://maven.apache.org/)
- [Gradle](https://gradle.org/)
- [JUnit](https://junit.org/)
- [OpenJFX](https://openjfx.io/)
- [Jakarta EE](https://jakarta.ee/)
- [Spring Boot](https://spring.io/projects/spring-boot)
- [Java ME](https://www.oracle.com/java/technologies/javameoverview.html)
- [Eclipse TITAN](https://projects.eclipse.org/projects/tools.titan)
- [TTCN-3](https://www.ttcn-3.org/)

## Progress

No lessons have been marked complete yet. This README defines the planned curriculum and will evolve as the learning progresses.

## License and disclaimer

- [CC BY 4.0](LICENSE) — original documentation, explanatory notes and diagrams.
- [MIT License](LICENSE-CODE) — independently developed source code, scripts and examples.
- [Disclaimer and licensing scope](DISCLAIMER.md) — independent personal work; provided as-is; verify before use; third-party rights and existing licenses remain intact.

## Author

**Ramakrishna Kommineni** — [GitHub](https://github.com/imramakrishnak)

This repository is maintained as part of my independent learning and practical exploration of the Java programming language.
