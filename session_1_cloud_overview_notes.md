# Lecture Notes: Cloud Computing Overview, Service Models, Infrastructure & Provider Comparison

## 1. Session Blueprint & Pedagogical Framing

This 50-minute instructional session introduces foundational cloud computing paradigms, architectural service abstractions, infrastructure deployment topologies, and hyperscaler provider ecosystems. Designed for computer science and engineering students, this session establishes the theoretical and practical framework required for modern cloud engineering, distributed application design, and DevOps practices.

### 50-Minute Class Time Allocation

* **00:00–00:10 | Module 1: Foundations & The NIST Definition**: Core characteristics of cloud computing versus traditional legacy hosting.
* **00:10–00:25 | Module 2: Cloud Service Models & Architectural Abstraction**: In-depth analysis of Infrastructure as a Service (IaaS), Platform as a Service (PaaS), Software as a Service (SaaS), and the Shared Responsibility Security Model.
* **00:25–00:35 | Module 3: Cloud Infrastructure Deployment Models**: Comparative breakdown of Public, Private, Hybrid, Community, and Multi-Cloud architectures.
* **00:35–00:45 | Module 4: Hyperscaler Ecosystem Comparison (AWS vs. Azure vs. GCP)**: Service mapping across compute, storage, database, identity, and serverless pillars.
* **00:45–00:50 | Module 5: Practical Synthesis, Architectural Scenario & Q&A**: Real-world migration scenario walkthrough and review questions.

---

## 2. Cloud Computing Fundamentals & The NIST Framework

Cloud computing represents a paradigm shift from capital-intensive, physical IT infrastructure to on-demand, utility-based virtual computing resources. Rather than acquiring, racking, powering, and maintaining physical servers, organizations consume virtualized resources delivered over standard network protocols.

### The NIST SP 800-145 Formal Standard

According to the National Institute of Standards and Technology (NIST Special Publication 800-145), cloud computing is formally defined as:

> *"A model for enabling ubiquitous, convenient, on-demand network access to a shared pool of configurable computing resources (e.g., networks, servers, storage, applications, and services) that can be rapidly provisioned and released with minimal management effort or service provider interaction."*

### The Five Essential Characteristics

To qualify as true cloud computing, an infrastructure implementation must satisfy all five essential characteristics outlined by NIST:

1. **On-Demand Self-Service**: Consumers provision computing capabilities—such as server compute time, network interfaces, and storage—automatically via API, CLI, or web console, without requiring manual human intervention from the cloud service provider (CSP).
2. **Broad Network Access**: Capabilities are accessible over standard network mechanisms (primarily TCP/IP and HTTPS) and available across heterogeneous thin or thick client platforms (e.g., workstations, laptops, mobile devices, and automated microservice API clients).
3. **Resource Pooling**: Physical and virtual resources are pooled to serve multiple consumers using a multi-tenant model. Physical hardware location is dynamically assigned and reassigned according to demand, providing location independence where users specify high-level parameters (such as Region or Availability Zone) rather than exact physical server racks.
4. **Rapid Elasticity**: Cloud resources scale elastically—both horizontally (out/in) and vertically (up/down)—in response to fluctuating workload demands. To the consumer, available provisioning capacity appears virtually infinite.
5. **Measured Service**: Metered resource allocation enables automatic control, optimization, and transparent reporting. Metering capabilities track metrics such as compute hours, bandwidth consumed, active storage volume (GB/TB per month), and active user accounts for pay-as-you-go billing.

---

## 3. Cloud Service Models (IaaS, PaaS, SaaS) & Shared Responsibility

Cloud service offerings are categorized into three primary architectural abstractions, each reflecting a different level of operational control, infrastructure management, and developer effort.

