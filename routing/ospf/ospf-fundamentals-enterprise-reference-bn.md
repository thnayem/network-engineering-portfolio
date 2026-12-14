# OSPF: শূন্য থেকে Enterprise Networking
## Beginner-to-Advanced এবং Advanced বাংলা Learning Guide

**বাংলা ব্যাখ্যা | NOC Fundamentals | Multi-vendor Configuration | Troubleshooting | Enterprise Design**

এই Markdown Guide-টি দুইটি বড় Learning Section-এ সাজানো: **Section A: Beginner to Advanced** এবং **Section B: Advanced OSPF & Enterprise Engineering**। প্রথম Section একেবারে নতুন NOC Engineer-এর জন্য ভিত্তি থেকে ধাপে ধাপে OSPF শেখাবে। দ্বিতীয় Section-এ থাকবে Multi-vendor Deployment, Route Control, GRE/IPsec, গভীর Troubleshooting এবং Enterprise Design। প্রতিটি গুরুত্বপূর্ণ বিষয়ের সঙ্গে সহজ ব্যাখ্যা, বাস্তব উদাহরণ, Configuration, Command এবং Output কীভাবে বুঝতে হবে তা আলোচনা করা হয়েছে।

> **গুরুত্বপূর্ণ:** এখানে ব্যবহৃত IP, Router ID, Interface ও Topology উদাহরণগুলো Lab-এর জন্য। এগুলো সরাসরি Production Network-এ ব্যবহার করবেন না। Vendor, device model এবং software release অনুযায়ী command ও feature support যাচাই করতে হবে। Live network-এ পরিবর্তনের আগে backup, impact assessment এবং rollback plan রাখুন।

![A4 OSPF topology: Head Office connected to three branches](./ospf-three-branch-a4-topology.svg)

**Topology বুঝুন:** একটি Head Office Router এবং তিনটি Branch Router-এর উদাহরণ। প্রতিটি Router-এর আলাদা Router ID ও LAN Prefix রয়েছে। এই Learning Diagram-এ সব Router Link Area 0-তে দেখানো হয়েছে।

---

## এই গাইড কীভাবে পড়বেন

- একেবারে নতুন হলে Chapter 1 থেকে ধারাবাহিকভাবে পড়ুন।
- আগে OSPF configure করে থাকলে Neighbor State, LSA, Area Type এবং Troubleshooting অংশে বেশি সময় দিন।
- Command মুখস্থ করার আগে প্রতিটি command কী তথ্য দেখায় এবং সেই তথ্য দিয়ে পরের সিদ্ধান্ত কীভাবে নেবেন, তা বোঝার চেষ্টা করুন।
- Cisco IOS, Juniper Junos, MikroTik RouterOS 6/7 এবং Huawei VRP-এর উদাহরণগুলো আলাদা আলাদা Router-এর জন্য। সব Configuration এক Router-এ একসঙ্গে প্রয়োগ করবেন না।

## সূচিপত্র

### Section A — Beginner to Advanced

1. Networking ও Routing-এর ভিত্তি
2. OSPF কী এবং কেন ব্যবহার করা হয়
3. OSPF কীভাবে কাজ করে
4. OSPF Packet Types
5. Neighbor States
6. Router ID, Area ও Router Roles
7. DR ও BDR Election
8. LSA Type 1–7
9. OSPF Area Types
10. Virtual Link
11. Cost, Path Selection ও ECMP
12. OSPF Network Types
13. OSPFv2 ও OSPFv3
### Section B — Advanced OSPF & Enterprise Engineering

14. Redistribution, Default Route ও Summarization
15. Authentication ও Operational Security
16. Multi-vendor Configuration
17. NOC Troubleshooting Playbook
18. OSPF over GRE এবং GRE over IPsec
19. Enterprise Design ও Change Management
20. Lab Practice ও Learning Checklist
21. গুরুত্বপূর্ণ Glossary

---

# Section A — Beginner to Advanced

এই অংশটি তাদের জন্য, যারা Networking-এর Basic জানেন অথবা NOC-তে নতুন কাজ শুরু করেছেন। এখানে Routing-এর ভিত্তি থেকে OSPF Neighbor, LSA, Area এবং Multi-vendor Configuration পর্যন্ত ধাপে ধাপে এগোনো হবে।

# 1. Networking ও Routing-এর ভিত্তি

OSPF বোঝার আগে কয়েকটি বিষয় পরিষ্কার থাকা দরকার।

### 1.1 Network কী?

Network হলো একাধিক Device-এর মধ্যে যোগাযোগের ব্যবস্থা। যেমন একটি Office-এ Computer, Printer, Server, IP Phone এবং Router পরস্পরের সঙ্গে যোগাযোগ করে।

### 1.2 IP Address কী?

IP Address হলো Network-এ একটি Interface-এর Logical Address। যেমন:

- Router A: 192.168.10.1/24
- PC: 192.168.10.10/24
- Server: 192.168.20.10/24

এখানে /24 হলো Prefix Length। এর অর্থ প্রথম ২৪ Bit Network অংশ নির্দেশ করে।

### 1.3 Router কী করে?

একটি Router এক Network থেকে অন্য Network-এ Packet পাঠানোর জন্য উপযুক্ত পথ নির্বাচন করে। এই সিদ্ধান্ত নেওয়ার জন্য Router তার Routing Table ব্যবহার করে।

### 1.4 Routing Table কী?

Routing Table হলো Router-এর জানা Destination Network এবং সেগুলোতে পৌঁছানোর পথের তালিকা।

উদাহরণ:

| Destination | Next Hop | Interface |
|---|---|---|
| 192.168.10.0/24 | Connected | LAN |
| 192.168.20.0/24 | 10.10.10.2 | WAN |

অর্থাৎ 192.168.20.0/24 Network-এ Packet পাঠাতে Router 10.10.10.2 Next Hop ব্যবহার করবে।

### 1.5 Static ও Dynamic Routing

**Static Routing:** Network Engineer নিজে Route Configure করেন। ছোট ও স্থিতিশীল Network-এ এটি কার্যকর। কিন্তু Branch ও Link বাড়লে প্রতিটি Router-এ Route Maintain করা কঠিন হতে পারে।

**Dynamic Routing:** Router-গুলো Routing Protocol ব্যবহার করে একে অপরের কাছ থেকে Network সম্পর্কে তথ্য শেখে। Topology পরিবর্তন হলে Protocol অনুযায়ী Route পুনরায় হিসাব হতে পারে।

OSPF একটি Dynamic Routing Protocol।

---

# 2. OSPF কী এবং কেন ব্যবহার করা হয়?

OSPF-এর পূর্ণরূপ **Open Shortest Path First**। এটি একটি Open-standard Link-State Interior Gateway Protocol (IGP)। সাধারণত একটি Organization বা Autonomous System-এর অভ্যন্তরীণ Network-এ Router-গুলোর মধ্যে Routing Information বিনিময়ের জন্য ব্যবহার করা হয়।

সহজভাবে বললে, OSPF Router-গুলোকে শেখায় কোন Network কোথায় আছে এবং সেখানে পৌঁছানোর সম্ভাব্য পথগুলোর মধ্যে কোনটি ভালো।

### 2.1 একটি বাস্তব উদাহরণ

ধরুন একটি প্রতিষ্ঠানের তিনটি Site আছে:

- Head Office
- Branch Office A
- Branch Office B

প্রতিটি Site-এ Router রয়েছে এবং Router-গুলোর মধ্যে WAN Link আছে। Head Office-এর Server-এ Branch থেকে পৌঁছাতে হবে।

Static Routing হলে প্রতিটি Router-এ প্রয়োজনীয় Remote Network-এর Route হাতে Configure করতে হবে। Link বা Topology বদলালে Route Update করতে হবে।

OSPF ব্যবহার করলে Router-গুলো OSPF-এর মাধ্যমে Topology Information বিনিময় করে এবং নিজেরা Best Path হিসাব করে।

### 2.2 Enterprise Network-এ OSPF কেন ব্যবহৃত হয়?

- Network বড় হলে প্রতিটি Remote Prefix হাতে Configure করার প্রয়োজন কমায়।
- Link বা Topology পরিবর্তন হলে Routing Information স্বয়ংক্রিয়ভাবে Update করতে পারে।
- একাধিক Path থাকলে Cost অনুযায়ী উপযুক্ত Path নির্বাচন করতে পারে।
- Cisco, Juniper, MikroTik ও Huawei-এর মতো বিভিন্ন Vendor-এর Device-এ OSPF পাওয়া যায়।
- Area ব্যবহার করে বড় Routing Domain-কে ভাগ করা যায়।

### 2.3 OSPF বনাম BGP

OSPF সাধারণত Organization-এর Internal Routing-এর জন্য ব্যবহৃত হয়। BGP সাধারণত Inter-domain Routing, ISP Edge এবং Policy-driven Routing-এর জন্য ব্যবহৃত হয়। দুটো Protocol আলাদা সমস্যা সমাধান করে এবং একই Network-এ পাশাপাশি চলতে পারে।

### মনে রাখুন

OSPF নিজে Internet Connection তৈরি করে না। এটি Router-গুলোর মধ্যে Route শেখা ও নির্বাচন করার একটি পদ্ধতি।

---

# 3. OSPF কীভাবে কাজ করে?

একটি OSPF Router সাধারণত নিচের ধাপগুলো অনুসরণ করে:

1. OSPF চালু থাকা Interface দিয়ে Hello Packet পাঠায়।
2. Compatible Router-কে Neighbor হিসেবে আবিষ্কার করে।
3. প্রয়োজন অনুযায়ী Database Information বিনিময় করে।
4. LSA (Link-State Advertisement) আদান-প্রদান করে।
5. নিজের Area-এর LSDB (Link-State Database) তৈরি বা Synchronize করে।
6. SPF Algorithm চালিয়ে Best Path হিসাব করে।
7. উপযুক্ত OSPF Route Routing Table-এ Install করার জন্য দেয়।

### 3.1 LSDB কী?

LSDB হলো একটি Area-এর Topology সম্পর্কে OSPF Router-এর সংরক্ষিত তথ্যভান্ডার। এতে Router, Link এবং Network সম্পর্কিত LSA থাকে।

একই Area-এর Router-গুলোর LSDB সাধারণত Synchronize হওয়া উচিত। তবে Router-এর নিজের অবস্থান ও Role অনুযায়ী LSDB-এর Scope আলাদা হতে পারে।

### 3.2 SPF Algorithm কী?

SPF-এর পূর্ণরূপ Shortest Path First। OSPF এই Algorithm ব্যবহার করে Topology Information থেকে নিজের জন্য সবচেয়ে কম Total Cost-এর Path হিসাব করে।

এটি শুধু Hop Count গুনে না; OSPF Cost বিবেচনা করে।

---

# 4. OSPF Packet Types

OSPF সরাসরি IP-এর ওপর কাজ করে। এর IP Protocol Number হলো **89**। এটি TCP Port 89 বা UDP Port 89 ব্যবহার করে না।

OSPF-এর পাঁচ ধরনের Packet রয়েছে:

| Type | Packet | সহজ ব্যাখ্যা |
|---|---|---|
| 1 | Hello | Neighbor খুঁজে বের করা ও সম্পর্ক বজায় রাখা |
| 2 | DBD | নিজের LSDB-তে কী কী তথ্য আছে তার Summary দেওয়া |
| 3 | LSR | নির্দিষ্ট LSA চেয়ে Request করা |
| 4 | LSU | এক বা একাধিক LSA পাঠানো |
| 5 | LSAck | LSA পাওয়ার Acknowledgment দেওয়া |

### একটি সহজ Scenario

Router A ও Router B প্রথমবার OSPF Neighbor হচ্ছে।

- Hello: “আমি OSPF চালাচ্ছি, তুমি কে?”
- DBD: “আমার Database-এ এই তথ্যগুলো আছে।”
- LSR: “তোমার এই LSA-টি আমার দরকার।”
- LSU: “এই নাও চাওয়া LSA।”
- LSAck: “তথ্য পেয়েছি।”

এটি শেখার সুবিধার জন্য সরলীকৃত ব্যাখ্যা। বাস্তবে Packet Exchange-এর ক্রম ও সংখ্যা পরিস্থিতি অনুযায়ী ভিন্ন হতে পারে।

---

# 5. OSPF Neighbor States

OSPF Neighbor State দেখে বোঝা যায় দুটি Router-এর OSPF সম্পর্ক কোন পর্যায়ে আছে।

