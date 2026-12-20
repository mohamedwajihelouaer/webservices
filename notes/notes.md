# Java Web Services — Study Guide

- Focus: SOAP web services with **JAX-WS**, **JAXB** and **Apache CXF**.
- Covers both approaches: **code-first** (bottom-up) and **contract-first** (top-down).
- Practice material: [Hands-On in This Repo](#hands-on-in-this-repo).

## Contents

- [TL;DR](#tldr)
- [Core Concepts](#core-concepts)
- [SOA (Service-Oriented Architecture)](#soa-service-oriented-architecture)
- [SOAP vs REST](#soap-vs-rest)
- [XML and XSD](#xml-and-xsd)
- [WSDL](#wsdl)
- [SOAP Message](#soap-message)
- [WSDL Binding Styles](#wsdl-binding-styles)
- [JAX-WS](#jax-ws)
- [JAXB](#jaxb)
- [Apache CXF](#apache-cxf)
  - [Architecture](#architecture)
  - [Code-First (Bottom-Up)](#code-first-bottom-up)
  - [Contract-First (Top-Down)](#contract-first-top-down)
  - [Code-First vs Contract-First](#code-first-vs-contract-first)
  - [Publishing a Service](#publishing-a-service)
  - [Creating a Client](#creating-a-client)
  - [Spring Boot](#spring-boot)
  - [Interceptors and Features](#interceptors-and-features)
- [Metro (JAX-WS RI)](#metro-jax-ws-ri)
- [IntelliJ IDEA Support](#intellij-idea-support)
- [javax vs jakarta](#javax-vs-jakarta)
- [Glossary](#glossary)
- [Hands-On in This Repo](#hands-on-in-this-repo)
- [Sources](#sources)

---

## TL;DR

- A web service exposes business logic over a network through a contract.
- SOAP is an XML messaging protocol with a WSDL contract.
- REST is an architectural style built on HTTP resources.
- JAX-WS is the Java API for SOAP. JAX-RS is the Java API for REST.
- JAXB maps Java objects to XML and back.
- Apache CXF implements JAX-WS (and JAX-RS) and uses JAXB by default.
- Code-first: Java → WSDL (`java2ws`, or `?wsdl` at runtime).
- Contract-first: WSDL → Java (`wsdl2java`, `cxf-codegen-plugin`).
- Prefer document/literal wrapped. It is the JAX-WS and CXF default.
- CXF 4.x uses `jakarta.*` and Java 17+. CXF 3.x uses `javax.*`.

## Core Concepts

- A web service exposes business logic over a network.
- A client (consumer) calls a server (provider).
- They communicate over a network protocol, usually HTTP.
- They exchange data as XML (SOAP) or JSON/XML (REST).
- Classic SOAP stack: SOAP (messages), WSDL (contract), UDDI (registry).
- **Interoperability**: client and server can use different languages and platforms.
- **Loose coupling**: each side can change without breaking the other, as long as the contract holds.
- **Extensibility**: wrap a legacy application as a service; one client can combine several providers.
- Java offers two standard APIs:
  - **JAX-WS** (Java API for XML Web Services) → SOAP.
  - **JAX-RS** (Java API for RESTful Web Services) → REST.
- JAX-WS 2.0 replaced the older JAX-RPC.
- JAX-WS and JAXB left the JDK in Java 11 → add them as Maven dependencies.

## SOA (Service-Oriented Architecture)

- A set of architectural principles, not a product.
- The application is split into services.
- Each service owns one distinct business capability.
- A consumer and a provider talk through a common contract.
- Contracts:
  - SOAP → WSDL.
  - REST → WADL (rarely used). OpenAPI is the usual choice today.
  - WSDL and WADL are both XML.
- Standards bodies:
  - **W3C** → SOAP, WSDL, XML Schema.
  - **OASIS** → WS-Security, UDDI, SOA Reference Model.
  - **WS-I** → interoperability profiles (Basic Profile); now part of OASIS.
- Benefits:
  - Platform independence.
  - Focused teams: each team owns one service.
  - Loose coupling.
  - Reusability: one service serves many kinds of clients → lower cost.
  - Scalability: add instances as the workload grows.
  - Availability: redundant instances keep the application running.

## SOAP vs REST

| | SOAP | REST |
|---|---|---|
| Type | Protocol (W3C) | Architectural style |
| Payload | XML envelope only | JSON, XML, text… |
| Contract | WSDL | Optional: OpenAPI, WADL |
| Transport | HTTP, JMS, SMTP… | HTTP |
| Interface | Named operations | Resources (URIs) + HTTP verbs |
| Extra standards | WS-Security, WS-Addressing, WS-ReliableMessaging | HTTPS, OAuth 2, JWT |
| HTTP caching | No (usually POST) | Yes (GET) |
| Java API | JAX-WS | JAX-RS |
| Implementations | Apache CXF, Metro, Apache Axis2 | Jersey, RESTEasy, Apache CXF |
| Typical use | Enterprise integration, strict contracts | Web and mobile APIs |

- JAX-RS at a glance:
  - `@Path` maps a resource class or method to a URI.
  - `@GET`, `@POST`, `@PUT`, `@DELETE` map HTTP verbs.
  - `@Produces` / `@Consumes` set the media types.
  - `@PathParam` / `@QueryParam` read inputs.
  - Test with Postman or curl.

## XML and XSD

- XML carries the data.
- XSD (XML Schema Definition) defines its structure and validates it.
- Building blocks:
  - `element` and `attribute`.
  - `simpleType` with restrictions: `enumeration`, `pattern`, `minInclusive`, `maxLength`…
  - `complexType` with `sequence` (fixed order), `all` (any order) or `choice` (one of).
  - `minOccurs` / `maxOccurs` set how often an element appears.
- Namespaces prevent name clashes.
- `targetNamespace` is the namespace the schema defines.
- `elementFormDefault="qualified"` → local elements also carry the namespace.
- An XML document points to its schema with `xsi:schemaLocation`.
- Reuse schemas with `import` (other namespace) or `include` (same namespace).
- Practice: [XML-handsOn/](../XML-handsOn/).

## WSDL

- WSDL (Web Services Description Language) is the SOAP contract, written in XML.
- JAX-WS tools (`wsdl2java`, `wsimport`) use WSDL 1.1.
- Root element: `wsdl:definitions`, with a `targetNamespace`.
- **Abstract part** → *what* the service does:
  - `types` → XSD of the messages.
  - `message` → a request, response or fault, made of `part`s.
  - `portType` → the interface: operations with input, output and fault. Maps to the Java SEI.
- **Concrete part** → *how* and *where* to call it:
  - `binding` → protocol and format of a portType (`soap:binding`, `soap:operation`, `soap:body`).
  - `service` → a group of ports.
  - `port` → a binding plus an address (`soap:address location`).
- WSDL 2.0 renames `portType` → `interface` and `port` → `endpoint`.
- Example: [WSDL/UserProfile.wsdl](../WSDL/UserProfile.wsdl). Its abstract and physical parts are commented.

## SOAP Message

- `Envelope` → root element.
- `Header` → optional metadata: security, addressing, transactions.
- `Body` → the request or response payload.
- `Fault` → error details, inside `Body`.
  - SOAP 1.1: `faultcode`, `faultstring`, `detail`.
  - SOAP 1.2: `Code`, `Reason`, `Detail`.
- SOAP 1.1: namespace `http://schemas.xmlsoap.org/soap/envelope/`, content type `text/xml`, `SOAPAction` HTTP header.
- SOAP 1.2: namespace `http://www.w3.org/2003/05/soap-envelope`, content type `application/soap+xml`.

```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
               xmlns:up="http://jyx.com/userProfile">
  <soap:Header/>
  <soap:Body>
    <up:GetUserProfile>
      <up:userName>jdoe</up:userName>
    </up:GetUserProfile>
  </soap:Body>
</soap:Envelope>
```

## WSDL Binding Styles

- Source: [IBM Developer – Which style of WSDL should I use?](https://developer.ibm.com/articles/ws-whichwsdl/) by Russell Butek.
- A SOAP binding has a **style** (`rpc` or `document`) and a **use** (`encoded` or `literal`).
- Style and use only define how the WSDL maps to the SOAP message.
- They have nothing to do with the programming model.

| Style | WS-I | Strengths | Weaknesses |
|---|---|---|---|
| RPC/encoded | No | Simple WSDL; operation name in the message | `xsi:type` overhead; hard to validate |
| RPC/literal | Yes | Simple WSDL; operation name in the message; no type encoding | Body not fully schema-defined → hard to validate |
| Document/encoded | No | None; nobody uses it | — |
| Document/literal | Yes, with limits | No type encoding; body fully validatable | Operation name lost; WS-I allows one `Body` child only |
| Document/literal wrapped | Yes | Validatable; operation name kept; one `Body` child | Most complex WSDL (minor); Microsoft convention, no formal spec |

```xml
<!-- SOAP Body for myMethod(int x, float y) called with 5 and 5.0 -->
<!-- RPC/encoded      --> <myMethod><x xsi:type="xsd:int">5</x><y xsi:type="xsd:float">5.0</y></myMethod>
<!-- RPC/literal      --> <myMethod><x>5</x><y>5.0</y></myMethod>
<!-- Document/literal --> <xElement>5</xElement><yElement>5.0</yElement>
<!-- Doc/lit wrapped  --> <myMethod><x>5</x><y>5.0</y></myMethod>  <!-- myMethod = wrapper element -->
```

- Rules of the wrapped pattern:
  - The input message has a single part.
  - The part is an element.
  - The element has the same name as the operation.
  - The element's complex type has no attributes.
- Response `Body` child: operation name + `Response` (WS-I rule for RPC/literal, convention for wrapped).
- When **not** to use document/literal wrapped:
  - Overloaded methods (`myMethod(int, float)`, `myMethod(int)`) → document/literal. XML can't have two elements with the same name.
  - Overloads plus another method with the same parameters (`someOtherMethod(int, float)`) → RPC/literal. Its message carries the operation name.
  - Data graphs with shared nodes (e.g. a binary tree) → RPC/encoded. Its `href`/`id` keeps the links; literal styles duplicate the nodes.
- Verdict: use document/literal wrapped for most services.
- In Java: `@SOAPBinding(style, use, parameterStyle)`. The default is `DOCUMENT` + `LITERAL` + `WRAPPED`.
- JAX-WS does not support `encoded`. It was a JAX-RPC feature.

## JAX-WS

- JAX-WS = specification + API.
  - The spec guides engine builders: Apache CXF, Metro (the reference implementation, used by GlassFish).
  - The API gives developers annotations and classes for providers and consumers.
  - At runtime the engine reads the annotations and does the work: WSDL, (un)marshalling, dispatching.
- Today it is **Jakarta XML Web Services**: 3.0 (Jakarta EE 9), 4.0 (Jakarta EE 10).
- **SEI** (Service Endpoint Interface) → the Java interface of a `portType`.
- **Implementation bean** → the class that implements the SEI.

| Annotation | Purpose | Main attributes |
|---|---|---|
| `@WebService` | Marks an SEI or its implementation | `name`, `targetNamespace`, `endpointInterface`¹, `serviceName`¹, `portName`¹, `wsdlLocation` |
| `@WebMethod` | Renames or hides an operation | `operationName`, `action`, `exclude` |
| `@WebParam` | Names a parameter (default `arg0`) | `name`, `mode` (`IN`, `OUT`, `INOUT`), `header` |
| `@WebResult` | Names the return value (default `return`) | `name`, `header` |
| `@Oneway` | Fire-and-forget operation | — |
| `@SOAPBinding` | Binding style | `style`, `use`, `parameterStyle` |
| `@RequestWrapper` / `@ResponseWrapper` | Wrapper beans of a wrapped operation | `localName`, `targetNamespace`, `className` |
| `@WebFault` | Maps an exception to a `wsdl:fault` | `name`, `targetNamespace`, `faultBean` |
| `@BindingType` | SOAP 1.1 or SOAP 1.2 | `value` |
| `@HandlerChain` | Attaches JAX-WS handlers | `file` |
| `@MTOM` | Sends binary data as optimized attachments | `enabled`, `threshold` |

- ¹ Only on the implementation class, never on the SEI.
- Other APIs:
  - `Endpoint.publish(address, implementor)` → standalone server.
  - `Service` + `getPort(...)` → typed client proxy.
  - `BindingProvider` → set the endpoint address or timeouts through the request context.
  - `Dispatch<T>` (client) and `Provider<T>` + `@WebServiceProvider` (server) → raw XML messages.
  - Handlers: `SOAPHandler` (whole message, headers) and `LogicalHandler` (payload only).
  - Async client: polling (`Response<T>`) or callback (`AsyncHandler<T>`).

## JAXB

- JAXB (now **Jakarta XML Binding**) maps Java ↔ XML in both directions.
- It is the default data binding of JAX-WS and CXF.
- Build-time tools:
  - **XJC** → XSD to Java (contract-first). Also generates `ObjectFactory` and `package-info.java`.
  - **schemagen** → Java to XSD (code-first).
- Runtime API:
  - `JAXBContext` → entry point, created for your classes.
  - `Marshaller` → Java to XML.
  - `Unmarshaller` → XML to Java.
- Main annotations: `@XmlRootElement`, `@XmlType(propOrder)`, `@XmlElement`, `@XmlAttribute`, `@XmlAccessorType`, `@XmlTransient`, `@XmlEnum`, `@XmlSchema` (in `package-info.java`).
- Only `@XmlRootElement` classes marshal directly. Otherwise wrap them in a `JAXBElement` via `ObjectFactory.createXxx(...)`.
- Binding files (`.xjb`) customize generation: package names, `globalBindings`, type adapters.
- `<xjc:simple/>` (simple binding mode) adds `@XmlRootElement` to types used by global elements. Example: [global.xjb](../jaxbxjc/src/main/xsd/global.xjb).

```java
JAXBContext ctx = JAXBContext.newInstance(Patient.class);

StringWriter xml = new StringWriter();
ctx.createMarshaller().marshal(patient, xml);                 // Java → XML

Patient copy = (Patient) ctx.createUnmarshaller()
        .unmarshal(new StringReader(xml.toString()));        // XML → Java
```

- Maven plugins:
  - `org.jvnet.jaxb2.maven2:maven-jaxb2-plugin` → old name, `javax` only. Used in [jaxbxjc/pom.xml](../jaxbxjc/pom.xml).
  - `org.jvnet.jaxb:jaxb-maven-plugin` → new name. 2.x for `javax`, 4.x for `jakarta` (JDK 11+). Goal `generate`.
  - `org.codehaus.mojo:jaxb2-maven-plugin` → goals `xjc` and `schemagen`.
- Workflow:
  - Create a Maven project.
  - Add the XSDs and an optional `.xjb`.
  - Configure the plugin.
  - Run `mvn generate-sources`.
  - Use the generated classes with `JAXBContext`.
- Since Java 11: add `jakarta.xml.bind:jakarta.xml.bind-api` plus a runtime (e.g. `org.glassfish.jaxb:jaxb-runtime`).

## Apache CXF

- Open-source services framework from the Apache Software Foundation.
- Named after the two projects it merged: **C**eltix + **X**Fire.
- Builds SOAP services (JAX-WS frontend) and REST services (JAX-RS frontend).
- Supports SOAP 1.1/1.2, WSDL 1.1, MTOM and many WS-* specs: WS-Addressing, WS-Policy, WS-ReliableMessaging, WS-Security, WS-SecurityPolicy, WS-Trust.
- Transports: HTTP(S) (servlet or embedded Jetty/Undertow), JMS, local.
- Data bindings: JAXB (default) and Aegis.
- Integrates with Spring and Spring Boot.
- Tools: `wsdl2java`, `java2ws`, WSDL validation, Maven plugins.

| Line | Java | Packages | Jakarta EE | Spring / Spring Boot |
|---|---|---|---|---|
| 4.2.x | 17+ | `jakarta.*` | 11 | 7 / 4 |
| 4.1.x | 17+ | `jakarta.*` | 10 | 6.2 / 3.4 |
| 3.6.x | 11+ | `javax.*` | — (Java EE 8) | 5 / 2 |

- Latest releases (Dec 2026): 4.2.5, 4.1.10, 3.6.14 → [download page](https://cxf.apache.org/download.html).
- Main artifacts (groupId `org.apache.cxf`):
  - `cxf-rt-frontend-jaxws` → JAX-WS frontend.
  - `cxf-rt-transports-http` → HTTP transport, includes `CXFServlet`.
  - `cxf-rt-transports-http-jetty` → embedded Jetty, when you don't use `CXFServlet`.
  - `cxf-spring-boot-starter-jaxws` → Spring Boot starter.
  - `cxf-rt-features-logging` → `LoggingFeature`.
  - `cxf-rt-ws-security` → WS-Security (WSS4J).

### Architecture

- **Bus** → backbone; registry of shared resources (extensions, interceptors, properties).
- **Frontend** → programming model: JAX-WS, JAX-RS, Simple, JavaScript.
- **Data binding** → XML ↔ Java (JAXB, Aegis).
- **Protocol binding** → SOAP 1.1/1.2 or pure XML.
- **Transport** → `Destination` on the server, `Conduit` on the client.
- **Interceptor chain** → each message passes through interceptors, ordered by phase.
- **Feature** → a bundle of interceptors that adds a capability (logging, WS-Addressing…).

### Code-First (Bottom-Up)

- Also called **Java-first**.
- Write the SEI: an interface annotated with `@WebService`.
- Write the implementation: `@WebService(endpointInterface = "...")`.
- Publish it (see [Publishing a Service](#publishing-a-service)).
- CXF generates the WSDL at runtime → `<address>?wsdl`.
- Optional: generate the WSDL at build time with `java2ws`.
- Without `@WebParam(name = ...)`, parameters appear as `arg0`, `arg1`…

```java
@WebService
public interface HelloService {                                // SEI → wsdl:portType
    @WebMethod
    @WebResult(name = "greeting")
    String sayHello(@WebParam(name = "name") String name);
}

@WebService(endpointInterface = "com.jyx.hello.HelloService",
            serviceName = "HelloService", portName = "HelloPort")
public class HelloServiceImpl implements HelloService {         // implementation bean
    @Override
    public String sayHello(String name) {
        return "Hello " + name;
    }
}
```

- CLI: `java2ws -wsdl -d ./resources com.jyx.hello.HelloService`.
  - `-wsdl` → WSDL, `-server` / `-client` → sample code, `-wrapperbean` → wrapper beans.
  - `-o` → WSDL file name, `-d` → resource folder, `-s` → source folder, `-cp` → classpath.
  - `-frontend jaxws|simple`, `-databinding jaxb|aegis`, `-soap12`.
- Maven: `org.apache.cxf:cxf-java2ws-plugin`, goal `java2ws`, phase `process-classes`.
  - Add `cxf-rt-frontend-jaxws` and `cxf-rt-frontend-simple` as plugin dependencies.
  - Output: `target/generated/wsdl/`.

```xml
<plugin>
  <groupId>org.apache.cxf</groupId>
  <artifactId>cxf-java2ws-plugin</artifactId>
  <version>${cxf.version}</version>
  <executions>
    <execution>
      <phase>process-classes</phase>
      <goals><goal>java2ws</goal></goals>
      <configuration>
        <className>com.jyx.hello.HelloService</className>
        <genWsdl>true</genWsdl>
      </configuration>
    </execution>
  </executions>
</plugin>
```

### Contract-First (Top-Down)

- Also called **WSDL-first**.
- Write the contract: XSD + WSDL.
- Generate Java with `wsdl2java` (CLI) or `cxf-codegen-plugin` (Maven).
- Implement the generated SEI.
- Publish the implementation.
- Clients generate their code from the same WSDL.
- Generated artifacts:
  - SEI from the `portType`. Don't edit it; it is regenerated on every build.
  - Service class from `wsdl:service`, with one `getXxxPort()` per port.
  - JAXB classes for the schema types, plus `ObjectFactory` and `package-info.java`.
  - One exception class per `wsdl:fault`.
  - On request: `-impl` (implementation skeleton), `-server` (server main), `-client` (client main), `-all` (everything).
- The package comes from the target namespace: `http://jyx.com/userProfile` → `com.jyx.userprofile`. Override it with `-p`.
- CLI: `wsdl2java -d src -p com.jyx.userprofile -impl -client UserProfile.wsdl`.
  - `-d` → output folder, `-p` → package (`[namespace=]package`).
  - `-impl`, `-server`, `-client`, `-all`, `-ant` → extra generated files.
  - `-b` → JAX-WS or JAXB binding file.
  - `-wsdlLocation` → WSDL location written into the generated service class.
  - `-validate` → validate the WSDL first.
  - `-exsh true` → also map implicit SOAP headers (declared only in the binding).
- Maven: `org.apache.cxf:cxf-codegen-plugin`, goal `wsdl2java`, phase `generate-sources`.
  - Without `wsdlOptions`, it reads every WSDL in `src/main/resources/wsdl`.
  - Output: `target/generated-sources/cxf` (change it with `sourceRoot`).

```xml
<plugin>
  <groupId>org.apache.cxf</groupId>
  <artifactId>cxf-codegen-plugin</artifactId>
  <version>${cxf.version}</version>
  <executions>
    <execution>
      <id>generate-sources</id>
      <phase>generate-sources</phase>
      <goals><goal>wsdl2java</goal></goals>
      <configuration>
        <wsdlOptions>
          <wsdlOption>
            <wsdl>${basedir}/src/main/resources/wsdl/UserProfile.wsdl</wsdl>
            <extraargs>
              <extraarg>-p</extraarg>
              <extraarg>com.jyx.userprofile</extraarg>
            </extraargs>
          </wsdlOption>
        </wsdlOptions>
      </configuration>
    </execution>
  </executions>
</plugin>
```

```java
@WebService(endpointInterface = "com.jyx.userprofile.UserProfilePortType")
public class UserProfileServiceImpl implements UserProfilePortType {
    @Override
    public UserProfile getUserProfile(String userName) {        // operation GetUserProfile
        UserProfile profile = new UserProfile();                // JAXB class from UserProfile.xsd
        // fill the profile
        return profile;
    }
}
```

### Code-First vs Contract-First

| | Code-first (bottom-up) | Contract-first (top-down) |
|---|---|---|
| Starts from | Java SEI + implementation | WSDL + XSD |
| WSDL | Generated (`?wsdl` or `java2ws`) | Hand-written source of truth |
| CXF tooling | `java2ws`, `cxf-java2ws-plugin` | `wsdl2java`, `cxf-codegen-plugin` |
| Metro tooling | `wsgen` | `wsimport` |
| Control over the XML | Low | Full |
| Getting started | Fast | Slower |
| Main risk | A code change silently changes the contract | Code must be regenerated when the contract changes |
| Best for | Exposing existing Java code, internal services | Shared or public contracts, many client languages |

### Publishing a Service

- **JAX-WS API**: simplest; runs on embedded Jetty (`cxf-rt-transports-http-jetty`).

  ```java
  Endpoint.publish("http://localhost:9000/hello", new HelloServiceImpl());
  ```

- **CXF factory bean**: more control (interceptors, features, data binding).

  ```java
  JaxWsServerFactoryBean factory = new JaxWsServerFactoryBean();
  factory.setServiceClass(HelloService.class);
  factory.setAddress("http://localhost:9000/hello");
  factory.setServiceBean(new HelloServiceImpl());
  factory.create();
  ```

- **Spring XML in a WAR**: declare the endpoint, then route requests through `CXFServlet`.

  ```xml
  <jaxws:endpoint id="hello" implementor="com.jyx.hello.HelloServiceImpl" address="/hello"/>
  ```

  - Namespace: `xmlns:jaxws="http://cxf.apache.org/jaxws"`.
  - Map `org.apache.cxf.transport.servlet.CXFServlet` to `/services/*` in `web.xml`.
  - A relative address sits under the servlet path → `http://host/app/services/hello`.
  - `/services` lists every published service and its WSDL.
- **Spring Boot**: see [Spring Boot](#spring-boot).

### Creating a Client

- **Generated service class** (from `wsdl2java -client` or `wsimport`):

  ```java
  UserProfilePortType port = new UserProfileService().getUserProfilePort();
  ```

- **CXF proxy factory**: reuses the server's SEI; no code generation.

  ```java
  JaxWsProxyFactoryBean factory = new JaxWsProxyFactoryBean();
  factory.setServiceClass(HelloService.class);
  factory.setAddress("http://localhost:9000/hello");
  HelloService client = (HelloService) factory.create();
  ```

- **Spring XML**: `<jaxws:client id="helloClient" serviceClass="com.jyx.hello.HelloService" address="http://localhost:9000/hello"/>`.
- Change the address at runtime:

  ```java
  ((BindingProvider) port).getRequestContext()
          .put(BindingProvider.ENDPOINT_ADDRESS_PROPERTY, "http://prod-host/services/hello");
  ```

- Async methods (`xxxAsync`): generate them with `-asyncMethods` or an `enableAsyncMapping` binding.
- Test without code: SoapUI, or Postman / IntelliJ HTTP Client posting a raw SOAP envelope.

### Spring Boot

- Dependency: `org.apache.cxf:cxf-spring-boot-starter-jaxws`.
- It registers `CXFServlet` on `/services/*`.
- Change the path with `cxf.path` (e.g. `cxf.path=/ws`).
- Publish each endpoint as a bean:

```java
// imports: org.apache.cxf.Bus, org.apache.cxf.jaxws.EndpointImpl, jakarta.xml.ws.Endpoint
@Configuration
public class WebServiceConfig {

    @Bean
    public Endpoint helloEndpoint(Bus bus) {
        EndpointImpl endpoint = new EndpointImpl(bus, new HelloServiceImpl());
        endpoint.publish("/hello");             // → http://localhost:8080/services/hello?wsdl
        return endpoint;
    }
}
```

- Match the versions:
  - Spring Boot 4.x → CXF 4.2.x.
  - Spring Boot 3.x → CXF 4.0.x / 4.1.x.
  - Spring Boot 1.5 / 2.x → CXF 3.x (`javax`).
- Spring Web Services (Spring-WS) is a different SOAP framework. CXF does not need its starter.

### Interceptors and Features

- Every message runs through an interceptor chain, ordered by phases.
- Main inbound phases: `RECEIVE` → `(PRE/USER/POST)_STREAM` → `READ` → `(PRE/USER/POST)_PROTOCOL` → `UNMARSHAL` → `(PRE/USER/POST)_LOGICAL` → `PRE_INVOKE` → `INVOKE` → `POST_INVOKE`.
- Main outbound phases: `SETUP` → `(PRE/USER/POST)_LOGICAL` → `PREPARE_SEND` → `PRE_STREAM` → `PRE_PROTOCOL` → `WRITE` → `MARSHAL` → `(USER/POST)_PROTOCOL` → `(USER/POST)_STREAM` → `SEND`.
- Faults use separate chains: out-fault on the server, in-fault on the client.

```java
public class AuditInterceptor extends AbstractPhaseInterceptor<Message> {

    public AuditInterceptor() {
        super(Phase.RECEIVE);                   // the phase it runs in
    }

    @Override
    public void handleMessage(Message message) {
        // read headers, log, validate…
    }
}
```

- Register an interceptor:
  - Annotation on the SEI or implementation: `@InInterceptors(interceptors = "com.jyx.AuditInterceptor")`, `@OutInterceptors`.
  - On an endpoint: `endpoint.getInInterceptors().add(new AuditInterceptor())`.
  - On a client: `ClientProxy.getClient(port).getOutInterceptors().add(...)`.
  - In Spring XML: `<jaxws:inInterceptors>` inside `<jaxws:endpoint>` or `<jaxws:client>`.
  - Globally: `bus.getInInterceptors().add(...)`.
- A feature bundles interceptors to add a capability to a server, client or bus.
- Logging: `org.apache.cxf.ext.logging.LoggingFeature` (artifact `cxf-rt-features-logging`).
  - The old `org.apache.cxf.feature.LoggingFeature` is removed in CXF 4.2.
  - Enable it with `@Features(features = "org.apache.cxf.ext.logging.LoggingFeature")`, `factory.getFeatures().add(new LoggingFeature())` or `<jaxws:features>`.
- Standard JAX-WS handlers (`SOAPHandler`, `LogicalHandler`) also work in CXF.
- WS-Security: WSS4J interceptors (`WSS4JInInterceptor`, `WSS4JOutInterceptor`) for UsernameToken, signature and encryption.
- MTOM: `@MTOM` on the implementation, or the `mtom-enabled` endpoint property.

## Metro (JAX-WS RI)

- Metro = the JAX-WS reference implementation (JAX-WS RI) + WSIT (WS-* interoperability, e.g. with .NET).
- Part of the GlassFish project, but also runs on its own.
- Now an Eclipse EE4J project: [eclipse-ee4j.github.io/metro-jax-ws](https://eclipse-ee4j.github.io/metro-jax-ws/).
- The old [javaee.github.io](https://javaee.github.io/metro-jax-ws/) site stops at 2.3.1 (`javax`).
- Maven: `jakarta.xml.ws:jakarta.xml.ws-api` + `com.sun.xml.ws:jaxws-rt` (4.0.x).
- **wsimport** → WSDL to Java: SEI, service class, JAXB types.
  - Options: `-d`, `-s`, `-keep`, `-p`, `-b`, `-wsdllocation`, `-clientjar`.
  - Example: `wsimport -keep -p com.jyx.client http://localhost:8080/services/hello?wsdl`.
- **wsgen** → endpoint class to portable artifacts, plus a WSDL with `-wsdl`.
  - Options: `-cp`, `-d`, `-s`, `-r`, `-wsdl`, `-servicename`, `-portname`.
- Maven plugin: `com.sun.xml.ws:jaxws-maven-plugin`, goals `wsimport` and `wsgen`.
- Deployment: WAR with `WEB-INF/sun-jaxws.xml` and `WSServlet` (not portable), or `Endpoint.publish`.
- CXF equivalents: `wsimport` ≈ `wsdl2java`, `wsgen` ≈ `java2ws`.

<!-- ## IntelliJ IDEA Support

- Requires IntelliJ IDEA **Ultimate** and the plugin **Jakarta EE: Web Services (JAX-WS)**.
- New project: File | New | Project → Jakarta EE → dependency "XML Web Services (JAX-WS)".
- WSDL → Java: Tools | XML WebServices and WSDL | Generate Java Code From WSDL…
- Java → WSDL: caret on the class name → Tools | XML WebServices and WSDL | Generate WSDL From Java Code…
- Built-in engines: GlassFish / JAX-WS 2.x RI / Metro, and Apache Axis.
- CXF is not a built-in engine → generate code with the CXF Maven plugins.
- Other engines: Settings → Tools | Web Services → path to the engine.
- XSD → Java (XJC): open the `.xsd`, then Find Action (`Ctrl+Shift+A`) → "JAXB".
  - Options: output path, package prefix, package-level annotations (`package-info.java`), external binding file.
- Java → XSD (schemagen): open the class, then the "Generate XML Schema From Java Using JAXB" action.
- Tools | XML WebServices and WSDL | Monitor SOAP Messages → for Apache Axis services.
- Community edition: use the Maven plugins and an external tester (SoapUI, Postman). -->

## javax vs jakarta

| `javax` (Java EE 8, JDK ≤ 10) | `jakarta` (Jakarta EE 9+) |
|---|---|
| `javax.jws.*` | `jakarta.jws.*` |
| `javax.xml.ws.*` | `jakarta.xml.ws.*` |
| `javax.xml.bind.*` | `jakarta.xml.bind.*` |
| `javax.xml.soap.*` (SAAJ) | `jakarta.xml.soap.*` |
| Binding files: `http://java.sun.com/xml/ns/jaxb`, `version="2.0"` | `https://jakarta.ee/xml/ns/jaxb`, `version="3.0"` |
| CXF 3.x, `maven-jaxb2-plugin` | CXF 4.x, `jaxb-maven-plugin` 4.x |

- JDK 11 removed JAX-WS, JAXB, SAAJ and their tools (`wsimport`, `wsgen`, `xjc`, `schemagen`): [JEP 320](https://openjdk.org/jeps/320).
- They had been deprecated since Java 9.
- Fix: add them as Maven dependencies.
- Never mix both namespaces in one project.

## Glossary

- **SEI** → Service Endpoint Interface; the Java interface of a `portType`.
- **SIB** → Service Implementation Bean; the class that implements the SEI.
- **WSDL** → Web Services Description Language; the SOAP contract.
- **XSD** → XML Schema Definition; structure and validation rules.
- **SOAP** → XML messaging protocol: Envelope, Header, Body, Fault.
- **UDDI** → registry to publish and discover services; rarely used today.
- **WS-I Basic Profile** → interoperability rules for SOAP and WSDL.
- **Marshalling / unmarshalling** → Java to XML / XML to Java.
- **Stub / proxy** → client object that turns method calls into SOAP messages.
- **MTOM** → sends binary data as optimized attachments.
- **WSS4J** → Apache library behind CXF's WS-Security.
- **Bus** → CXF's registry of shared resources and configuration.

## Hands-On in This Repo

- [XML-handsOn/](../XML-handsOn/) → XML documents, XSDs and WSDLs (Patient, Catalogue, GolfCountryClub, Invoice, PhoneBanking, SpaceWarGame).
- [WSDL/](../WSDL/) → `UserProfile.wsdl` + `UserProfile.xsd`, a document/literal wrapped contract.
- [jaxbxjc/](../jaxbxjc/) → XJC with `maven-jaxb2-plugin` (`Patient.xsd`, `Employee.xsd`, `global.xjb`).
- [apache-cfx/soap-service/](../apache-cfx/soap-service/) → Spring Boot starter project with `cxf-spring-boot-starter-jaxws`.

<!-- ## Sources

- [GeeksforGeeks – Java Web Services](https://www.geeksforgeeks.org/java/java-web-services/)
- [JetBrains – Java EE / Jakarta EE in IntelliJ IDEA](https://www.jetbrains.com/help/idea/java-ee.html)
  - [Web services](https://www.jetbrains.com/help/idea/web-services.html), [Web service clients](https://www.jetbrains.com/help/idea/web-service-clients.html), [Generate Java from XML Schema using JAXB](https://www.jetbrains.com/help/idea/generate-java-from-xml-schema-using-jaxb-dialog.html)
- [DigitalOcean – Java Web Services Tutorial](https://www.digitalocean.com/community/tutorials/java-web-services-tutorial)
- [IBM Developer – Which style of WSDL should I use?](https://developer.ibm.com/articles/ws-whichwsdl/)
- [Metro JAX-WS](https://javaee.github.io/metro-jax-ws/) → now [Eclipse Metro JAX-WS](https://eclipse-ee4j.github.io/metro-jax-ws/)
  - [Users Guide](https://javaee.github.io/metro-jax-ws/doc/user-guide/ch03.html), [Tools](https://javaee.github.io/metro-jax-ws/doc/user-guide/ch04.html)
- [Apache CXF – Overview](https://cxf.apache.org/docs/overview.html)
  - [Developing a Service](https://cxf.apache.org/docs/developing-a-service.html), [Developing a Consumer](https://cxf.apache.org/docs/developing-a-consumer.html), [A simple JAX-WS service](https://cxf.apache.org/docs/a-simple-jax-ws-service.html)
  - [WSDL to Java](https://cxf.apache.org/docs/wsdl-to-java.html), [Java to WS](https://cxf.apache.org/docs/java-to-ws.html), [cxf-codegen-plugin](https://cxf.apache.org/docs/maven-cxf-codegen-plugin-wsdl-to-java.html), [java2ws plugin](https://cxf.apache.org/docs/maven-java2ws-plugin.html)
  - [JAX-WS Configuration](https://cxf.apache.org/docs/jax-ws-configuration.html), [Servlet Transport](https://cxf.apache.org/docs/servlet-transport.html), [Spring Boot](https://cxf.apache.org/docs/springboot.html)
  - [Architecture](https://cxf.apache.org/docs/cxf-architecture.html), [Interceptors](https://cxf.apache.org/docs/interceptors.html), [Features](https://cxf.apache.org/docs/features.html), [Downloads](https://cxf.apache.org/download.html)
- [JEP 320 – Remove the Java EE and CORBA Modules](https://openjdk.org/jeps/320)
- [jaxb-tools (jaxb-maven-plugin)](https://github.com/highsource/jaxb-tools) -->