```
On-Premises         IaaS                PaaS                SaaS
+-------------+     +-------------+     +-------------+     +-------------+
| Application |     | Application |     | Application |     | Application | (Managed by Provider)
| Data        |     | Data        |     | Data        |     | Data        | (Managed by Provider)
| Runtime     |     | Runtime     |     | Runtime     | (M) | Runtime     | (Managed by Provider)
| Middleware  |     | Middleware  |     | Middleware  | (M) | Middleware  | (Managed by Provider)
| OS          |     | OS          |     | OS          | (M) | OS          | (Managed by Provider)
| Virtualization    | Virtualization(M) | Virtualization(M) | Virtualization(M)
| Servers     |     | Servers     | (M) | Servers     | (M) | Servers     | (Managed by Provider)
| Storage     |     | Storage     | (M) | Storage     | (M) | Storage     | (Managed by Provider)
| Networking  |     | Networking  | (M) | Networking  | (M) | Networking  | (Managed by Provider)
+-------------+     +-------------+     +-------------+     +-------------+
(User Manages All)   (M = Managed by Cloud Provider)
```

### 1. Infrastructure as a Service (IaaS)

IaaS provides fundamental, raw computing building blocks over the internet. The provider virtualizes physical hardware, offering virtual machines (VMs), raw block or object storage, and software-defined networking (VPCs, firewalls, routers).

* **User Responsibility**: Installing and patching operating systems, configuring network routing and firewalls, managing middleware, application runtime environments, system databases, code deployment, and data security.
* **Provider Responsibility**: Physical data center facilities, hardware maintenance, hypervisor abstraction, and physical network fabric.
* **Industry Examples**: AWS EC2, Google Compute Engine (GCE), Azure Virtual Machines, DigitalOcean Droplets.
* **Primary Use Case**: Legacy application migration ("lift-and-shift"), custom operating system kernel requirements, high-performance computing clusters, and granular network architecture customization.

### 2. Platform as a Service (PaaS)

PaaS abstracts away underlying operating system administration, runtime configuration, and hardware management, providing developers with a pre-configured environment to write, test, and deploy application code.

* **User Responsibility**: Application source code, application configuration settings, and database schema/data management.
* **Provider Responsibility**: Operating system provisioning, security patching, runtime engine maintenance (e.g., Python, Node.js, Java, .NET), middleware, auto-scaling logic, hardware capacity, and networking.
* **Industry Examples**: AWS Elastic Beanstalk, Azure App Service, Google App Engine, Heroku.
* **Primary Use Case**: Rapid web application development, microservices deployment, API backends, and reducing operational overhead for software engineering teams.

### 3. Software as a Service (SaaS)

SaaS delivers fully operational, end-user software applications hosted and managed entirely by a third-party vendor, accessed via web browser interfaces or API endpoints.

* **User Responsibility**: User identity access management (IAM credentials), organization data input, and application settings.
* **Provider Responsibility**: Complete application stack, security, patching, database management, high availability, disaster recovery, and infrastructure scaling.
* **Industry Examples**: Microsoft 365, Salesforce, Google Workspace, Dropbox, Zoom.
* **Primary Use Case**: Enterprise productivity, CRM, ERP, team collaboration, and standard business utilities where custom development adds no strategic value.

### Comparative Architectural Matrix

| Architectural Layer | On-Premises Data Center | Infrastructure as a Service (IaaS) | Platform as a Service (PaaS) | Software as a Service (SaaS) |
| :--- | :--- | :--- | :--- | :--- |
| **Applications** | Managed by Customer | Managed by Customer | Managed by Customer | Managed by Vendor |
| **Data & Access** | Managed by Customer | Managed by Customer | Managed by Customer | Managed by Customer / Vendor |
| **Runtime Environment** | Managed by Customer | Managed by Customer | Managed by Vendor | Managed by Vendor |
| **Middleware** | Managed by Customer | Managed by Customer | Managed by Vendor | Managed by Vendor |
| **Operating System (OS)** | Managed by Customer | Managed by Customer | Managed by Vendor | Managed by Vendor |
| **Virtualization / Hypervisor**| Managed by Customer | Managed by Vendor | Managed by Vendor | Managed by Vendor |
| **Physical Servers** | Managed by Customer | Managed by Vendor | Managed by Vendor | Managed by Vendor |
| **Storage Subsystem** | Managed by Customer | Managed by Vendor | Managed by Vendor | Managed by Vendor |
| **Networking Hardware** | Managed by Customer | Managed by Vendor | Managed by Vendor | Managed by Vendor |