| State | সহজ অর্থ | NOC Engineer কী বুঝবে |
|---|---|---|
| Down | Neighbor-এর Hello পাওয়া যায়নি | Interface, Link, OSPF enable, ACL ও multicast পরীক্ষা করুন |
| Init | Hello পাওয়া গেছে, কিন্তু Hello-তে নিজের Router ID দেখা যায়নি | একমুখী Hello বা Return Communication সমস্যা হতে পারে |
| 2-Way | দুই Router একে অপরের Hello দেখতে পাচ্ছে | Broadcast Network-এ DROTHER-to-DROTHER হলে স্বাভাবিক হতে পারে |
| ExStart | Database Exchange-এর Master/Slave Negotiation হচ্ছে | MTU, Duplicate Router ID ও DBD Negotiation পরীক্ষা করুন |
| Exchange | DBD Packet বিনিময় হচ্ছে | DBD/MTU/Packet Loss সমস্যা খুঁজুন |
| Loading | প্রয়োজনীয় LSA Request ও Receive হচ্ছে | LSR/LSU, LSDB ও Packet Loss পরীক্ষা করুন |
| Full | Neighbor Database Synchronize হয়েছে | এরপর Route, RIB, FIB ও Application Reachability যাচাই করুন |

### Full মানেই কি সব ঠিক?

না। OSPF Neighbor Full মানে OSPF Database Synchronize হয়েছে। এর অর্থ এই নয় যে User Traffic অবশ্যই Destination-এ পৌঁছাবে।

Route Install না হওয়া, ভুল Next Hop, Firewall, NAT, Return Route, MTU বা Application সমস্যা থাকতে পারে।

### 2-Way কি সবসময় সমস্যা?

না। Broadcast Segment-এ দুটি DROTHER Router একে অপরের সঙ্গে 2-Way অবস্থায় থাকতে পারে। তারা সাধারণত DR ও BDR-এর সঙ্গে Full Adjacency তৈরি করে। তাই DROTHER-to-DROTHER 2-Way দেখেই Fault ঘোষণা করবেন না।

---

# 6. Router ID, Area ও Router Roles

### 6.1 Router ID কী?

Router ID হলো OSPF Router-কে চিহ্নিত করার জন্য ব্যবহৃত 32-bit Identifier। এটি দেখতে IPv4 Address-এর মতো, যেমন 1.1.1.1।

এটি অবশ্যই Reachable Interface IP হতে হবে এমন নয়। তবে প্রতিটি Router-এর Router ID Unique হওয়া উচিত এবং সম্ভব হলে স্থিতিশীলভাবে Configure করা উচিত।

Duplicate Router ID হলে Neighbor ও LSDB-তে অস্বাভাবিক আচরণ দেখা দিতে পারে।

### 6.2 Area কেন প্রয়োজন?

বড় Network-এ সব Router যদি একই বিশাল OSPF Area-তে থাকে, তাহলে Topology Information ও SPF Calculation-এর পরিমাণ বাড়তে পারে।

OSPF Area ব্যবহার করে Network-কে ছোট Logical অংশে ভাগ করা যায়। এতে LSA Flooding ও SPF Calculation-এর Scope নিয়ন্ত্রণ করা যায়।

### 6.3 Area 0 কী?

Area 0 হলো OSPF Backbone Area। সাধারণ Non-backbone Area-গুলো সাধারণত Area 0-এর সঙ্গে সরাসরি যুক্ত থাকে। বিশেষ ক্ষেত্রে Virtual Link ব্যবহার করা যেতে পারে, তবে সেটি সাধারণ Design-এর বিকল্প নয়।

### 6.4 Router Roles

| Role | সহজ ব্যাখ্যা |
|---|---|
| Internal Router | সব OSPF Interface একই Area-তে |
| Backbone Router | অন্তত একটি Interface Area 0-তে |
| ABR | একাধিক Area-কে সংযুক্ত করে |
| ASBR | অন্য Routing Source থেকে Route এনে OSPF-এ Redistribute করে |

একটি Router একাধিক Role পালন করতে পারে।

---

# 7. DR ও BDR Election

Broadcast এবং NBMA Network Type-এ OSPF Designated Router (DR) ও Backup Designated Router (BDR) নির্বাচন করে। এতে সব Router-এর মধ্যে আলাদা আলাদা Full Adjacency তৈরি করার প্রয়োজন কমে।

### Election কীভাবে হয়?

1. Eligible Interface-এর মধ্যে সর্বোচ্চ OSPF Priority পাওয়া Router DR হয়।
2. Priority সমান হলে সর্বোচ্চ Router ID জয়ী হয়।
3. পরবর্তী উপযুক্ত Router BDR হয়।
4. Priority 0 হলে সেই Interface DR/BDR Election-এ অংশ নেয় না।

সাধারণ Default Priority 1, তবে Platform অনুযায়ী যাচাই করতে হবে।

### Non-preemptive Election

একবার DR নির্বাচিত হওয়ার পর পরে বেশি Priority-র Router এলেই পুরোনো DR স্বয়ংক্রিয়ভাবে সরে যায় না। DR ব্যর্থ হলে BDR সাধারণত দায়িত্ব নেয় এবং নতুন BDR নির্বাচন হয়।

DR Election পুনরায় ঘটাতে Interface বা OSPF Process Reset করলে Adjacency Interrupt হতে পারে। Production Network-এ সতর্কতা ছাড়া Reset করবেন না।

Cisco উদাহরণ:

```text
interface GigabitEthernet0/0
 ip ospf priority 100
```

---

# 8. LSA Type 1–7

LSA-এর পূর্ণরূপ Link-State Advertisement। OSPF Router-গুলো LSA ব্যবহার করে Topology ও Reachability Information বিনিময় করে।

| Type | নাম | সহজ ব্যাখ্যা |
|---|---|---|
| 1 | Router LSA | একটি Router তার Area-এর Link সম্পর্কে জানায় |
| 2 | Network LSA | Multi-access Segment-এ DR Segment-এর Router-গুলো সম্পর্কে জানায় |
| 3 | Summary LSA | ABR অন্য Area-এর Network Reachability জানায় |
| 4 | ASBR Summary LSA | অন্য Area-তে থাকা ASBR-এ পৌঁছানোর তথ্য দেয় |
| 5 | AS External LSA | OSPF-এর বাইরে থেকে আসা External Route জানায় |
| 6 | Group Membership LSA | MOSPF-এর সঙ্গে সম্পর্কিত; সাধারণ OSPF Deployment-এ ব্যবহৃত হয় না |
| 7 | NSSA External LSA | NSSA-এর ভেতর থেকে Originated External Route বহন করে |

### Type 3 ও Type 4-এর পার্থক্য

ধরুন Area 10-এ 192.168.20.0/24 Network আছে। Area 20-এর Router-কে এই Network-এ পৌঁছানোর তথ্য দিতে ABR Type 3 LSA ব্যবহার করে।

অন্যদিকে Area 10-এ একটি ASBR আছে, যেটি External Route Redistribute করছে। অন্য Area-এর Router-কে সেই ASBR-এ পৌঁছানোর তথ্য দিতে Type 4 LSA প্রয়োজন হতে পারে।

**মনে রাখুন:** Type 3 হলো Inter-area Network Reachability; Type 4 হলো ASBR-এ পৌঁছানোর তথ্য।

### Type 7 থেকে Type 5

NSSA-এর ভেতরে ASBR External Route-কে Type 7 LSA হিসেবে প্রকাশ করে। NSSA ABR উপযুক্ত Type 7 LSA-কে Type 5 LSA-তে Translate করতে পারে, যাতে OSPF Domain-এর অন্যান্য Eligible Area সেই External Route জানতে পারে।

---

# 9. OSPF Area Types

Area Type নির্ধারণ করে কোন ধরনের LSA Area-তে প্রবেশ করতে পারবে বা কীভাবে External Route Handle হবে। একই Area-এর Router-গুলোর Area Type Compatible হতে হবে।

### Normal Area
সাধারণ Intra-area, Inter-area এবং External Routing Information গ্রহণ করতে পারে।

### Stub Area
বাইরের Type 5 External LSA গ্রহণ করে না। সাধারণত ABR একটি Default Route দেয়, যাতে Stub Area-এর Router বাইরের Network-এ যেতে পারে। Stub Area-তে এমন ASBR রাখা যায় না, যা ওই Area-তে External Route Redistribute করে।

**উদাহরণ:** একটি Branch Office-এর শুধু Corporate Core-এর দিকে Default Path দরকার; সব External LSA দরকার নেই।

### Totally Stubby Area
এটি Vendor Extension। সাধারণত Inter-area Summary Information-ও সীমিত করে এবং Default Route-কে প্রধান Exit Path হিসেবে রাখে। Cisco-তে ABR-side Configuration-এ `no-summary` ব্যবহার করা হয়। অন্য Vendor-এর Syntax ও Behavior এক নাও হতে পারে।

### NSSA (Not-So-Stubby Area)
Stub-এর মতো বাইরের Type 5 LSA প্রবেশ করতে দেয় না, কিন্তু Area-এর ভেতরের ASBR-কে External Route Introduce করতে দেয়। এই Route Type 7 LSA হিসেবে থাকে।

### Totally NSSA
NSSA-এর সঙ্গে আরও কিছু Inter-area Summary Suppression যুক্ত করে। সাধারণত Default Route ব্যবহৃত হয়। এটি Vendor-specific Extension; Target Platform-এ Behavior যাচাই করতে হবে।

### Area Type Comparison

| Area | বাইরের Type 5 | Local External Redistribution | Inter-area Summary |
|---|---|---|---|
| Normal | অনুমোদিত | অনুমোদিত | অনুমোদিত |
| Stub | Blocked | Area ASBR হিসেবে সমর্থিত নয় | অনুমোদিত |
| Totally Stubby | Blocked | সমর্থিত নয় | সাধারণত Suppressed |
| NSSA | Blocked | Type 7 | অনুমোদিত |
| Totally NSSA | Blocked | Type 7 | সাধারণত Suppressed |

---

# 10. OSPF Virtual Link

Virtual Link হলো একটি Logical OSPF Connection, যা একটি Transit Area-এর মধ্য দিয়ে Backbone Area 0-এর বিচ্ছিন্ন অংশকে যুক্ত করতে ব্যবহৃত হতে পারে।

মূল শর্ত:

- দুই প্রান্তে ABR থাকতে হবে।
- দুই ABR-এর মধ্যে একই Transit Area দিয়ে OSPF Reachability থাকতে হবে।
- Transit Area Stub হতে পারবে না।
- Transit Area-এর মধ্য দিয়ে দুই ABR-এর কার্যকর Route থাকতে হবে।
- Virtual Link Area 0-কে Logicalভাবে Extend করে; এটি GRE-এর মতো সাধারণ IP Tunnel নয়।

Virtual Link খুব প্রয়োজন ছাড়া ব্যবহার করবেন না। Long-term Design-এ পরিষ্কার ও সরাসরি Area 0 Connectivity সাধারণত সহজে পরিচালনা করা যায়।

---

# 11. Cost, Path Selection ও ECMP

OSPF Best Path নির্ধারণে Cost ব্যবহার করে। সাধারণভাবে Total Path Cost কম হলে সেই Path বেশি পছন্দ করা হয়।

Cost Calculation-এর পদ্ধতি Vendor অনুযায়ী আলাদা হতে পারে। অনেক ক্ষেত্রে Reference Bandwidth এবং Interface Bandwidth থেকে Cost নির্ধারিত হয়।

### Cisco Reference Bandwidth Gotcha

Cisco IOS-এ প্রচলিত Default Reference Bandwidth 100 Mbps। এই Default-এ 100 Mbps, 1 Gbps ও 10 Gbps Interface-এর Cost একই 1 হয়ে যেতে পারে। ফলে Bandwidth অনেক আলাদা হলেও OSPF তাদের সমান Cost হিসেবে দেখতে পারে।

Cisco উদাহরণ:

```text
router ospf 1
 auto-cost reference-bandwidth 100000
```

এখানে Reference Bandwidth 100,000 Mbps বা 100 Gbps করা হয়েছে। Common Cisco Calculation অনুযায়ী 1 Gbps-এর Cost 100 এবং 10 Gbps-এর Cost 10 হবে। OSPF Domain-এ Reference Bandwidth Consistent রাখতে হবে।

Manual Cost:

```text
interface GigabitEthernet0/0
 ip ospf cost 50
```

### ECMP কী?

একই Destination-এর জন্য একাধিক Path-এর OSPF Cost সমান হলে Router একাধিক Equal-Cost Route Install করতে পারে। একে Equal-Cost Multi-Path (ECMP) বলে। Platform Limit, Configuration এবং Forwarding Hashing অনুযায়ী বাস্তব Traffic Distribution নির্ভর করে।

---

# 12. OSPF Network Types

| Type | সাধারণ ব্যবহার | DR/BDR |
|---|---|---|
| Broadcast | Ethernet Multi-access | আছে |
| Point-to-Point | সরাসরি Router-to-Router Link | নেই |
| NBMA | Non-broadcast Multi-access | সাধারণত আছে; Platform অনুযায়ী |
| Point-to-Multipoint | Hub-and-Spoke বা Multi-point Link | নেই |

Link-এর দুই প্রান্তে Network Type ও Timer Compatible হতে হবে। Neighbor উঠছে না বলে অন্ধভাবে Network Type পরিবর্তন করবেন না। আগে আসল Layer 2 ও Layer 3 Topology বুঝুন।

---

# 13. OSPFv2 ও OSPFv3

| বিষয় | OSPFv2 | OSPFv3 |
|---|---|---|
| মূল Address Family | IPv4 | IPv6 |
| IP Protocol | 89 | 89 |
| Router ID | 32-bit | 32-bit |
| Neighbor Discovery | IPv4 Multicast | IPv6 Link-local Multicast |
| Multicast | 224.0.0.5 / 224.0.0.6 | FF02::5 / FF02::6 |

OSPFv3 মূলত IPv6-এর জন্য তৈরি হয়েছিল। পরবর্তীতে Address Family Extension-এর মাধ্যমে IPv4-ও সমর্থন করতে পারে।

OSPFv3 Neighbor Communication-এ একটি Link-এর IPv6 Link-local Address ব্যবহৃত হয়। Router ID এখনও Dotted Decimal Format-এ 32-bit Identifier।

### Multicast Address

- 224.0.0.5: All OSPF Routers
- 224.0.0.6: OSPF DR ও BDR
- FF02::5: All OSPFv3 Routers
- FF02::6: OSPFv3 DR ও BDR

OSPFv3 Authentication/Security Mechanism OSPFv2 থেকে আলাদা হতে পারে এবং Implementation ও Extension অনুযায়ী নির্ভর করে। Platform Documentation যাচাই করুন।

---

# Section B — Advanced OSPF & Enterprise Engineering

এই অংশে OSPF-এর Advanced Operation, Route Control, Multi-vendor Troubleshooting, GRE/IPsec এবং Enterprise-level Design ও Change Management আলোচনা করা হয়েছে। Section A-এর মৌলিক বিষয়গুলো বুঝে নিয়ে এই অংশ পড়ুন।

# 14. Redistribution, Default Route ও Summarization

### Redistribution কী?

ধরুন Router-এ Static Route বা BGP Route আছে। সেই Route OSPF Domain-এ Share করতে চাইলে Redistribution ব্যবহার করা যায়।

Common Source:

- Connected
- Static
- BGP
- অন্য IGP

সতর্কতা:

- শুধু প্রয়োজনীয় Prefix Redistribute করুন।
- Prefix Filter বা Route Policy ব্যবহার করুন।
- Metric এবং External Route Type E1/E2 বুঝে নির্ধারণ করুন।
- Mutual Redistribution থেকে Routing Loop তৈরি হতে পারে।
- Route Tag, Policy এবং Ownership পরিষ্কার রাখুন।
- LSDB ও Routing Table-এ ফলাফল যাচাই করুন।

### Default Route

Default Route হলো এমন Route, যা নির্দিষ্ট Match পাওয়া না গেলে ব্যবহার করা হয়। Cisco IOS উদাহরণ:

```text
router ospf 1
 default-information originate
```

সাধারণত Routing Table-এ Default Route থাকতে হয়; Platform-specific `always` Option ভিন্ন আচরণ দিতে পারে। Default Route Advertise করার আগে তার Operational Impact বুঝুন।

### Summarization

একাধিক ছোট Prefix-কে একটি বড় Summary Prefix হিসেবে প্রকাশ করা যায়। এতে Routing Information কমতে পারে। তবে ভুল Summary বাস্তব Reachability Failure আড়াল করতে পারে। Address Plan সমর্থন না করলে Summarization করবেন না।

---

# 15. Authentication ও Operational Security

OSPF Neighbor-এর দুই প্রান্তে Compatible Authentication Method ও Settings থাকতে হবে। Platform ও Software Release অনুযায়ী সমর্থিত Method যাচাই করুন।

নিরাপত্তার জন্য:

- Routing Protocol শুধু Trusted Link-এ চালু রাখুন।
- Management Access Restrict করুন।
- Control Plane Protection থাকলে Design অনুযায়ী ব্যবহার করুন।
- Real Router ID, Internal IP Plan, Customer Prefix, Provider Details, Password, Shared Secret বা Unredacted Topology Public Repository-তে দেবেন না।

---


### 15.1 OSPF Authentication কী এবং Password কীভাবে কাজ করে?

OSPF Authentication হলো Shared-key ভিত্তিক একটি ব্যবস্থা। এর মাধ্যমে Router যাচাই করে যে প্রতিবেশী Router থেকে আসা OSPF Packet সঠিক Authentication Check পাস করছে কি না। এটি অননুমোদিত Router-এর Adjacency তৈরি বা Routing Information Inject করার ঝুঁকি কমায়। তবে এটি OSPF Packet Encrypt করে না এবং Interface Filtering, Control-plane Protection বা Secure Management Access-এর বিকল্প নয়।

OSPFv2-তে সাধারণত নিচের Authentication Mode দেখা যায়:

| Mode | কাজ | Security বিষয় |
|---|---|---|
| Null (Type 0) | Authentication নেই | অনেক Platform-এ Default |
| Simple / Plain-text (Type 1) | Password OSPF Packet-এ Plain Text হিসেবে থাকে | Packet Capture করলে Password দেখা যেতে পারে |
| Cryptographic (Type 2) | Keyed Digest দিয়ে Packet যাচাই করে | সমর্থিত হলে আধুনিক HMAC Algorithm ব্যবহার করুন |

**MD5 Encryption নয়।** এটি পুরোনো Keyed-digest পদ্ধতি। Compatibility-এর প্রয়োজনে ব্যবহার করতে হতে পারে, কিন্তু নতুন Design-এ প্রথম পছন্দ হওয়া উচিত নয়। দুই পাশের Router এবং Software Release সমর্থন করলে HMAC-SHA-256 বা সমমানের আধুনিক Algorithm ব্যবহার করুন। কোন Algorithm পাওয়া যাবে তা Vendor, Model এবং Release অনুযায়ী আলাদা।

কোনো Vendor Area-level আবার কোনো Vendor Interface-level Authentication Configuration দেয়। প্রতিটি OSPF Link-এর দুই প্রান্তে Authentication Mode, Secret এবং প্রয়োজনীয় Key ID Compatible হতে হবে। Shared Multi-access Segment-এ অংশগ্রহণকারী সব Router-এর Settings সামঞ্জস্যপূর্ণ হতে হবে।

### 15.2 Multi-vendor Configuration Example

নিচের Secret-গুলো শুধু Lab Example। নিজের Approved Secret, Interface এবং Key ID ব্যবহার করবেন। Production Adjacency-তে Authentication চালু করার আগে Peer Router-এ একই Mode ও Secret প্রস্তুত রাখুন। উদাহরণগুলো OSPFv2-এর জন্য; OSPFv3-এর Security Mechanism আলাদা হতে পারে।

**Cisco IOS / IOS XE — MD5 (পুরোনো Compatibility Example)**

```cisco
interface GigabitEthernet0/0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 LabOnly-ChangeMe
```

যেসব Cisco IOS/IOS XE Platform ও Release-এ Support আছে, সেখানে Legacy MD5 Key-এর পরিবর্তে Cryptographic Algorithm-সহ Key Chain ব্যবহার করা যায়। HMAC-SHA Authentication চালুর আগে নির্দিষ্ট Device-এর Command Reference যাচাই করুন।

**Juniper Junos — MD5**

```junos
set protocols ospf area 0.0.0.0 interface ge-0/0/0.0 authentication md5 1 key "LabOnly-ChangeMe"
```

Configuration Commit করুন এবং Peer Router-এ একই Key ID ও Secret দিন। সমর্থিত Release-এ Junos Key-chain ভিত্তিক Authentication-ও দিতে পারে; HMAC-SHA2 Support Platform ও Release-নির্ভর।

**MikroTik RouterOS 6 — MD5**

```routeros
/routing ospf interface
add interface=ether1 authentication=md5 authentication-key="LabOnly-ChangeMe" authentication-key-id=1
```

RouterOS 6-এ পুরোনো `/routing ospf interface` Menu এবং Property Name ব্যবহার হয়। নতুন Entry যোগ বা পরিবর্তনের আগে নির্দিষ্ট 6.x Release এবং Existing Interface Entry যাচাই করুন।

**MikroTik RouterOS 7 — HMAC-SHA-256**

```routeros
/routing ospf interface-template
add interfaces=ether1 area=backbone auth=sha256 auth-id=1 auth-key="LabOnly-ChangeMe"
```

RouterOS 7-এ Interface Template ব্যবহার হয়। MikroTik-এর বর্তমান Documentation-এ MD5 ছাড়াও SHA-1 ও SHA-2 HMAC Option রয়েছে। দুই পাশে `auth`, `auth-id` এবং `auth-key` মিলিয়ে দিন।

**Huawei VRP — HMAC-SHA-256**

Interface-level Example:

```text
system-view
interface 10GE1/0/1
 ospf authentication-mode hmac-sha256 1 cipher LabOnly-ChangeMe
commit
```

Huawei-এর Product Family ও VRP Release অনুযায়ী Command Support এবং Syntax আলাদা হতে পারে। কিছু Platform-এ OSPF Area-level Authentication-ও Configure করা যায়। নির্দিষ্ট Device-এর Command Reference অনুসরণ করুন। Platform Support করলে Plain-text Secret-এর পরিবর্তে `cipher` ব্যবহার করুন।

### 15.3 Authentication Verification ও Troubleshooting

| Platform | Verification Command |
|---|---|
| Cisco IOS / IOS XE | `show ip ospf interface GigabitEthernet0/0` |
| Juniper Junos | `show ospf interface` এবং `show configuration protocols ospf` |
| MikroTik RouterOS 6 | `/routing ospf interface print detail` |
| MikroTik RouterOS 7 | `/routing ospf interface print detail` এবং `/routing ospf interface-template print detail` |
| Huawei VRP | `display ospf interface` এবং `display current-configuration` |

Authentication চালুর পর Neighbor তৈরি না হলে পরীক্ষা করুন:

1. দুই পাশে একই Authentication Mode আছে কি না। যেমন MD5 এবং HMAC-SHA-256 একে অপরের বিকল্প নয়।
2. Shared Secret হুবহু একই কি না। Typing Error বা Character Truncation হয়েছে কি না।
3. ব্যবহৃত পদ্ধতিতে Key ID থাকলে দুই পাশে একই কি না।
4. Authentication সঠিক Scope-এ (Area অথবা Interface) Enable করা হয়েছে কি না এবং কোনো Conflicting Override আছে কি না।
5. Interface সঠিক OSPF Process, Area এবং Address Family-তে যুক্ত কি না।
6. Log এবং Interface-level OSPF Details-এ Authentication Failure দেখাচ্ছে কি না।

Authentication Mismatch হলে OSPF Packet Drop হতে পারে এবং Adjacency তৈরি না-ও হতে পারে, অথবা Dead Timer Expire করে Neighbor Down হতে পারে। Approved Change এবং Rollback Plan ছাড়া Production Link-এ Authentication বন্ধ করে Troubleshooting করবেন না।

### 15.4 Secret Management ও OSPFv3-এর বিষয়

- Routing Domain বা Link Group অনুযায়ী শক্তিশালী ও আলাদা Secret ব্যবহার করুন। Administrator Password পুনরায় ব্যবহার করবেন না।
- Approved Password/Secret Manager-এ Secret সংরক্ষণ করুন। Device Configuration ও Backup কারা দেখতে পারবে তা সীমিত রাখুন।
- Real Key কখনো Public GitHub, Screenshot, Support Ticket বা Chat-এ প্রকাশ করবেন না। Documentation-এ Placeholder ব্যবহার করুন।
- Key Rotation-এর পরিকল্পনা রাখুন। Platform-এ Overlapping Key বা Key-chain Support থাকলে সব Peer-এ Key ID এবং Activation Time সমন্বয় করুন, যাতে Adjacency Outage না হয়।
- OSPF Authentication Packet-এর Authenticity/Integrity যাচাই করে, Confidentiality দেয় না। গোপনীয়তা প্রয়োজন হলে IPsec বা উপযুক্ত Secure Transport ব্যবহার করুন।
- OSPFv3-এর Security Mechanism সব Vendor-এ এক নয়। Implementation ও Feature Set অনুযায়ী IPsec অথবা OSPFv3 Authentication Trailer ব্যবহৃত হতে পারে। OSPFv2-এর Command সরাসরি OSPFv3-তে ব্যবহার করবেন না; নির্দিষ্ট Platform ও Release-এর Documentation যাচাই করুন।