### The Shared Responsibility Model

Security and compliance in cloud environments operate under a strict dual-custody framework known as the **Shared Responsibility Model**.

```
+-------------------------------------------------------------------------+
|                  CUSTOMER RESPONSIBILITY (Security IN the Cloud)         |
|  - Customer Data Management & Encryption (At-rest / In-transit)         |
|  - User Identity, Role-Based Access Control (IAM) & Authentication      |
|  - Application Code Security, API Protection & Business Logic          |
|  - Operating System Configuration, Guest Firewall Rules & Patching     |
+-------------------------------------------------------------------------+
========================= DEMARCATION BOUNDARY ============================
+-------------------------------------------------------------------------+
|                  PROVIDER RESPONSIBILITY (Security OF the Cloud)        |
|  - Hypervisor Isolation & Virtualization Security                       |
|  - Host OS, Physical Hardware, Storage Arrays & Switching Infrastructure|
|  - Global Data Center Physical Security, Power, Cooling & Facilities     |
|  - Edge Network Infrastructure, DDoS Mitigation Fabric & Backbone Routing|
+-------------------------------------------------------------------------+
```

* **Security OF the Cloud**: The cloud provider assumes responsibility for protecting the underlying global infrastructure that runs all offered services—comprising physical data centers, host hardware, hypervisors, facilities, power, cooling, and foundational networking.
* **Security IN the Cloud**: The customer retains accountability for configuring and securing everything deployed within the cloud tenant—including guest operating systems, application code, database security configurations, identity management, access privileges, network firewall rules, and data encryption (at-rest and in-transit).

---

## 4. Cloud Infrastructure Deployment Models

Cloud deployment models define the governance, access boundaries, physical location, and multitenancy structure of the hosting environment.

### 1. Public Cloud

Public clouds are owned and operated by third-party hyperscalers who partition and pool physical infrastructure across millions of global tenants.

* **Characteristics**: Multi-tenant architecture, public internet access, pay-as-you-go operational expenditure (OpEx) model, near-infinite scale.
* **Key Advantage**: Zero upfront capital expenditure (CapEx), rapid elasticity, and global footprint.
* **Trade-off**: Multi-tenant resource contention risks ("noisy neighbors"), strict dependence on internet connectivity, potential compliance restrictions for sensitive data.

### 2. Private Cloud

Private clouds are dedicated exclusively to a single enterprise or business organization, hosted either on-premises within a proprietary data center or off-premises at a dedicated co-location facility.

* **Characteristics**: Single-tenant infrastructure, localized control, strict perimeter network isolation.
* **Key Advantage**: Full hardware control, predictable performance, custom regulatory and compliance isolation (e.g., HIPAA, GDPR, PCI-DSS).
* **Trade-off**: Significant upfront CapEx for hardware/licenses, ongoing maintenance and staffing costs, limited elasticity bound by physical hardware capacity.

### 3. Hybrid Cloud

Hybrid cloud integrates public and private cloud environments with orchestrated data, network, and application workload portability (e.g., using AWS Outposts, Azure Arc, or Google Anthos/Distributed Cloud).

* **Characteristics**: Interconnected infrastructure via dedicated encrypted VPN tunnels or private fiber interconnects (e.g., AWS Direct Connect, Azure ExpressRoute).
* **Key Advantage**: "Cloud bursting" capabilities (running steady baseline workloads on-premise while scaling peak demand into public cloud), legacy system preservation while modernizing.
* **Trade-off**: Operational complexity, complex multi-site networking, identity synchronization requirements.