**Official References:** [Cisco OSPF Authentication](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_ospf/command/iro-cr-book/m_ospf-a1.html) · [Juniper OSPF Authentication](https://www.juniper.net/documentation/us/en/software/junos/ospf/topics/topic-map/configuring-ospf-authentication.html) · [MikroTik OSPF](https://help.mikrotik.com/docs/spaces/ROS/pages/331612216/routing%20ospf) · [Huawei OSPF Authentication](https://info.support.huawei.com/network/ptmngsys/Web/tsrev_ce/en/content/ce/12_edesk_dc_fail_to_establish_ospf_peer/edesk_dc_fail_to_establish_ospf_peer_edesk004.html)

# 16. Multi-vendor Configuration

নিচের Configuration-গুলো আলাদা Lab Router-এর উদাহরণ। প্রতিটি Router-এ Unique Router ID ও উপযুক্ত IP Address দিতে হবে। Interface Name আপনার Device অনুযায়ী বদলাতে হবে।

**উদাহরণ Lab Plan:**

- Router-to-Router Link: 10.10.10.0/30
- Local LAN: 192.168.10.0/24
- Area: 0
- Router Link: Point-to-Point
- LAN Interface: Passive

### 16.1 Cisco IOS

```text
interface GigabitEthernet0/0
 description ROUTER-TO-ROUTER
 ip address 10.10.10.1 255.255.255.252
 ip ospf 1 area 0
 ip ospf network point-to-point

interface GigabitEthernet0/1
 description LOCAL-LAN
 ip address 192.168.10.1 255.255.255.0
 ip ospf 1 area 0

router ospf 1
 router-id 1.1.1.1
 passive-interface GigabitEthernet0/1
```

এখানে LAN Interface Passive হলেও তার Connected Prefix OSPF-এ Advertise হতে পারে। Passive করার অর্থ OSPF Hello বন্ধ করা; Prefix Advertisement স্বয়ংক্রিয়ভাবে বন্ধ করা নয়।

Alternative Network Statement:

```text
router ospf 1
 router-id 1.1.1.1
 network 10.10.10.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
 passive-interface GigabitEthernet0/1
```

Cisco `network` Command Interface IP-কে Wildcard Range-এর সঙ্গে Match করে OSPF Enable ও Area Assign করে। এটি আলাদা Static Route Advertisement Command নয়।

Wildcard Mask হলো Subnet Mask-এর Inverse:

- /30: 255.255.255.252 → 0.0.0.3
- /24: 255.255.255.0 → 0.0.0.255

### 16.2 Juniper Junos

```text
set interfaces ge-0/0/0 unit 0 family inet address 10.10.10.2/30
set interfaces ge-0/0/1 unit 0 family inet address 192.168.10.1/24

set routing-options router-id 1.1.1.2
set protocols ospf area 0.0.0.0 interface ge-0/0/0.0 interface-type p2p
set protocols ospf area 0.0.0.0 interface ge-0/0/1.0 passive
```

Junos-এ Candidate Configuration Review, Commit Check এবং Rollback সম্পর্কে ধারণা রাখুন। Interface Naming Platform অনুযায়ী ভিন্ন হতে পারে।

### 16.3 MikroTik RouterOS 6

```routeros
/routing ospf instance
set [find default=yes] router-id=1.1.1.3

/routing ospf network
add network=10.10.10.0/30 area=backbone
add network=192.168.10.0/24 area=backbone

/routing ospf interface
add interface=ether1 network-type=point-to-point
add interface=bridge-lan passive=yes
```

RouterOS 6-এ OSPF Network Menu দিয়ে Network Select এবং Interface Menu দিয়ে Interface-specific Behavior Configure করা হয়। Existing Instance ও Area অনুযায়ী পরিবর্তন প্রয়োজন হতে পারে।

### 16.4 MikroTik RouterOS 7

```routeros
/routing ospf instance
add name=ospf-v2 version=2 router-id=1.1.1.4

/routing ospf area
add name=backbone instance=ospf-v2 area-id=0.0.0.0

/routing ospf interface-template
add interfaces=ether1 area=backbone type=ptp
add interfaces=bridge-lan area=backbone passive
```

RouterOS 7-এ Interface Template ব্যবহৃত হয়। RouterOS 6 ও 7-এর Configuration Syntax এক নয়।

### 16.5 Huawei VRP

```text
system-view

ospf 1 router-id 1.1.1.5
 area 0.0.0.0
  network 10.10.10.0 0.0.0.3
  network 192.168.10.0 0.0.0.255
 silent-interface GigabitEthernet0/0/1

interface GigabitEthernet0/0/0
 description ROUTER-TO-ROUTER
 ip address 10.10.10.2 255.255.255.252
 ospf network-type p2p

interface GigabitEthernet0/0/1
 description LOCAL-LAN
 ip address 192.168.10.1 255.255.255.0
```

এটি Illustrative VRP Syntax। Huawei Product Family ও VRP Release অনুযায়ী Feature ও Command Hierarchy বদলাতে পারে। Target Device-এ যাচাই করুন।

---

# 17. NOC Troubleshooting Playbook

NOC-তে কাজের সময় শুধু Neighbor Down দেখেই Configuration Change করবেন না। ধাপে ধাপে Layer ও Evidence যাচাই করুন।

## 17.1 Troubleshooting-এর সঠিক ক্রম

1. Physical Link ও Layer 2
2. IP Address, Subnet ও Underlay Connectivity
3. Interface-এ OSPF Enabled কি না
4. Hello Packet দুই পাশে যাচ্ছে কি না
5. Area, Timer, Authentication ও Network Type Compatible কি না
6. Neighbor State কোথায় আটকে আছে
7. LSDB Synchronize হয়েছে কি না
8. প্রয়োজনীয় Prefix RIB-এ আছে কি না
9. FIB/Forwarding সঠিক কি না
10. Application ও End-to-end Connectivity

## 17.2 কোন Parameter Match করতে হবে?

| Parameter | কী খেয়াল করবেন |
|---|---|
| Area ID | দুই প্রান্তে একই হতে হবে |
| Hello/Dead Timer | Compatible হতে হবে |
| Authentication | Method ও Credential Compatible হতে হবে |
| Area Options | Area Type ও Options Compatible হতে হবে |
| Network Type | Compatible হতে হবে |
| Router ID | Unique হতে হবে; দুই Router-এ একই নয় |
| DR Priority | একই হওয়া বাধ্যতামূলক নয় |
| Interface Cost | একই হওয়া বাধ্যতামূলক নয় |
| MTU | Database Description Exchange-এর জন্য সামঞ্জস্য জরুরি |

## 17.3 Neighbor Down হলে

সম্ভাব্য কারণ:

- Interface Down বা Physical Link Problem
- ভুল IP বা Subnet
- OSPF Interface-এ Enable করা হয়নি
- Area Mismatch
- Hello/Dead Timer Mismatch
- Authentication Mismatch
- ACL বা Firewall OSPF IP Protocol 89 Block করছে
- Multicast Packet Drop হচ্ছে

প্রথমে Interface Status, IP Configuration, OSPF Interface এবং Packet Capture যাচাই করুন।

## 17.4 Init State-এ আটকে থাকলে

এক Router অন্য Router-এর Hello পাচ্ছে, কিন্তু সেই Hello-তে নিজের Router ID দেখতে পাচ্ছে না।

সম্ভাব্য কারণ One-way Communication, Multicast Filtering, ACL, Layer 2 বা Interface/Network Problem। দুই দিকের Hello Packet যাচাই করুন।

## 17.5 ExStart বা Exchange-এ আটকে থাকলে

সম্ভাব্য কারণ:

- MTU Mismatch
- Duplicate Router ID
- DBD Negotiation Problem
- Packet Loss
- Interface বা Network Type সমস্যা

MTU পরীক্ষা করুন। শুধু MTU Ignore করে Neighbor Full করাই সবসময় সঠিক সমাধান নয়; প্রকৃত Data Plane MTU সমস্যা থেকে যেতে পারে।

## 17.6 Full কিন্তু Prefix নেই

যাচাই করুন:

- Expected Prefix LSDB-তে আছে কি না
- Prefix সঠিক Area-তে Advertise হয়েছে কি না
- Stub/NSSA Restriction আছে কি না
- ABR/ASBR LSA Translation বা Redistribution ঠিক আছে কি না
- Route Filtering বা Summarization Prefix আড়াল করছে কি না
- Route অন্য Protocol-এর কারণে RIB-এ নির্বাচিত হয়নি কি না

## 17.7 Route আছে কিন্তু Traffic যাচ্ছে না

যাচাই করুন:

1. RIB-এ সঠিক Next Hop আছে কি না।
2. FIB/Forwarding Entry সঠিক কি না।
3. Return Route আছে কি না।
4. Firewall, ACL, NAT ও Policy Routing।
5. VRF ও Interface Binding।
6. MTU, Fragmentation ও PMTUD।
7. DNS, Server Firewall ও Application Service।

OSPF Reachability মানেই Application Reachability নয়।

## 17.8 Neighbor Flapping

যাচাই করুন:

- Interface Error, Optic Level, Cable ও Link Reset
- Hello/Dead Timer
- CPU/Control Plane Utilization
- Multicast Loss, Congestion ও Policing
- BFD State (যদি ব্যবহার হয়)
- দুই পাশের Log ও Timestamp

একটি শেষের Neighbor Down Log নয়, প্রথম যে Event থেকে সমস্যা শুরু হয়েছে সেটি খুঁজুন।

## 17.9 Packet-level Verification

OSPFv2 Multicast:

- 224.0.0.5: All OSPF Routers
- 224.0.0.6: DR ও BDR-এর জন্য

OSPFv3 Multicast:

- FF02::5: All OSPFv3 Routers
- FF02::6: OSPFv3 DR ও BDR-এর জন্য

Packet Capture-এ Hello, DBD, LSR, LSU ও LSAck দেখা যায় কি না পরীক্ষা করুন। এক পাশে Hello দেখা যাচ্ছে কিন্তু অন্য পাশে যাচ্ছে না, তাহলে Layer 2, Multicast, ACL বা Underlay সমস্যা খুঁজুন।

## 17.10 Change ও Rollback Checklist

**Change-এর আগে:**

- দুই পাশের Interface, OSPF, Neighbor ও Route Output সংরক্ষণ করুন।
- Configuration Backup নিন।
- কোন Adjacency/Area প্রভাবিত হবে বুঝুন।
- Maintenance Scope ও Dependency নিশ্চিত করুন।
- Rollback Command/Plan প্রস্তুত রাখুন।
- একবারে একটি Parameter পরিবর্তন করুন।

**Change-এর পরে:**

- Expected Neighbor State নিশ্চিত করুন।
- LSDB ও Expected LSA যাচাই করুন।
- Route Installation, Next Hop ও Forwarding Path যাচাই করুন।
- Application Connectivity পরীক্ষা করুন।
- Failover ও Restoration পরীক্ষা করুন।
- Root Cause, Evidence ও Corrective Action Document করুন।

---

# 18. OSPF over GRE এবং GRE over IPsec

GRE একটি Logical Tunnel তৈরি করে। এই Tunnel-এর ভেতর দিয়ে OSPF Packet চলতে পারে।

- OSPF হলো IP Protocol 89।
- GRE হলো IP Protocol 47।
- GRE-এর কোনো TCP/UDP Port নেই।
- IPsec GRE Traffic-কে Encrypt ও Protect করতে পারে।

### 18.1 একটি উদাহরণ Topology

| Item | Site A | Site B |
|---|---|---|
| Underlay Endpoint | 198.51.100.10 | 203.0.113.20 |
| GRE Tunnel IP | 10.255.0.1/30 | 10.255.0.2/30 |
| OSPF Router ID | 1.1.1.10 | 2.2.2.20 |
| OSPF Area | 0.0.0.0 | 0.0.0.0 |

এখানে Public Endpoint হলো Underlay Address এবং 10.255.0.0/30 হলো Tunnel Subnet। Documentation Range-গুলো বাস্তব Public Endpoint হিসেবে ব্যবহার করবেন না।

### 18.2 Deployment Sequence

1. Underlay: Remote Public Endpoint Reachable কি না পরীক্ষা করুন।
2. GRE: Tunnel Source, Destination ও Tunnel IP Configure করুন।
3. IPsec: সঠিক Endpoint Pair-এর GRE Traffic Protect করুন।
4. MTU/MSS: GRE, IPsec, NAT-T ও Outer IP Header-এর Overhead বিবেচনা করুন।
5. OSPF: Tunnel Interface-এ OSPF Enable করুন; প্রকৃত দুই-প্রান্তের GRE Link হলে সাধারণত Point-to-Point ব্যবহার করা হয়।
6. Route: Neighbor, LSDB, RIB, FIB ও Return Path যাচাই করুন।
7. Resilience: Tunnel Loss, IPsec Rekey ও Underlay Failover পরীক্ষা করুন।

Public WAN Interface-এ OSPF চালু করার প্রয়োজন নেই, যদি Design-এ তা নির্দিষ্ট না থাকে। এই উদাহরণে OSPF Adjacency Tunnel Subnet-এর ওপর তৈরি হবে।

### 18.3 NAT ও Tunnel-এর ভুল

সম্ভাব্য সমস্যা:

- Tunnel IP বা Prefix ভুল।
- দুই প্রান্তের Tunnel IP একই Subnet-এ নেই।
- OSPF Tunnel Interface-এর বদলে Physical WAN-এ Enable করা।
- Area, Authentication বা Timer Mismatch।
- Tunnel Source/Destination Route ভুল।
- NAT GRE Outer Packet বা IPsec Traffic পরিবর্তন করছে।
- Branch-to-HQ Traffic-এর Source NAT হয়ে Return Route বা Security Policy Match করছে না।

**গুরুত্বপূর্ণ:** Interface IP Address নিজে NAT নয়। NAT হলো Packet Translation Function। Router নিজের Directly Connected Neighbor-এর জন্য OSPF Control Packet তৈরি করে; সাধারণ Transit Source-NAT Rule সাধারণত এই Control Packet Translate করে না। কিন্তু GRE/IPsec Endpoint-এর মাঝখানে NAT Device থাকলে Outer Traffic Translate হতে পারে। ভুল বা Broad NAT Rule User Traffic-ও Translate করতে পারে।

IPsec-এর ক্ষেত্রে IKE সাধারণত UDP 500 এবং NAT-T সাধারণত UDP 4500 ব্যবহার করে। GRE হলো IP Protocol 47, কোনো Port নয়।

### 18.4 Tunnel Up, OSPF Full, কিন্তু Traffic যাচ্ছে না

Tunnel Up ও OSPF Full শুধু Tunnel Interface এবং OSPF Adjacency-এর অবস্থা প্রমাণ করে। এগুলো IPsec Data Plane বা Application Reachability নিশ্চিত করে না।

এই ক্রমে পরীক্ষা করুন:

1. IPsec Encapsulation/Decapsulation Counter বাড়ছে কি না।
2. Destination Prefix LSDB, RIB ও FIB-এ আছে কি না।
3. Remote Side-এ Return Route আছে কি না।
4. NAT Inter-site Traffic Translate করছে কি না।
5. Firewall/ACL দুই দিকের Traffic Allow করছে কি না।
6. MTU, Fragmentation ও PMTUD সমস্যা আছে কি না।
7. DNS, Server Firewall ও Application Service ঠিক আছে কি না।

Small Ping কাজ করলেও বড় Packet বা Application Traffic ব্যর্থ হতে পারে। দুই দিকেই Test করুন।

### 18.5 Remote Access হারানোর ঝুঁকি

ভুল Default Route, Broad NAT Rule, Redistribution বা Firewall Change করলে OSPF Neighbor Full থাকা সত্ত্বেও Management Access বিচ্ছিন্ন হতে পারে।

Remote Change-এর আগে:

- Backup/Export নিন।
- Console বা Out-of-band Access নিশ্চিত করুন।
- Rollback Timer/Safe Mode থাকলে ব্যবহার করুন।
- Existing NAT Rule Order ও Route Preference সংরক্ষণ করুন।
- Underlay Route Tunnel-এর ভেতর দিয়ে Recursive হচ্ছে কি না দেখুন।
- একবারে একটি Layer পরিবর্তন করুন।
- Application ও Management Access দুটোই যাচাই করুন।

Live Branch-এ Recovery Path ছাড়া Broad NAT, Default Route বা Redistribution Change করবেন না।

---

# 19. Enterprise Design ও Change Management

- Area 0 Contiguous রাখার চেষ্টা করুন।
- Area Boundary পরিকল্পনা করে নির্ধারণ করুন।
- Stub/NSSA শুধু Routing Requirement উপযুক্ত হলে ব্যবহার করুন।
- Virtual Link-কে সাধারণ Design Solution হিসেবে ব্যবহার করবেন না।
- Address Plan সমর্থন করলে Summarization করুন।
- Redistribution-এ Explicit Route Policy ও Prefix Filter ব্যবহার করুন।
- Reference Bandwidth ও Metric Policy Standardize করুন।
- Stable ও Unique Router ID ব্যবহার করুন।
- Neighbor Change, Route Churn, CPU, Interface Error ও Convergence Monitor করুন।
- Change-এর আগে Baseline, Backup, Scope, Dependency ও Rollback প্রস্তুত রাখুন।
- Change-এর পরে Neighbor, LSDB, Routing Table, Forwarding Path এবং Application Reachability যাচাই করুন।

## Static Routing, OSPF ও BGP: কখন কোনটি?

| Method | সাধারণ ব্যবহার | শক্তি |
|---|---|---|
| Static Routing | ছোট বা নিয়ন্ত্রিত Path | সহজ ও Predictable |
| OSPF | Internal Enterprise Routing | Dynamic Topology Learning |
| BGP | Inter-domain ও Policy-driven Routing | Scalable Policy Control |

একটি Enterprise Network-এ Static Routing, OSPF ও BGP একসঙ্গে থাকতে পারে।

---

# 20. Lab Practice ও Learning Checklist

প্রতিটি Lab নিজে Configure করে Output Document করুন।

- [ ] দুই Router-এর মধ্যে OSPFv2 Point-to-Point Adjacency তৈরি করুন।
- [ ] একটি Passive LAN যোগ করে Prefix Advertise হচ্ছে কি না দেখুন।
- [ ] Hello, DBD, LSR, LSU ও LSAck Packet পর্যবেক্ষণ করুন।
- [ ] তিন Router-এর Broadcast Segment তৈরি করে DR, BDR ও DROTHER চিহ্নিত করুন।
- [ ] Area 0-এর সঙ্গে আরেকটি Area যুক্ত করুন।
- [ ] Normal, Stub, Totally Stubby, NSSA ও Totally NSSA তুলনা করুন।
- [ ] LSDB-তে Type 3, 4, 5 ও 7 LSA দেখুন।
- [ ] Isolated Lab-এ Virtual Link তৈরি করুন।
- [ ] Cost পরিবর্তন করে Path Selection ও ECMP পরীক্ষা করুন।
- [ ] IPv6-এর জন্য OSPFv3 Configure করুন।
- [ ] একটি Controlled Prefix Redistribute করে Filter করুন।
- [ ] ইচ্ছাকৃতভাবে Timer, Network Type ও MTU Mismatch তৈরি করে Symptoms Document করুন।
- [ ] GRE এবং GRE over IPsec-এর ওপর OSPF চালান।
- [ ] ভুল GRE Point-to-Point IP/Prefix দিয়ে সমস্যা পর্যবেক্ষণ করুন।
- [ ] NAT Exemption ও Broad NAT Rule-এর প্রভাব Lab-এ পরীক্ষা করুন।
- [ ] GRE ও OSPF Up/Full হলেও IPsec Counter, Route, Return Path, Firewall বা MTU-এর কারণে Application Failure তৈরি করে Troubleshoot করুন।
- [ ] Remote Management Access হারানোর ঝুঁকিসহ Route/NAT Change-এর Rollback অনুশীলন করুন।

---

# 21. গুরুত্বপূর্ণ Glossary

| Term | সহজ বাংলা অর্থ |
|---|---|
| Routing | এক Network থেকে অন্য Network-এ Packet পাঠানোর পথ নির্ধারণ |
| IGP | একই Organization/Autonomous System-এর ভেতরের Routing Protocol |
| Link-State | Router-এর Link ও Topology সম্পর্কিত তথ্যভিত্তিক Routing পদ্ধতি |
| Neighbor | OSPF-এ আবিষ্কৃত অন্য Router |
| Adjacency | OSPF Router-এর মধ্যে Database Synchronization সম্পর্ক |
| LSDB | Link-State Database; Topology Information-এর সংগ্রহ |
| LSA | Link-State Advertisement; OSPF Topology/Reachability তথ্য |
| SPF | Shortest Path First Algorithm |
| Area | OSPF Domain-এর Logical ভাগ |
| ABR | Area Border Router |
| ASBR | Autonomous System Boundary Router |
| DR | Designated Router |
| BDR | Backup Designated Router |
| ECMP | একাধিক Equal-Cost Path ব্যবহার |
| Redistribution | অন্য Routing Source থেকে Route OSPF-এ আনা |
| RIB | Routing Information Base; Routing Table-এর তথ্য |
| FIB | Forwarding Information Base; Packet Forwarding-এর জন্য ব্যবহৃত তথ্য |
| MTU | একটি Interface/Path-এ বহনযোগ্য Packet-এর সর্বোচ্চ Size |
| GRE | Generic Routing Encapsulation Tunnel |
| IPsec | IP Traffic Protect করার Security Framework |
| NAT | Network Address Translation |
| Return Route | Destination থেকে Source-এ ফেরার পথ |
| Convergence | Topology Change-এর পর Routing State স্থিতিশীল হওয়া |

---

## একজন NOC Engineer-এর জন্য শেষ কথা

OSPF Troubleshooting মানে শুধু Neighbor Full করানো নয়।

একজন ভালো Network Engineer জানেন:

- Route কোথা থেকে এসেছে।
- কোন LSA সেটিকে সমর্থন করছে।
- কোন Area দিয়ে Prefix এসেছে।
- Router কেন একটি Path নির্বাচন করেছে।
- Route RIB-এ থাকলেও Traffic কেন ব্যর্থ হতে পারে।
- Change করলে কোন Service বা Remote Access প্রভাবিত হতে পারে।

**Command মুখস্থ করলে Configuration করা যায়। কিন্তু Protocol-এর Logic বুঝলে Root Cause বের করা যায়।**

---

## Authorship

এই গাইডের Technical Knowledge, Configuration Pattern এবং Troubleshooting Approach আমার নিজস্ব অভিজ্ঞতা, অধ্যয়ন এবং Vendor Documentation ও Engineering Guideline বোঝার ভিত্তিতে প্রস্তুত। প্রকাশিত কনটেন্টের দায়িত্ব আমি নিজেই গ্রহণ করছি।

## Reference

- [English: OSPF Fundamentals to Advanced Enterprise Routing](./ospf-fundamentals-enterprise-reference.md)
- [Cisco OSPF Documentation](https://www.cisco.com/)
- [Juniper OSPF Documentation](https://www.juniper.net/documentation/)
- [MikroTik RouterOS Documentation](https://help.mikrotik.com/docs/)
- [Huawei Documentation](https://support.huawei.com/)

> **Documentation Note:** Command ও Feature Support Platform, Model এবং Software Release অনুযায়ী পরিবর্তিত হতে পারে। কোনো উদাহরণ Lab-tested বা Production-verified বলা যাবে না, যতক্ষণ না সেটি নির্দিষ্ট Platform ও Release-এ বাস্তবে পরীক্ষা করা হয়েছে।


---

# Appendix A — Vendor-wise Command Output ও বাংলা ব্যাখ্যা

এই Appendix-এ Cisco IOS, Juniper Junos, MikroTik RouterOS 6/7 এবং Huawei VRP-এর গুরুত্বপূর্ণ NOC Command-এর পাশে Sample Output ও তার ব্যাখ্যা দেওয়া হয়েছে।

> **Sample Output সম্পর্কে:** নিচের Output-গুলো Representative Lab Sample; নির্দিষ্ট Physical Device থেকে Capture করা নয়। Model, Software Release, Interface Name, Configuration ও Platform অনুযায়ী Field/Formatting ভিন্ন হতে পারে। নিজের Device-এ Command চালিয়ে পাওয়া Output-ই চূড়ান্ত Evidence হিসেবে ব্যবহার করবেন।

## A1. Cisco IOS

### Neighbor যাচাই

Command:

```text
show ip ospf neighbor
```

Sample:

```text
Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2           0   FULL/-          00:00:34    10.10.10.2      GigabitEthernet0/0
```

ব্যাখ্যা:

- `Neighbor ID 2.2.2.2`: পাশের Router-এর OSPF Router ID।
- `FULL/-`: Database Synchronization সম্পন্ন। Point-to-Point Link-এ DR/BDR Role নেই।
- `Dead Time`: এই সময়ের মধ্যে Hello না এলে Neighbor Down হতে পারে।
- `Address`: Neighbor-এর Interface IP।
- `Interface`: Local Interface, যেটি দিয়ে Neighbor পাওয়া যাচ্ছে।

Neighbor না দেখালে Interface, IP/Subnet, OSPF Enable, Area, Hello/Dead Timer, Authentication এবং ACL/Firewall-এ IP Protocol 89 Block হচ্ছে কি না পরীক্ষা করুন।

### OSPF Route যাচাই

Command:

```text
show ip route ospf
```

Sample:

```text
O    192.168.20.0/24 [110/2] via 10.10.10.2, 00:02:14, GigabitEthernet0/0
```

ব্যাখ্যা:

- `O`: Intra-area OSPF Route।
- `192.168.20.0/24`: শেখা Destination Prefix।
- `110`: Cisco IOS-এ OSPF-এর Administrative Distance।
- `2`: OSPF Metric/Cost।
- `via 10.10.10.2`: Next Hop।
- শেষের অংশে Egress Interface দেখা যায়।

Route না থাকলে `show ip ospf database` দিয়ে LSA আছে কি না দেখুন। LSDB-তে Prefix থাকলেও Routing Table-এ না এলে Route Preference, Filtering, Area Type ও Next-Hop Reachability পরীক্ষা করুন।

### LSDB যাচাই

Command:

```text
show ip ospf database
```

Sample:

```text
            OSPF Router with ID (1.1.1.1)

                Router Link States (Area 0)

Link ID         ADV Router      Age   Seq#       Checksum
1.1.1.1         1.1.1.1         420   0x80000005 0x1234
2.2.2.2         2.2.2.2         395   0x80000004 0x5678

                Net Link States (Area 0)

Link ID         ADV Router      Age   Seq#       Checksum
10.10.10.1      1.1.1.1         395   0x80000002 0x9ABC
```

ব্যাখ্যা:

- Router Link States হলো Type 1 Router LSA।
- Net Link States হলো Type 2 Network LSA।
- `ADV Router` হলো LSA Originator।
- `Age` সময়ের সঙ্গে বাড়ে; LSA Refresh/Update হলে পরিবর্তিত হয়।
- Sequence Number LSA Version শনাক্ত করতে সাহায্য করে।

## A2. Juniper Junos

### Neighbor যাচাই

Command:

```text
show ospf neighbor
```

Sample:

```text
Address          Interface              State     ID
10.10.10.1       ge-0/0/0.0             Full      1.1.1.1
```

ব্যাখ্যা:

- `Address`: Neighbor-এর Interface Address।
- `Interface`: Local OSPF Interface।
- `State Full`: Adjacency Database Synchronization সম্পন্ন।
- `ID`: Neighbor Router ID।

Full না হলে `show ospf interface` দিয়ে Area, Interface State ও Timer দেখুন এবং দুই প্রান্তের Configuration তুলনা করুন।

### OSPF Route যাচাই

Command:

```text
show route protocol ospf
```

Sample:

```text
192.168.20.0/24  *[OSPF/10] 00:03:12, metric 2
                    > to 10.10.10.1 via ge-0/0/0.0
```

ব্যাখ্যা:

- `OSPF/10`: Route Protocol OSPF এবং Junos Preference 10।
- `metric 2`: OSPF Cost।
- `*`: Active Route।
- `>`: নির্বাচিত Next Hop নির্দেশ করে।
- `via`: Egress Interface।

Junos-এ Preference ও OSPF Metric এক জিনিস নয়। Preference Route Source নির্বাচন করে; Metric OSPF Path Cost।

### OSPF Database যাচাই

Command:

```text
show ospf database
```

Sample:

```text
Area 0.0.0.0:
  Type       ID          Adv Rtr     Seq         Age
  Router     1.1.1.1     1.1.1.1     0x80000005  420
  Router     2.2.2.2     2.2.2.2     0x80000004  395
```

ব্যাখ্যা:

- `Area 0.0.0.0`: Backbone Area।
- `Type Router`: Type 1 Router LSA।
- `ID`: LSA Identifier।
- `Adv Rtr`: LSA Originator।
- `Seq`: LSA Sequence Number।
- `Age`: LSA Age।

## A3. MikroTik RouterOS 6

### Neighbor যাচাই

Command:

```routeros
/routing ospf neighbor print detail
```

Sample:

```text
0 instance=default router-id=2.2.2.2 address=10.10.10.2
  interface=ether1 state=Full
```

ব্যাখ্যা:

- `router-id`: Neighbor-এর OSPF Router ID।
- `address`: Neighbor Interface Address।
- `interface`: Local Interface।
- `state=Full`: Database Synchronization সম্পন্ন।

Neighbor না থাকলে `/routing ospf interface print detail` এবং `/routing ospf network print` দিয়ে Interface ও Network Selection যাচাই করুন।

### OSPF Route যাচাই

Command:

```routeros
/ip route print where ospf
```

Sample:

```text
DAo  dst-address=192.168.20.0/24 gateway=10.10.10.2
    distance=110 scope=20 target-scope=10
```

ব্যাখ্যা:

- `DAo`: Dynamic, Active এবং OSPF Route Flag।
- `dst-address`: Destination Prefix।
- `gateway`: Next Hop।
- `distance`: Route Distance; RouterOS 6-এ OSPF-এর Default Distance সাধারণত 110।

### Interface ও LSA যাচাই

Command:

```routeros
/routing ospf interface print detail
/routing ospf lsa print
```

Sample Interface Output:

```text
0 interface=ether1 cost=10 network-type=point-to-point
  hello-interval=10s dead-interval=40s
```

Sample LSA Output:

```text
area=backbone type=router id=1.1.1.1
age=00:02:10 sequence-number=0x80000005
```

ব্যাখ্যা:

- Interface Output-এ Cost, Network Type এবং Timer দেখুন।
- LSA Output-এ Area, LSA Type, Advertising Router, Age ও Sequence Number যাচাই করুন।
- RouterOS 6-এর Menu ও Field RouterOS 7-এর থেকে আলাদা।

## A4. MikroTik RouterOS 7

### Neighbor যাচাই

Command:

```routeros
/routing ospf neighbor print detail
```

Sample:

```text
instance=ospf-v2 router-id=2.2.2.2
  address=10.10.10.2 interface=ether1
  state=Full
```

ব্যাখ্যা:

- Neighbor Router ID ও Address মিলিয়ে সঠিক Router শনাক্ত করুন।
- `state=Full` মানে Adjacency Database Synchronize হয়েছে।
- Interface Name দেখে কোন Link দিয়ে Neighbor তৈরি হয়েছে বুঝুন।

### OSPF Route যাচাই

Command:

```routeros
/routing/route/print where protocol=ospf
```

Sample:

```text
DAo  dst-address=192.168.20.0/24
    gateway=10.10.10.2%ether1
    distance=110
```

ব্যাখ্যা:

- `DAo`: Dynamic, Active OSPF Route।
- `dst-address`: Destination Prefix।
- `gateway`: Next Hop ও Interface।
- `distance`: Route Selection-এর Administrative Distance।

RouterOS 7-এ Routing Table ও Routing Rule থাকলে Route কোন Table-এ Install হয়েছে তাও যাচাই করুন।

### Interface Template ও LSDB যাচাই

Command:

```routeros
/routing ospf interface-template print detail
/routing ospf lsa print detail
```

Sample Template Output:

```text
0 area=backbone interfaces=ether1 type=ptp
  cost=10
1 area=backbone interfaces=bridge-lan passive
```

ব্যাখ্যা:

- `interfaces=ether1`: কোন Interface Template-এর আওতায়।
- `type=ptp`: Point-to-Point Network Type।
- `cost=10`: OSPF Interface Cost।
- `passive`: LAN Prefix Advertise হতে পারে, কিন্তু ওই Interface দিয়ে OSPF Hello পাঠানো হবে না।

RouterOS 7-এর OSPF Configuration Template-ভিত্তিক; RouterOS 6-এর `/routing ospf network` Syntax এখানে ব্যবহার করবেন না।

## A5. Huawei VRP

### Neighbor যাচাই

Command:

```text
display ospf peer
```

Sample:

```text
OSPF Process 1 with Router ID 1.1.1.5
Peer Statistic Information

Area 0.0.0.0 interface 10.10.10.2(GigabitEthernet0/0/0)
Neighbor ID: 2.2.2.2
State: Full
```

ব্যাখ্যা:

- `OSPF Process 1`: OSPF Process ID।
- `Area 0.0.0.0`: Neighbor কোন Area-তে।
- `Neighbor ID`: Neighbor Router ID।
- `State: Full`: Adjacency সম্পন্ন।

### OSPF Route যাচাই

Command:

```text
display ip routing-table protocol ospf
```

Sample:

```text
Destination/Mask    Proto  Pre  Cost  NextHop       Interface
192.168.20.0/24     OSPF   10   2     10.10.10.2    GE0/0/0
```

ব্যাখ্যা:

- `Proto OSPF`: Route OSPF থেকে এসেছে।
- `Pre 10`: Huawei VRP-এর Route Preference; এটি OSPF Cost নয়।
- `Cost 2`: OSPF Metric।
- `NextHop`: পরবর্তী Router।
- `Interface`: Egress Interface।

### OSPF LSDB যাচাই

Command:

```text
display ospf lsdb
```

Sample:

```text
          OSPF Process 1 with Router ID 1.1.1.5
                  Link State Database

Area: 0.0.0.0
Type       LinkState ID    AdvRouter    Age
Router     1.1.1.5         1.1.1.5      420
Router     2.2.2.2         2.2.2.2      395
```

ব্যাখ্যা:

- `Area`: LSA কোন Area-এর।
- `Type Router`: Type 1 Router LSA।
- `LinkState ID`: LSA Identifier।
- `AdvRouter`: LSA Originator।
- `Age`: LSA Age।

Interface Detail-এর জন্য `display ospf interface` ব্যবহার করুন। নির্দিষ্ট LSA-এর Detail Command VRP Release অনুযায়ী যাচাই করুন।

## A6. NOC Shift-এ Output দেখে সিদ্ধান্ত নেওয়া

একটি Branch-এর Prefix `192.168.20.0/24`, Router ID `2.2.2.2`, WAN Next Hop `10.10.10.2` ধরে নিন।

| কী দেখলেন | এর অর্থ | পরবর্তী পদক্ষেপ |
|---|---|---|
| Neighbor নেই | OSPF Adjacency তৈরি হয়নি | Interface, IP, Hello, Area, Timer, Authentication ও Protocol 89 পরীক্ষা |
| Neighbor Init | Bidirectional Hello নিশ্চিত হয়নি | দুই দিকের Hello, Multicast ও ACL পরীক্ষা |
| ExStart/Exchange-এ আটকে | Database Negotiation/Exchange সম্পন্ন হচ্ছে না | MTU, Duplicate Router ID, DBD ও Packet Loss পরীক্ষা |
| Neighbor Full, Prefix নেই | Adjacency আছে, প্রত্যাশিত Route পাওয়া যাচ্ছে না | LSDB, LSA Type, Area, Filtering ও Redistribution পরীক্ষা |
| Prefix RIB-এ আছে, Traffic ব্যর্থ | Control Plane ঠিক হলেও Forwarding/Data Plane সমস্যা থাকতে পারে | FIB, Next Hop, Return Route, NAT, Firewall, MTU ও Application পরীক্ষা |

### NOC Ticket-এ কী লিখবেন?

শুধু “OSPF Down” লিখবেন না। Evidence-সহ লিখুন:

- Device/Hostname ও Interface
- Local এবং Neighbor Router ID
- Neighbor State এবং কখন থেকে সমস্যা
- Interface Status, Error Counter ও Link Event
- Area, Hello/Dead Timer, Network Type ও MTU
- Expected Prefix এবং LSDB/RIB-এ তার অবস্থা
- Test করা Source/Destination এবং Result
- সাম্প্রতিক Change থাকলে Change Reference
- কী পদক্ষেপ নেওয়া হয়েছে এবং Rollback/Next Action কী

**মনে রাখুন:** Command-এর Output হলো Evidence। সেই Evidence থেকে Hypothesis তৈরি করুন, পরের Test দিয়ে Hypothesis যাচাই করুন, তারপর Root Cause নির্ধারণ করুন। অনুমান করে Production Configuration পরিবর্তন করবেন না।


---

# Appendix B — বাস্তব NOC Troubleshooting Scenario Playbook

এই অংশে প্রতিটি Case একই ছয় ধাপে সাজানো: **Problem → Command → Sample Output → Root Cause → Fix → Verification**। Sample-গুলো শেখার সুবিধার জন্য তৈরি Representative Output; Live Device Capture নয়। Production-এ Change করার আগে Peer Configuration, Maintenance Window, Backup এবং Rollback Plan নিশ্চিত করুন।

## Case 1 — OSPF Neighbor একেবারেই দেখা যাচ্ছে না

### 1. Problem
Branch Router থেকে Head Office Router-এর OSPF Neighbor দেখা যাচ্ছে না। WAN Interface Up, কিন্তু Neighbor Table খালি।

### 2. Command
Cisco IOS:
```text
show ip interface brief
show ip ospf interface
show ip ospf neighbor
show running-config | section router ospf
```

MikroTik RouterOS 7:
```routeros
/interface print
/routing ospf interface-template print detail
/routing ospf neighbor print detail
```

### 3. Sample Output
```text
Interface              IP-Address      Status     Protocol
GigabitEthernet0/0     10.10.10.1      up         up

Neighbor ID     State       Address       Interface
<no neighbors>
```

### 4. Root Cause কীভাবে খুঁজবেন
Interface Up/Up মানে Physical ও Line Protocol সচল; এটি OSPF সচল থাকার নিশ্চয়তা নয়। দুই প্রান্তে যাচাই করুন:

- একই Link Subnet-এ সঠিক IP Address আছে কি না।
- Interface-এ OSPF Enable হয়েছে কি না অথবা সঠিক Network/Template Match করছে কি না।
- Area ID, Hello/Dead Timer এবং Authentication সামঞ্জস্যপূর্ণ কি না।
- OSPF Packet, অর্থাৎ IP Protocol 89, ACL/Firewall-এ Block হচ্ছে কি না।
- Interface Passive করা আছে কি না।
- OSPF Network Type ও Multicast/Unicast আচরণে অসামঞ্জস্য আছে কি না।

### 5. Fix
যে Parameter ভুল পাওয়া গেছে শুধু সেটিই সংশোধন করুন। উদাহরণস্বরূপ, সঠিক Interface-কে OSPF Area-তে যুক্ত করুন, ভুল Timer/Authentication সামঞ্জস্য করুন, অথবা প্রয়োজনীয় Protocol 89 Traffic Allow করুন। অজানা Configuration অন্ধভাবে Replace করবেন না।

### 6. Verification
- Neighbor Table-এ সঠিক Router ID এসেছে কি না।
- Neighbor State Full হয়েছে কি না।
- Expected Prefix LSDB ও Routing Table-এ এসেছে কি না।
- Branch থেকে অনুমোদিত Test Destination-এ দুই দিকের Connectivity কাজ করছে কি না।

## Case 2 — Neighbor Init State-এ আটকে আছে

### 1. Problem
Neighbor দেখা যাচ্ছে, কিন্তু State Init। অর্থাৎ Hello Packet পাওয়া যাচ্ছে, কিন্তু নিজের Router ID-সহ Hello-তে Neighbor-কে Bidirectional ভাবে দেখা যাচ্ছে না।

### 2. Command
Cisco IOS:
```text
show ip ospf neighbor
show ip ospf interface
show access-lists
```

Packet Verification:
```text
debug ip ospf hello
```
সতর্কতা: Production Router-এ Debug CPU/Log Load বাড়াতে পারে। অনুমোদিত Maintenance Window ও সীমিত সময় ছাড়া চালাবেন না। সম্ভব হলে Packet Capture ব্যবহার করুন।

### 3. Sample Output
```text
Neighbor ID     State       Address       Interface
2.2.2.2         INIT/-      10.10.10.2    GigabitEthernet0/0
```

### 4. Root Cause কীভাবে খুঁজবেন
- এক Router-এর Hello অন্য Router-এ যাচ্ছে, কিন্তু Return Hello সঠিকভাবে আসছে কি না।
- Multicast Address 224.0.0.5/224.0.0.6 বা Network Type অনুযায়ী Packet Delivery ঠিক আছে কি না।
- ACL, Firewall, L2 Multicast Filtering বা Unidirectional Link আছে কি না।
- দুই পাশের Interface একই Segment-এ আছে কি না।

### 5. Fix
Packet Capture ও Interface Counter দিয়ে যে Direction-এ Hello হারাচ্ছে সেটি শনাক্ত করুন। ACL/Multicast Filtering বা L2 সমস্যা সংশোধন করুন। শুধু Neighbor Reset করে সমস্যাকে আড়াল করবেন না।

### 6. Verification
দুই প্রান্তে Neighbor State অগ্রসর হয়ে Full হচ্ছে কি না এবং Hello/Dead Timer স্বাভাবিকভাবে Refresh হচ্ছে কি না দেখুন।

## Case 3 — ExStart বা Exchange State-এ আটকে আছে

### 1. Problem
OSPF Neighbor ExStart/Exchange-এ আটকে আছে। সাধারণ কারণগুলোর মধ্যে MTU Mismatch এবং Database Description (DBD) Packet Exchange সমস্যা রয়েছে।

### 2. Command
Cisco IOS:
```text
show ip ospf neighbor
show ip interface GigabitEthernet0/0
show interfaces GigabitEthernet0/0
```

Juniper Junos:
```text
show ospf neighbor
show interfaces ge-0/0/0 extensive
show ospf interface
```

### 3. Sample Output
```text
Neighbor ID     State        Address       Interface
2.2.2.2         EXSTART/-    10.10.10.2    GigabitEthernet0/0

Local interface MTU: 1500
Peer interface MTU:  1400
```

### 4. Root Cause কীভাবে খুঁজবেন
Sample-এ Local MTU 1500 এবং Peer MTU 1400 দেখানো হয়েছে। বাস্তবে দুই প্রান্তের Layer-3 MTU ও DBD Negotiation পরীক্ষা করুন। একই সঙ্গে Duplicate Router ID, Packet Loss, Control Plane Filtering এবং Vendor Interoperability যাচাই করুন।

### 5. Fix
End-to-end Design অনুযায়ী দুই পাশে MTU সামঞ্জস্য করুন। MTU পরিবর্তন সম্ভব না হলে Vendor ও Platform-এর সমর্থিত OSPF MTU Handling Option বিবেচনা করুন; এটি Compatibility Workaround, প্রকৃত MTU সমস্যার বিকল্প সমাধান নয়। Duplicate Router ID থাকলে প্রতিটি Router-কে Unique ID দিন।

### 6. Verification
Neighbor Full হয়েছে কি না, DBD Retransmission বন্ধ হয়েছে কি না, LSDB Synchronize হয়েছে কি না এবং Expected Route Install হয়েছে কি না দেখুন।

## Case 4 — Neighbor Full, কিন্তু Branch Prefix Routing Table-এ নেই

### 1. Problem
OSPF Neighbor Full, কিন্তু Head Office থেকে Branch LAN Prefix `192.168.20.0/24` শেখা যাচ্ছে না।

### 2. Command
Cisco IOS:
```text
show ip ospf database
show ip route 192.168.20.0
show ip ospf interface
```

Juniper Junos:
```text
show ospf database
show route 192.168.20.0/24 exact
```

### 3. Sample Output
```text
Neighbor ID     State
2.2.2.2         FULL/-

OSPF Database:
Router Link States (Area 0)
1.1.1.1         1.1.1.1
2.2.2.2         2.2.2.2

Route Lookup:
% Network not in table
```

### 4. Root Cause কীভাবে খুঁজবেন
Neighbor Full হওয়া মানে Adjacency হয়েছে; সব Prefix সঠিকভাবে Advertise হচ্ছে, এমন নয়।

- Branch LAN Interface Up/Up কি না।
- LAN Interface OSPF Process/Area-তে যুক্ত কি না।
- Passive Interface হলেও Prefix Advertise হচ্ছে কি না।
- Branch Router-এর Type 1 Router LSA-তে LAN Network উপস্থিত কি না।
- Area Type, Prefix Filtering, Summarization বা Redistribution Policy Prefix আটকে দিচ্ছে কি না।
- Prefix ভুল Mask দিয়ে Advertise হয়েছে কি না।

### 5. Fix
সঠিক LAN Interface/Prefix OSPF-এ Advertise করুন। Passive Interface প্রয়োজন হলে Passive রেখেই Prefix Advertise করুন। Filter বা Area Design ভুল হলে Change Review করে সংশোধন করুন।

### 6. Verification
LSDB-তে সংশ্লিষ্ট LSA/Prefix দেখুন, তারপর Routing Table-এ Route Install হয়েছে কি না এবং Next Hop Reachable কি না যাচাই করুন।

## Case 5 — Route আছে, কিন্তু Application/Server Access হচ্ছে না

### 1. Problem
Branch Router-এ OSPF Neighbor Full এবং Server Prefix Routing Table-এ আছে। তারপরও Branch User Head Office Server-এ Access করতে পারছে না।

### 2. Command
Cisco IOS:
```text
show ip route <server-ip>
show ip cef <server-ip>
show access-lists
traceroute <server-ip>
```

MikroTik RouterOS 7:
```routeros
/routing/route/print detail
/ip/route/check <server-ip>
/ip/firewall/filter/print stats
/ip/firewall/nat/print stats
/tool/traceroute <server-ip>
```

### 3. Sample Output
```text
Routing Table:
192.168.10.0/24 via 10.10.10.1

Ping:
Request timed out.

Traceroute:
1  10.10.10.1
2  * * *
```

### 4. Root Cause কীভাবে খুঁজবেন
এখানে OSPF-কে একমাত্র সন্দেহভাজন ভাববেন না। পরীক্ষা করুন:

- Source ও Destination-এর Forward Route এবং Return Route।
- Intermediate Router-এর FIB/CEF বা Actual Forwarding Entry।
- Firewall Policy, Security Zone এবং ACL।
- NAT Rule ভুল Source/Destination Translate করছে কি না।
- GRE/IPsec Tunnel-এর Data Plane ও IPsec Encapsulation/Decapsulation Counter।
- MTU, Fragmentation, TCP MSS এবং PMTUD।
- Server-এর Local Firewall, Default Gateway, Service Port ও Application Health।

### 5. Fix
যে Layer-এ Packet Drop হচ্ছে সেটি Evidence দিয়ে শনাক্ত করুন। Return Route, Firewall Policy, NAT Exemption/Rule Order, Tunnel Selector বা MTU Design সংশোধন করুন। প্রয়োজন ছাড়া NAT বা Firewall Rule Broad করবেন না।

### 6. Verification
- Router থেকে Source Address নির্দিষ্ট করে Ping/Traceroute।
- দুই প্রান্তে Packet Counter ও Firewall Hit Count।
- Server থেকে Return Path।
- প্রয়োজনীয় TCP Port ও Application-Level Test।
- একাধিক User/Service থেকে অনুমোদিত End-to-End Test।

## Case 6 — OSPF Neighbor বারবার Down/Up হচ্ছে

### 1. Problem
NOC Dashboard-এ একই Branch-এর OSPF Neighbor বারবার Down/Up দেখাচ্ছে। কিছু সময় Service সচল, কিছু সময় Packet Loss হয়।

### 2. Command
Cisco IOS:
```text
show ip ospf neighbor
show ip ospf interface
show interfaces GigabitEthernet0/0
show logging
```

MikroTik RouterOS:
```routeros
/routing ospf neighbor print detail
/interface monitor-traffic ether1
/log print where topics~"ospf"
```

### 3. Sample Output
```text
Neighbor ID     State       Dead Time
2.2.2.2         FULL/-      00:00:32

System Log:
OSPF neighbor 2.2.2.2 state changed from Full to Down
OSPF neighbor 2.2.2.2 state changed from Down to Full
```

### 4. Root Cause কীভাবে খুঁজবেন
- Interface CRC/Input Error, Flap বা Physical Link Event।
- WAN Packet Loss, Congestion, Microburst বা High Latency।
- CPU/Control Plane Utilization এবং Hello Processing Delay।
- Hello/Dead Timer Mismatch বা Timer খুব Aggressive কি না।
- GRE/IPsec Tunnel Rekey, Underlay Route Change বা Tunnel Flap।
- MTU/Fragmentation এবং Control Plane Policing।

### 5. Fix
প্রথমে Underlay Link ও Transport Stability ঠিক করুন। প্রয়োজন হলে Design অনুযায়ী Timer পরিবর্তন করুন, কিন্তু Timer বাড়িয়ে প্রকৃত Packet Loss বা Link Fault লুকাবেন না। Tunnel Rekey/Failover Event এবং Routing Convergence একসঙ্গে বিশ্লেষণ করুন।

### 6. Verification
একটি পর্যাপ্ত পর্যবেক্ষণ সময় ধরে Neighbor State Stable কি না, Interface Error বাড়ছে কি না, Packet Loss আছে কি না এবং Application Session স্বাভাবিক কি না দেখুন। Incident Timeline ও Change Reference Ticket-এ রাখুন।

## Case 7 — GRE Tunnel Up এবং OSPF Full, কিন্তু IPsec Data Traffic চলছে না

### 1. Problem
GRE Tunnel Interface Up এবং OSPF Neighbor Full। কিন্তু Tunnel দিয়ে User Traffic যাচ্ছে না অথবা একদিকে যাচ্ছে, অন্যদিকে ফিরছে না।

### 2. Command
Cisco IOS:
```text
show interface tunnel0
show crypto ikev2 sa
show crypto ipsec sa
show ip route <remote-lan-prefix>
show access-lists
```

MikroTik RouterOS:
```routeros
/interface gre print detail
/ip/ipsec/active-peers/print
/ip/ipsec/installed-sa/print
/ip/route/print detail
/ip/firewall/filter/print stats
```

### 3. Sample Output
```text
Tunnel0 is up, line protocol is up

OSPF Neighbor:
2.2.2.2  FULL

IPsec SA:
encaps: 0
decaps: 0
```

### 4. Root Cause কীভাবে খুঁজবেন
Tunnel Up ও OSPF Full Control Plane/Logical Tunnel Reachability দেখায়; User Data IPsec দিয়ে Encrypt/Decrypt হচ্ছে কি না তা প্রমাণ করে না।

- IKE/IPsec SA Established এবং Correct Peer/Selectors আছে কি না।
- Traffic Selector বা Crypto ACL-এ GRE/Protected Subnet Match হচ্ছে কি না।
- NAT-T/Firewall-এ প্রয়োজনীয় IKE, ESP বা NAT-T Traffic Allow আছে কি না।
- GRE Outer Endpoint-এর Underlay Route সঠিক কি না।
- Remote LAN-এর Return Route আছে কি না।
- NAT Rule GRE/Protected Traffic ভুলভাবে Translate করছে কি না।
- MTU/MSS ও Fragmentation সমস্যা আছে কি না।

### 5. Fix
IPsec Selector, Peer, Firewall/NAT Policy, Underlay Route ও Return Path সঠিকভাবে মিলিয়ে নিন। NAT Exemption বা Policy Order প্রয়োজন হলে Change Review করে সংশোধন করুন। শুধু Tunnel Interface Restart করে Incident বন্ধ করবেন না।

### 6. Verification
IPsec Encaps/Decaps Counter বাড়ছে কি না, দুই দিকের Packet Capture-এ Traffic দেখা যাচ্ছে কি না, Remote Prefix ও Return Route সঠিক কি না এবং Application-Level Test সফল কি না যাচাই করুন।

---

## Appendix B-এর ব্যবহারবিধি

প্রতিটি Case-এ প্রথমে Problem Statement পড়ুন। Sample Output দেখে সম্ভাব্য কারণ লিখুন। তারপর নিজে Command চালিয়ে Evidence সংগ্রহ করুন। Root Cause নিশ্চিত না হওয়া পর্যন্ত Production Fix প্রয়োগ করবেন না।

**NOC Engineering Principle:** Neighbor State একটি Signal, Routing Table একটি Clue, Packet Flow হলো Evidence; আর End-to-End Service Test বলে দেয় ব্যবহারকারী আসলে Service পাচ্ছেন কি না।


---

# Appendix C — Router ID Auto-selection: Loopback নাকি Interface IP?

## ১. Router ID নিজে Configure না করলে কী হয়?

OSPF চালানোর জন্য প্রতিটি Router-এর একটি 32-bit Router ID প্রয়োজন। Administrator যদি Router ID manually Configure না করেন, তাহলে Operating System Router-এর Interface Address থেকে একটি IP নির্বাচন করে Router ID হিসেবে ব্যবহার করতে পারে।

কিন্তু গুরুত্বপূর্ণ বিষয় হলো, **সব Vendor একই নিয়মে Router ID নির্বাচন করে না।** কেউ Loopback-কে অগ্রাধিকার দেয়, কেউ Loopback-এর মধ্যে সর্বোচ্চ IP নেয়, আবার কেউ সর্বনিম্ন IP নির্বাচন করে।

Router ID দেখতে IPv4 Address-এর মতো হলেও এটি মূলত একটি Identifier। এটি অবশ্যই Reachable Interface IP হতে হবে এমন নয়। Enterprise Network-এ সাধারণত একটি Dedicated Loopback Address তৈরি করে সেটিকে Router ID হিসেবে manually Configure করা হয়।

## ২. Vendor অনুযায়ী Auto-selection Rules

| Platform | Router ID manually Configure না করলে |
|---|---|
| Cisco IOS / IOS XE | আগে Loopback Interface-এর IP বিবেচনা করে। একাধিক Loopback থাকলে সর্বোচ্চ Loopback IP নেয়। Loopback না থাকলে eligible Interface IP-গুলোর মধ্যে সর্বোচ্চ IP নেয়। OSPF Process Initialize হওয়ার সময় ID নির্বাচন হয়। |
| Juniper Junos | Default-এ সর্বনিম্ন configured physical Interface IP নির্বাচন করে। Loopback Configure থাকলে Loopback IP ব্যবহার করে; একাধিক Loopback থাকলে সর্বনিম্ন Loopback IP নেয়। routing-options router-id manually Configure করলে Auto-selection কার্যকর থাকে না। |
| Huawei VRP | Loopback Interface-গুলোর মধ্যে সর্বোচ্চ IP নির্বাচন করে। Loopback না থাকলে অন্য Interface-গুলোর মধ্যে সর্বোচ্চ IP নেয়। OSPF একবার Router ID নির্বাচন করার পর Interface Down হলেও সাধারণত সেটি ধরে রাখে। নতুন ID নিতে Router ID reconfigure এবং OSPF Process restart প্রয়োজন হতে পারে। |
| MikroTik RouterOS 7 | Default OSPF Instance সাধারণত main Routing Identity ব্যবহার করে। RouterOS /routing/id থেকে IP নির্বাচন করে। Default main Dynamic Selection-এ Main Routing Context-এর সর্বোচ্চ eligible IP নির্বাচিত হতে পারে। lowest, only-active, only-loopback ইত্যাদি Selection Policy-ও Configure করা যায়। |
| MikroTik RouterOS 6 | OSPF Instance-এ Router ID না দিলে RouterOS Router-এর Local IP Address থেকে একটি ID নির্বাচন করে। Cisco-এর মতো Loopback-first নিয়ম ধরে নেওয়া ঠিক নয়। RouterOS 6 ও 7-এর Configuration Model আলাদা। Predictable Result-এর জন্য Router ID manually Configure করুন। |

**মনে রাখবেন:** এটি OSPF Protocol-এর universal rule নয়; এটি Vendor Operating System-এর selection behavior। নির্দিষ্ট Device Model ও Software Release অনুযায়ী Documentation যাচাই করুন।

## ৩. একটি উদাহরণ দিয়ে বুঝি

ধরুন, একটি Router-এ নিচের IP Address-গুলো Configure করা আছে:

| Interface | IP Address |
|---|---|
| Loopback0 | 10.10.10.10/32 |
| Loopback1 | 10.10.10.20/32 |
| Ethernet0/0 | 192.0.2.2/30 |
| Ethernet0/1 | 198.51.100.2/30 |

এখন কোনো Router ID manually Configure করা হয়নি। Vendor অনুযায়ী সম্ভাব্য Selection হবে:

- **Cisco IOS:** 10.10.10.20 — Loopback-এর মধ্যে সর্বোচ্চ IP।
- **Juniper Junos:** 10.10.10.10 — Loopback-এর মধ্যে সর্বনিম্ন IP।
- **Huawei VRP:** 10.10.10.20 — Loopback-এর মধ্যে সর্বোচ্চ IP।
- **MikroTik RouterOS 7:** /routing/id-এর Selection Policy অনুযায়ী ID নির্বাচন হবে। Default main Dynamic Selection-এ সর্বোচ্চ eligible IP নির্বাচিত হতে পারে; Loopback-কে আলাদা অগ্রাধিকার ধরে নেওয়া যাবে না।
- **MikroTik RouterOS 6:** OSPF Instance-এ নির্বাচিত Router ID যাচাই করুন। নির্দিষ্ট Loopback Preference ধরে না নিয়ে manually Configure করাই ভালো।

এই উদাহরণ থেকে বোঝা যায়, Cisco-এর নিয়ম Juniper বা MikroTik-এ একইভাবে প্রয়োগ করা যাবে না।

## ৪. Manually Stable Router ID Configure করার পদ্ধতি

Enterprise Network-এ প্রতিটি Router-এর জন্য Unique ও Stable Router ID নির্ধারণ করা ভালো। সাধারণত একটি Dedicated Loopback Address ব্যবহার করা হয়। শুধু Loopback তৈরি করলেই হবে না; OSPF Process/Instance-এ সেটি Router ID হিসেবে manually Configure করতে হবে।

### Cisco IOS / IOS XE

Configuration:

    interface Loopback0
     ip address 10.10.10.10 255.255.255.255
    !
    router ospf 1
     router-id 10.10.10.10

Verification:

    show ip ospf
    show ip interface brief

ব্যাখ্যা:

- Loopback0: একটি Logical Interface।
- 10.10.10.10/32: Dedicated Loopback Address।
- router-id 10.10.10.10: OSPF Process-এর Router ID নির্দিষ্ট করে।
- show ip ospf: OSPF Process-এর নির্বাচিত Router ID যাচাই করে।

### Juniper Junos

Configuration:

    set interfaces lo0 unit 0 family inet address 10.10.10.10/32
    set routing-options router-id 10.10.10.10

Verification:

    show configuration routing-options router-id
    show ospf overview

ব্যাখ্যা:

- lo0: Juniper-এর Loopback Interface।
- routing-options router-id: Routing Engine-এর Router ID নির্ধারণ করে।
- show ospf overview: OSPF-এর Status ও Router ID যাচাই করতে সাহায্য করে।

### MikroTik RouterOS 6

Configuration:

    /interface bridge
    add name=loopback
    /ip address
    add address=10.10.10.10/32 interface=loopback
    /routing ospf instance
    set [find default=yes] router-id=10.10.10.10

Verification:

    /routing ospf instance print detail
    /routing ospf neighbor print detail

ব্যাখ্যা:

- RouterOS 6-এ সাধারণত একটি Empty Bridge-কে Logical Loopback হিসেবে ব্যবহার করা যায়।
- /32 Address-টি Loopback-এর জন্য ব্যবহার করা হয়েছে।
- OSPF Instance-এ Router ID manually নির্ধারণ করা হয়েছে।
- আপনার Router-এ Default Instance না থাকলে সঠিক Instance নির্বাচন করুন।

### MikroTik RouterOS 7

Configuration:

    /interface bridge
    add name=loopback
    /ip address
    add address=10.10.10.10/32 interface=loopback
    /routing ospf instance
    set [find name=ospf-v2] router-id=10.10.10.10

Verification:

    /routing/id/print detail
    /routing ospf instance print detail
    /routing ospf neighbor print detail

ব্যাখ্যা:

- RouterOS 7-এ /routing/id Dynamic Router Identity নির্বাচন নিয়ন্ত্রণ করে।
- OSPF Instance-এ সরাসরি একটি IP অথবা Routing Identity Name ব্যবহার করা যায়।
- ospf-v2-এর জায়গায় আপনার Configured OSPF Instance Name ব্যবহার করুন।
- Default Dynamic Identity ব্যবহার করলে /routing/id/print detail থেকে কোন IP নির্বাচিত হয়েছে যাচাই করুন।

### Huawei VRP

Configuration:

    system-view
    interface LoopBack0
     ip address 10.10.10.10 255.255.255.255
    quit
    ospf 1 router-id 10.10.10.10

Verification:

    display ospf brief
    display current-configuration | include ospf

ব্যাখ্যা:

- LoopBack0: Logical Loopback Interface।
- ospf 1: OSPF Process 1।
- router-id 10.10.10.10: OSPF Process-এর Router ID নির্দিষ্ট করে।
- Huawei VRP-এর Product ও Release অনুযায়ী Command/Output ভিন্ন হতে পারে। Target Device-এ Syntax যাচাই করুন।

## ৫. Production Network-এ কী কী বিষয় মনে রাখবেন?

১. **Unique Router ID:** একই OSPF Domain-এ দুইটি Router-এর Router ID একই হওয়া যাবে না।

২. **Stable Identity:** Transit Interface-এর IP-কে Router ID হিসেবে ব্যবহার না করে Dedicated Loopback ব্যবহার করা ভালো।

৩. **Loopback মানেই Auto Router ID নয়:** সব Vendor Loopback-কে একইভাবে অগ্রাধিকার দেয় না। তাই Loopback তৈরি করার পাশাপাশি OSPF-এ Router ID manually Configure করুন।

৪. **Router ID Change:** Running Network-এ Router ID পরিবর্তন করলে OSPF Process Restart বা Platform-specific Refresh প্রয়োজন হতে পারে। এতে Neighbor Adjacency Reset, LSA Update এবং সাময়িক Routing Interruption হতে পারে। Change Window, Impact Assessment ও Rollback Plan ছাড়া করবেন না।

৫. **Router ID বনাম Interface IP:** Router ID হলো Router-এর OSPF Identity। Neighbor-এর সঙ্গে Hello Packet আদান-প্রদানের Interface Address আলাদা হতে পারে।

৬. **Router ID বনাম DR/BDR:** DR/BDR Election-এ প্রথমে OSPF Interface Priority বিবেচনা করা হয়। Priority সমান হলে Router ID Tie-breaker হিসেবে কাজ করে।

## ৬. NOC Engineer-এর Verification Checklist

- [ ] OSPF Process/Instance থেকে বর্তমান Router ID দেখুন।
- [ ] Router ID manually Configure করা হয়েছে, নাকি Dynamic Selection হয়েছে তা যাচাই করুন।
- [ ] Dynamic হলে Vendor-এর Selection Policy এবং Interface IP-গুলো পরীক্ষা করুন।
- [ ] OSPF Domain-এ Duplicate Router ID আছে কি না দেখুন।
- [ ] Router ID Stable ও Documentation-এ নথিভুক্ত আছে কি না নিশ্চিত করুন।
- [ ] Router ID পরিবর্তনের আগে Neighbor Impact, Maintenance Window ও Rollback Plan প্রস্তুত রাখুন।

**Engineering Recommendation:** Enterprise Network-এ Unique Router ID manually Configure করুন। সম্ভব হলে Dedicated Loopback Address ব্যবহার করুন। Auto-selection Lab বা Learning-এর জন্য সুবিধাজনক, কিন্তু Interface Address বা Platform Configuration পরিবর্তন হলে অপ্রত্যাশিত Router Identity তৈরি হতে পারে।

### Official Documentation

- Cisco: https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/23862-duplicate-router-id-ospf.html
- Juniper: https://www.juniper.net/documentation/us/en/software/junos/ospf/ospf.pdf
- Huawei: https://info.support.huawei.com/info-finder/encyclopedia/en/detail?action=queryEntityDetail&keyword=OSPF
- MikroTik OSPF: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/unicast/ospf/
- MikroTik Routing Identity: https://help.mikrotik.com/docs/spaces/ROS/pages/59965506/routing%2Bid