### 4. Multi-Cloud & Community Cloud

* **Multi-Cloud**: The deployment of independent services across two or more distinct public cloud providers (e.g., utilizing AWS for compute, GCP for BigQuery analytics, and Azure for Active Directory). Multi-cloud architectures mitigate vendor lock-in and optimize feature selection.
* **Community Cloud**: Shared cloud infrastructure provisioned for exclusive use by a specific community of organizations with shared security, compliance, or mission requirements (e.g., U.S. FedRAMP government clouds).

### Comparative Deployment Topology Table

| Metric / Dimension | Public Cloud | Private Cloud | Hybrid Cloud | Multi-Cloud |
| :--- | :--- | :--- | :--- | :--- |
| **Tenancy Model** | Multi-tenant | Single-tenant | Mixed (Single & Multi) | Multi-tenant across providers |
| **Capital Cost (CapEx)** | Zero (100% OpEx) | High upfront CapEx | Moderate-to-High | Zero CapEx (OpEx focus) |
| **Scalability & Elasticity** | Virtually Infinite | Restricted by hardware | High (Cloud Bursting) | Maximum elasticity & redundancy |
| **Security & Compliance Control** | Shared / Provider-managed | Complete internal control | Granular per workload | Variable across CSP portals |
| **Maintenance Burden** | Managed by Provider | Fully Internal IT Team | Shared Operations | High operational complexity |

---

## 5. Major Cloud Providers Architectural Comparison (AWS vs. Azure vs. GCP)

The global cloud market is dominated by three major hyperscale providers: **Amazon Web Services (AWS)**, **Microsoft Azure**, and **Google Cloud Platform (GCP)**. While each platform delivers equivalent core capabilities, their service taxonomies, architectural strengths, and terminology differ.

### Core Service Pillar Mapping

| Core Technical Pillar | Amazon Web Services (AWS) | Microsoft Azure | Google Cloud Platform (GCP) |
| :--- | :--- | :--- | :--- |
| **Virtual Compute Machines** | Virtual Private Cloud (EC2) | Azure Virtual Machines | Compute Engine (GCE) |
| **Container Orchestration** | Elastic Kubernetes Service (EKS) | Azure Kubernetes Service (AKS) | Google Kubernetes Service (GKE) |
| **Object Storage** | Simple Storage Service (S3) | Azure Blob Storage | Cloud Storage |
| **Block Storage** | Elastic Block Store (EBS) | Azure Managed Disks | Compute Engine Persistent Disk |
| **Relational Database** | Relational Database Service (RDS) | Azure SQL Database / Managed Inst.| Cloud SQL |
| **NoSQL Database** | DynamoDB | Cosmos DB | Cloud Firestore / Bigtable |
| **Serverless Functions** | AWS Lambda | Azure Functions | Cloud Functions / Cloud Run |
| **Identity & Access Control** | AWS IAM | Microsoft Entra ID (Azure AD) | Google Cloud IAM |
| **Virtual Private Network** | Virtual Private Cloud (VPC) | Azure Virtual Network (VNet) | Google VPC (Global VPC) |

### Hyperscaler Architectural Differentiators

1. **Amazon Web Services (AWS)**: The pioneer and market leader. Known for its massive depth of specialized services (200+ native products), global region coverage, mature ecosystem, and comprehensive IAM fine-grained permission control.
2. **Microsoft Azure**: Seamlessly integrated with enterprise Windows environments, Active Directory (Entra ID), and enterprise licensing agreements. Strongest footprint in enterprise hybrid deployments and Windows Server workloads.
3. **Google Cloud Platform (GCP)**: Renowned for world-class data engineering, advanced machine learning (TensorFlow/Vertex AI), high-speed global private network backbone, and native container orchestration leadership (originator of Kubernetes).

---

## 6. Worked Practical Architectural Scenario

### E-Commerce Workload Modernization

**Context**: A traditional retail company operates a legacy monolithic e-commerce application consisting of a web server, application server, and SQL database hosted on physical on-premises hardware. During peak holiday sales, server hardware bottlenecks cause system crashes.

#### Proposed Hybrid/IaaS Cloud Architecture Solution

```
                         [ PUBLIC INTERNET ]
                                  |
                   [ AWS Route 53 / Azure Traffic Manager ]
                                  |
                [ CloudFront CDN / Azure Front Door ]
                                  |
                   [ Elastic Load Balancer (ALB) ]
                                  |
        +-------------------------+-------------------------+
        |                                                   |
[ Auto Scaling Group ]                             [ Auto Scaling Group ]
[ EC2 Web Server Subnet A ]                       [ EC2 Web Server Subnet B ]
        |                                                   |
        +-------------------------+-------------------------+
                                  |
            [ Relational Database Service (RDS Multi-AZ) ]
            [ Primary DB Zone A ] <---> [ Standby DB Zone B ]
                                  |
         (Encrypted IPsec VPN / Direct Connect Fiber Link)
                                  |
                 [ On-Premises Mainframe / Legacy ERP ]
```

1. **Static Content Delivery**: Static assets (images, CSS, JavaScript) are offloaded to an object storage bucket (**AWS S3 / Azure Blob**) paired with a Content Delivery Network (**AWS CloudFront**), eliminating server load for static files.
2. **Scalable Compute Tier**: Web and application logic are migrated to virtual machine scale sets (**AWS EC2 Auto Scaling / Azure VM Scale Sets**) behind an Application Load Balancer (ALB). When CPU utilization exceeds 70%, automated rules provision additional VM instances in seconds.
3. **Managed Database Tier**: The database is migrated to a managed relational database (**AWS RDS Multi-AZ / Azure SQL**), automating daily backups, security patching, and failover replication across physical data centers.
4. **Hybrid Enterprise Interconnect**: Sensitive customer data records remain secured on-premises, connected to the cloud private network via a dedicated encrypted fiber pipeline (**AWS Direct Connect / Azure ExpressRoute**).

---

## 7. Session Assessment & Self-Check Discussion Questions

### Short-Answer Review Questions

1. **Question**: Explain how the NIST characteristic of *Resource Pooling* enables cloud providers to achieve economies of scale.
   * **Answer**: Resource pooling allows cloud providers to serve multiple tenants using shared physical hardware infrastructure. By aggregating diverse customer workload patterns (whose peak usage hours differ), providers maximize physical server CPU/RAM utilization and reduce idle hardware waste, enabling lower per-unit resource pricing.
2. **Question**: Under the Shared Responsibility Model, who is responsible for patching a guest operating system on an IaaS virtual machine versus a PaaS App Service?
   * **Answer**: In an IaaS model, the customer is fully responsible for configuring, updating, and applying security patches to the guest OS. In a PaaS model, the cloud provider manages and patches the underlying operating system automatically.
3. **Question**: What is the primary difference between a Hybrid Cloud and a Multi-Cloud deployment?
   * **Answer**: A Hybrid Cloud connects a private (on-premises) infrastructure with a public cloud provider. A Multi-Cloud deployment utilizes services across two or more separate public cloud providers (e.g., AWS and GCP) to avoid vendor lock-in or leverage specific vendor strengths.

### Classroom Discussion Scenario

* **Discussion Prompt**: A healthcare startup wants to deploy an AI-driven medical imaging application. They require full control over OS security packages, strict data compliance isolation, and instantaneous processing speed. Should they choose IaaS or PaaS? Public or Private Cloud?
* **Teaching Focus**: Guide students to analyze the trade-offs: IaaS provides the required OS-level security customization; a Private or Hybrid Cloud ensures compliance isolation, while a Public Cloud provides scalable GPU compute for AI model training.
