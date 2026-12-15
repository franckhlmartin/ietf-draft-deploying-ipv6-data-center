%%%
title = "Deploying IPv6 in Data Centers"
abbrev = "deploying-ipv6-datacenter"
ipr = "trust200902"
submissiontype = "IETF"
area = "ops"
workgroup = "IPv6 Operations"
keyword = ["IPv6", "data center", "SRE", "software", "operations", "deployment"]

date = 2026-12-14

[seriesInfo]
name = "Internet-Draft"
value = "draft-ietf-v6ops-deploying-ipv6-datacenter-01"
status = "informational"

[[author]]
initials = "F."
surname = "Martin"
fullname = "Franck Martin"
organization = "Peachymango.org"
  [author.address]
  email = "franck@peachymango.org"

[[author]]
initials = "P.S."
surname = "Tiesel"
fullname = "Philipp S. Tiesel"
organization = "SAP SE"
  [author.address]
  emails = ["philipp@tiesel.net","philipp.tiesel@sap.com"]
%%%

.# Abstract

Data center operators are moving toward IPv6-only operation to simplify
addressing, restore end-to-end connectivity, and meet operator and
government timelines. Much published IPv6 guidance targets network engineers;
this document instead addresses Site Reliability Engineers (SREs) and
Software Engineers (SWEs) who deploy, operate, and debug services in
operator-owned data centers. It is organized in four parts: migration
strategies, building the data center, tools and best practices, and pitfalls,
with IPv6 fundamentals as an appendix. It documents common software and
infrastructure gaps and offers practical deployment patterns aligned with the
IPv6 Operations (v6ops) working group charter.

.# About This Document

This note is to be removed before publishing as an RFC.

The latest revision of this draft can be found at
https://github.com/franckhlmartin/ietf-draft-deploying-ipv6-data-center/.
An HTML editor's copy is at
https://franckhlmartin.github.io/ietf-draft-deploying-ipv6-data-center/draft-ietf-v6ops-deploying-ipv6-datacenter.html.
Status information for this document may be found at
https://datatracker.ietf.org/doc/draft-ietf-v6ops-deploying-ipv6-datacenter/.

Discussion of this document takes place on the v6ops Working Group
mailing list (mailto:v6ops@ietf.org), which is archived at
https://mailarchive.ietf.org/arch/browse/v6ops/. Subscribe at
https://www.ietf.org/mailman/listinfo/v6ops/.

Source for this draft and an issue tracker can be found at
https://github.com/franckhlmartin/ietf-draft-deploying-ipv6-data-center.

{mainmatter}

# Introduction

## Audience and Purpose

This document is written for Site Reliability Engineers (SREs) and Software
Engineers (SWEs) who run services in data
centers, not primarily for network engineers designing routing policy.
Network teams still own prefixes, routing, and firewalls, but IPv6
deployment succeeds or fails in application code, configuration management,
monitoring pipelines, and the long tail of enterprise software that assumes
IPv4. It also fails when the work is unscheduled against competing
priorities, or when security and network teams meet the design only at cutover
(see (#programme-sponsorship)).

Scope: The primary audience runs services on infrastructure the organization
owns or directly controls: operator-managed networks, prefixes, routing,
firewalls, and bare-metal or virtualized hosts in physical or private data
centers. This document does not prescribe how to deploy IPv6 natively
inside third-party Infrastructure-as-a-Service (IaaS) platforms (public cloud
VPCs, provider-managed Kubernetes, and similar). Each cloud provider imposes its
own addressing models, quotas, APIs, and processes; the deployer is constrained
by those platform choices in ways this draft cannot generalize. Operators with
hybrid estates **SHOULD** still understand cloud IPv6 gaps and connectivity
limits (see (#hybrid-cloud)) because those constraints often determine whether
an on-premise IPv6-only program can succeed.

## Related Guides

This document focuses on data center SRE and software engineering practice.
Operators and developers may also find these informative guides useful
alongside this draft:

* [@?RFC7381]: enterprise IPv6 deployment framework (v6ops)
* [@?RFC4038]: application aspects of IPv6 transition
* [@?I-D.ietf-v6ops-ipv6-app-testing]: testing applications' IPv6 support across
  IPv4-only, dual-stack, IPv6-only with NAT64, and IPv6-only-strict scenarios (v6ops);
  the testing companion to the deployment guidance in this document
* [@?I-D.ietf-v6ops-ipv6-only]: IPv6-only and IPv6-Mostly terminology definitions (v6ops)
* [@?I-D.ietf-6man-rfc6724-update]: RFC 6724 policy-table update: known-local
  ULA preference over IPv4 and over GUA for local use (6man; RFC Editor queue)
* [@?I-D.martin-ipv6-addr-selection-updates]: proposed further destination-
  selection updates; includes an attempt to preserve DNS order where Rule 9
  would otherwise collapse it. Until that is implemented on hosts, clients
  still handle load spreading (see (#address-selection))
* [@?ARCEP-IPV6-GUIDE]: enterprise IPv6 rollout guidance from ARCEP (France)
* [@?ARIN-APPS-V6]: application and software developer guidance from ARIN

They overlap partially with sections here (applications, addressing, operations)
but cover broader enterprise and regional context.

## Document Structure

This document is organized by audience job (strategy, then build, then
tools, then pitfalls), not by protocol layer or a single
linear migration playbook. Overlapping themes (for example internal vs external
scope in (#internal-external) and (#provision-not-transform)) appear where each
audience needs them; sections cross-link rather than repeat editorially. IPv6
fundamentals for software engineers ((#ipv6-fundamentals)) sit as an appendix
at the end for shared vocabulary; they are not the linear starting chapter.

Part I (Migration Strategies, (#transition)): scoping IPv6-only programs,
programme sponsorship and early procurement ((#programme-sponsorship),
(#procurement)), inventory and metrics ((#observability)), hybrid on-premise and
cloud ((#hybrid-cloud)), and noticeable IPv4 friction ((#ipv4-friction)).
These topics define policy and measurement before bulk technical change.

Part II (Building the IPv6 Data Center): addressing and host/container
provisioning ((#internet-addressing) and related subsections), plus progress
metrics that show dual-stack or IPv6-only adoption in the fabric.

Part III (Tools and Best Practices): developer and pre-production
environments ((#dev-environments)), IPv6-only jump hosts
((#ipv6-only-jump-hosts)), network diagnostics ((#network-diagnostics)), and
tracking application readiness ((#application-readiness)).

Part IV (Pitfalls): out-of-band management ((#oob-management)), DNS
registration ((#dns-registration)), ICMPv6 and PMTUD ((#icmpv6-pmtud)), and
application-layer traps (localhost ((#localhost-pitfalls)), name resolution
((#name-resolution)), client-side load balancing ((#client-load-balancing)),
address storage, and language runtimes).

Reading paths by role:

* *Program lead / engineering manager:* Part I first (including
  (#programme-sponsorship), (#procurement), and (#ipv4-only-exceptions)), then
  skim Parts II and III as overview.
* *Business sponsor / security lead:* (#programme-sponsorship),
  (#ipv4-only-exceptions), (#icmpv6-pmtud), then Security Considerations.
* *Network / DC infrastructure engineer:* Part II addressing, then Part IV on
  OOB, DNS registration, and ICMPv6/PMTUD; consult (#ipv6-fundamentals) when
  vocabulary is needed.
* *SRE/SWE engineer:* Part I (#observability), Part III tools and
  readiness tracking, then Part IV application pitfalls; consult
  (#ipv6-fundamentals) when vocabulary is needed.
* *Full migration owner:* read linearly through Parts I through IV, then Security
  Considerations, with (#ipv6-fundamentals) as reference.

## Requirements Language

The key words "**MUST**", "**MUST NOT**", "**REQUIRED**", "**SHALL**",
"**SHALL NOT**", "**SHOULD**", "**SHOULD NOT**", "**RECOMMENDED**",
"**NOT RECOMMENDED**", "**MAY**", and "**OPTIONAL**" in this document are to
be interpreted as described in BCP 14 [@!RFC2119] [@!RFC8174] when, and only
when, they appear in all capitals, as shown here.

# Part I: Migration Strategies {#transition}

The hardest challenges on the way to IPv6-only are organizational issues
and incentivization. This part explains how to pick and slice candidates for
an IPv6-only migration and how to structure that effort.

While it makes sense to roll out dual stack and IPv6 mostly in breadth
for access networks, a clear scope is essential for the success of
IPv6 only project. Depending on the organizational structure and
experience with IPv6, the scope should be limited to a manageable
size such as an application estate, platform instance, or data center.

## Reasons to start IPv6 only Programs

In most commercial environments, IPv6 only projects over the size of a
proof of concept are hard to justify from a business perspective.
Therefore, the migration towards IPv6 only should be planned around
other activities including, but not limited to:

- Major hardware replacements,
- Data center builds or expansions,
- Re-platforming of applications or infrastructures,
- Move from on-premise to the cloud (or the other way around),
- Integration of AI workloads,
- Introduction of zero trust networking, and
- Containerization.

While the aforementioned projects justify to start the project,
realizing them with an IPv6 only architecture provides cost savings,
can improve scalability, provide growth opportunities and may
benefit overall security management by reducing overall complexity,
and allowing end-to-end audition of data flows.
Especially if such activities require costly IPv4 numbering re-architecture
or acquisition of IPv4 address space, a cost benefit analysis will
likely be in favour of an IPv6-only architecture.

## Easier to Provision Than to Transform {#provision-not-transform}

It is easier to provision IPv6 correctly than to transform a running service.
Enabling dual-stack on a server, container, or service that was deployed
IPv4-only is already a substantial change (addresses, ACLs, DNS, health
checks, and often application configuration), then restarting in place
and hoping nothing was missed. Going IPv6-only is a further step: it
removes the IPv4 safety net and usually requires more of the dependency and
operations stack to be ready. Both benefit from greenfield timing; they are
not the same difficulty. Provisioning time already runs those checks, supports
canary or phased ramp-up, and catches failures before the service takes
production traffic.

Teams **SHOULD** treat every new service, new software version, and
rewrite of an existing application as an opportunity to ship IPv6-only on
internal interfaces from the start (see (#internal-external)), with dual-stack
only where external reachability requires it, rather than cloning an IPv4-only
template and scheduling conversion later. Brownfield conversion remains necessary
for legacy estates, but the default for greenfield work **SHOULD NOT** be
"IPv4 now, IPv6 someday."

## Programme Sponsorship and Stakeholders {#programme-sponsorship}

[@?RFC7381] covers enterprise IPv6 deployment more broadly. This subsection is
the SRE-facing minimum: who must prioritize the work and who must be in the room
before the addressing plan is frozen.

A named business sponsor ranks IPv6 against competing quarterly work so teams can
staff the migration. Sponsorship schedules the work; escalation only unblocks it. The same person **MAY** also approve IPv4-only exceptions
or escalate blocked teams, but those are different decisions: sponsorship puts
the programme on the plan; exception approval bounds a waiver
(#ipv4-only-exceptions); escalation clears obstruction after the work is
already scheduled. Without sponsorship the programme never gets scheduled in
the first place.

Treat security and the business as primary stakeholders from kickoff, not as
late approval gates. Bring into the room early:

* Security: threat models and security policies before perimeter
  rule changes (see (#icmpv6-pmtud) and Security Considerations).
* Network: prefix policy and allocation lead time (see
  (#prefix-allocation)).
* Platform / SRE: inventory, observability, and jump-host readiness.
* Owners of tier-1 services: consent before a service flips to dual-stack
  or IPv6-only.

An IPv4-only exception process governs one artefact well; it does not replace
sponsorship or early stakeholder consent.

### Procurement and Long-Lead Hardware {#procurement}

Update purchase requirements, RFPs, and vendor questionnaires at program
kickoff, ideally before any production dual-stack or IPv6-only cutover,
so new acquisitions cannot quietly extend the IPv4-only lifetime of the
fleet. Infrastructure and facility gear often have 10+ refresh
cycles and little or no field-upgradable network stack; buying IPv4-only
today can block IPv4 decommissioning long after application code is ready
(see (#oob-management)).

Operators **SHOULD**:

* Require IPv6-only and dual-stack support for new purchases that attach to
  data center or management networks: compute BMCs, switches, consoles,
  PDUs, environmental monitors, network time appliances (NTP or PTP,
  including GPS-synced stratum servers), storage appliances, and similar
  long-lived devices, not only for application software.
* Distinguish systems the organization owns or controls (and can mandate
  in contracts) from systems it does not (public cloud SKUs, SaaS, leased
  facility gear) so inventory and exception tracking cover both classes early
  (see (#observability) and (#hybrid-cloud)).
* Treat written vendor claims as necessary but insufficient: qualify candidates
  in a lab or acceptance network, including an IPv6-only path where
  practical (see (#ipv6-only-jump-hosts) for IPv6-only guest or demo Wi-Fi),
  before production purchase or racking.

Procurement language is the contractual backup; lab "show me" testing catches
products that claim IPv6 readiness and fail under operational load.

## Inventory and Metrics {#observability}

IPv6 migration needs inventory plus measurement: a service list with IPv6
readiness labels, automated discovery of what is missing from that list, and
time-series metrics that show progress toward dual-stack or IPv6-only targets.

The inventory in (#application-readiness) **MUST** list every application and
platform component with a readiness state (for example: IPv6-only ready,
dual-stack, IPv4-only, unknown). Inventory alone is not enough, operators
**SHOULD** run periodic discovery that compares running processes, container
images, load balancer pools, and DNS names against the catalog and flags
unregistered services. Shadow deployments and shared hosts routinely run
software that no team has classified.

## IPv4-Only Exceptions and Remediation Plans {#ipv4-only-exceptions}

The business will sometimes require an IPv4-only product, service, or
technology: a vendor constraint, acquisition, regulated workload, or
time-to-market trade-off. Business goals matter, but IPv4-only dependency
**SHOULD NOT** be discovered only after full production adoption, when rollback is
expensive and the migration program has already assumed dual-stack or IPv6-only
readiness.

Default to hard failure on missing IPv6 early in inventory, CI, dependency
gates, and synthetic checks (see (#observability) and (#application-readiness))
so non-compliant software surfaces before it reaches tier-1 paths. Where IPv4-only
is genuinely required, use a formal exception process, the same discipline
security teams apply to policy waivers:

* Record the business reason for IPv4-only adoption and who approved it.
* Require a remediation plan: path to dual-stack, IPv6 support, or
  replacement: with milestones and a target date.
* Track progress in the same service catalog and dashboards used for migration
  metrics; exceptions **SHOULD** expire or be renewed on review, not roll forever.
* Flag dependents so downstream teams know they are building on a known
  exception.

An approved exception **MAY** permit production use of IPv4-only software for a
bounded period; it **MUST NOT** be an informal verbal waiver. Review open
exceptions in change advisory or migration governance the same way security
reviews open risk acceptances: stale plans become blockers again when dates
slip without an updated timeline.

## Hybrid On-Premise and Cloud Environments {#hybrid-cloud}

This section is in scope for operator-owned data centers that connect to
public cloud; it is not a guide to replacing the data center with IaaS or to
running production workloads inside provider-controlled virtual networks.
Native IPv6 deployment on public cloud providers like AWS, Azure, GCP, 
or other IaaS platforms belongs in provider documentation or a separate document.
Managed services, and control-plane IPv6 support differ by vendor, region, and
SKU in ways no single recommendation can capture. The material below does
matter for on-premise migration: cloud dependencies, private connectivity, and
provider IPv6 gaps routinely block or reshape IPv6-only programs on
operator-managed fabric even when compute stays in the physical data center.

Most enterprises are not pure on-premise: data centers connect to public
cloud providers for burst capacity, managed
services, disaster recovery, and SaaS integration. 
At the time of writing, IPv6 support across cloud control planes and 
managed services is incomplete: capabilities differ
by provider, region, SKU, and release.

Hybrid gap analysis belongs in Part I inventory and early program planning,
not a discovery phase after the on-premise fabric is already IPv6-only,
as subtile limitations can dramatically effect feasibility of architectural
pattern and prevent reaching project goals on some public cloud providers.

### Connectivity Models

Migration design depends on how on-premise reaches cloud:

* Centralized gateway or cloud edge: on-premise workloads reach cloud APIs
  and resources through a narrow path: site-to-site VPN, Direct Connect,
  ExpressRoute, Cloud Interconnect, transit gateway, or operator translation at
  the border (see (#internet-egress)). IPv6 may terminate at that gateway; an
  internal v6-only host might reach cloud only via a dual-stack hub or
  translation. Prefix plans, ACLs, DNS views, and observability probes must
  anchor on that choke point.
* Direct or flat hybrid routing: on-premise and cloud workloads share
  routable reachability (extended L3, cloud CIDRs advertised into the DC,
  cross-site service mesh). Any host may connect to any cloud instance on
  the allowed paths; IPv4 and IPv6 must both be validated end-to-end, including
  cloud VPC/VNet IPv6 CIDRs, security groups, network ACLs, private endpoints,
  and on-premise firewall policy.

Document which model each environment uses before declaring internal
IPv6-only. A data center that is v6-only on the fabric but cloud-connected only
through an IPv4-only VPN or private link still depends on translation or
exceptions at the edge: a common hidden blocker.

### Cloud Provider Gap Analysis

Cloud portfolios change frequently. Operators **SHOULD** maintain a
provider-specific IPv6 matrix for every service in use, compute, load
balancing, databases, object storage, key management, logging, identity, managed
Kubernetes control planes, firewalls, WAF, PrivateLink-style endpoints, and
inter-region peering: with readiness labels and notes on region, tier, and
verification date.

Label by the default client path used in production (the hostname and options
the running SDK, CLI, or library uses with no extra configuration), not by a
provider capability page or an alternate dual-stack endpoint that applications do
not call unless reconfigured:

* supported: the default client path resolves and works on IPv6.
* supported-not-default. IPv6 exists only behind an alternate hostname,
  opt-in flag, or non-default region or SKU; production without that change stays
  on IPv4.
* partial: incomplete feature coverage (some APIs, regions, or SKUs),
  distinct from "complete but opt-in."
* unsupported / unknown: no usable IPv6 path, or not yet verified.

Defaults move over time; re-check on the verification-date column rather than
assuming a past "supported" label still matches what clients dial today.

Where clients can use operator-controlled DNS (private zones, service
discovery, or aliases under a stable convention), prefer names independent of
the provider's hostname taxonomy (see (#name-resolution)). Publish A and AAAA
(or point aliases) under that convention so application configuration does not
inherit provider path quirks, for example when one provider hostname has AAAA
and a sibling default does not. Operator names are a mitigation when the client
stack allows them; the matrix still records whether the provider default path
is IPv6-ready.

Identify blockers early: review architecture diagrams and infrastructure-as-code
for implicit IPv4 assumptions (RFC 1918-only security groups, IPv4 health checks,
managed endpoints without AAAA on the default path, IPv4-only egress appliances).
Open provider support cases and feature requests as soon as a required service
lacks IPv6: enterprise cutover dates cannot wait for roadmap surprises
discovered in production. Where IPv6 exists only as supported-not-default or
only in select regions or SKUs, record that constraint in the inventory and use
(#ipv4-only-exceptions) when the business must stay on IPv4-only cloud paths
temporarily.

### Cloud as Platform Software

From the data center team's perspective, cloud is platform software the business
cannot fully control. APIs, quotas, and feature availability change on the
provider's schedule. Apply the same discipline as (#application-readiness): list
each cloud dependency in the fleet inventory, assign IPv6 readiness labels, and
raise gaps before platform adoption, not after teams have built on IPv4-only
managed services.

Hybrid programs **SHOULD** include cloud account and landing-zone reviews in
the same governance cadence as on-premise migration metrics (see (#observability)).
A service marked "IPv6-ready on-premise" that calls an IPv4-only cloud API,
depends on a supported-not-default cloud path without the required client
change, or runs on an IPv4-only managed control plane is not ready for
internal v6-only operation. Treat cloud like any other long-lead vendor:
inventory, support tickets, and exception tracking **SHOULD** start at program
kickoff.

## Adding Noticeable IPv4 Friction {#ipv4-friction}

This technique belongs in a working dual-stack environment where IPv6 is
already preferred, not during the initial dual-stack rollout, when IPv4 is
still the expected path. IPv4 fallback is silent by default: Happy Eyeballs
(#name-resolution) and most clients succeed on IPv4 when IPv6 is slow or
broken, so a deploy can undo IPv6 preference without paging anyone. Prefer
observability split by address family (see (#observability)) and correct
client Happy Eyeballs behavior first.

Two related uses:

* Culture and training (humans): on dual-stack jump hosts and similar
  admin paths, make IPv4 sessions obvious (for example a login banner, see (#ipv6-only-jump-hosts)) so SREs and SWEs internalize that IPv6 is now
  preferred before the first sev-1 forces the lesson.
* Silent regression (machines): on inter-application RPC and HTTP paths,
  operators **MAY** apply a modest delay or traffic shaping to IPv4, for
  example a few milliseconds via host or fabric QoS, or Linux `tc` delay on
  IPv4 classifiers, so unintended IPv4 preference shows up as higher
  latency or lower QPS (metrics most SRE teams already watch). That is a
  soft failure while the estate is still dual-stack; after IPv6-only,
  the same breakage becomes a hard failure.

Hard blocks on IPv4 remain a last resort while production still needs IPv4
for emergencies. Treat intentional path degradation with care: it can interact
poorly with client Happy Eyeballs implementations and feels like an eternity
under incident pressure. On break-glass admin paths, prefer a visible
signal (banner, metric regression) over multi-second delays.

The penalty **MUST** remain small enough that break-glass and degraded
operation still succeed. The goal is detection without causing an outage. This operator-applied path
delay is distinct from the Happy Eyeballs IPv4 connection-attempt delay in
(#name-resolution), which races families at the client rather than making IPv4
worse on the wire.


# Part II: Building the IPv6 Data Center

## Internet and Data Center Addressing {#internet-addressing}

Network teams assign prefixes; SREs consume them in orchestration templates,
container runtimes, and firewall tickets. This section covers patterns that
reduce outages during rollout.

## Prefix Length and the /64 Convention

On most LANs and data center segments, the network/host split is at the
64th bit: a `/64` prefix on the wire [@!RFC4291] [@!RFC7136]. Roughly speaking, a
`/64` is the IPv6 analogue of an IPv4 `/24` in terms of "one subnet per
broadcast domain," though the address space is vastly larger.
[@!RFC7421] analyzes the fixed interface identifier (IID) length; using a
subnet prefix longer than `/64` (an IID shorter than 64 bits) is outside the
current IPv6 specifications for general Internet use. That analysis, and much
of the early operational practice around it, assumed access and enterprise LAN
segments with SLAAC, not dense container fabrics with per-workload prefixes.
Forwarding still follows longest-match on prefixes of any length through
`/128` [@!RFC7608]. On-link host addressing and default-free-zone (DFZ) route
filtering are different layers: many operators filter BGP customer or peer
announcements longer than `/48`, which does not change the on-link `/64`
convention.

Operators **SHOULD** document their own numbering policy and
growth plan (see (#prefix-allocation)). Internet reachability for data center
GUA (gateway-mediated egress versus host GUA with stateful filtering) is
covered in (#internet-egress), not by the IID length rules above.

### Prefix Allocation for Hosts and Containers {#prefix-allocation}

The important software lesson is an explicit prefix plan per role, sized for
growth: what receives a prefix (host, VM, container, pod, service, rack, or
other role), at what length, and how those roles nest, rather than assuming
"one address per host" as in legacy IPv4 NAT designs. Operators **SHOULD** write
that numbering policy down, then size for current inventory and plausible 10+ years
growth (hosts, clusters, and sites). Request the next allocation before
the last usable prefix is assigned; discovering a ceiling mid-migration turns a
sizing choice into an allocation request with its own justification and lead
time (the same early-case discipline as (#hybrid-cloud)). End sites need enough
space for multiple `/64`s so operators are not pushed into NAT or other
conservation techniques [@!RFC6177] [@!RFC7934].

Data center numbering balances several trade-offs: index or bit embedding for
distributed assignment in orchestrators and CNIs; how generously to allocate
space; how many hierarchy levels (site, pod, rack, host, workload); and how
many entities must be numbered. Against those choices, treat these as hard
limits:

* Do **not** assign a prefix longer than `/64` to a VNET, VPC subnet, VLAN, or
  other multi-access segment that expects classical Neighbor Discovery or
  SLAAC semantics.
* Do **not** use a prefix longer than `/64` on a cross-organizational
  interface.
* Avoid layouts that force excessive de-aggregation into leaf FIB or TCAM;
  prefer summarizable host or rack aggregates.

The templates below illustrate three common situations: preferred greenfield
layouts on operator fabric, constrained allocations (including deferred
renumber and some cloud-like patterns), and hybrid or cloud-mapped numbering.
They are examples, not a single mandatory layout. A virtual Ethernet (veth) or
similar point-to-point link toward a container is often orchestrator-owned and
not the classical multi-access subnet discussed in [@!RFC7421]; that
observation does not license longer-than-`/64` prefixes on real LANs or VNETs.

#### Preferred model: on-link /64 and routed host prefixes

The preferred pattern keeps every multi-access segment on-link as a `/64`
and gives each physical host or hypervisor a shorter routed prefix for
downstream use (for example a `/56`, `/52`, or `/48`, sized to density).
Deliver that host prefix with a static route, BGP (or another routing
protocol) to the host, or DHCPv6 Prefix Delegation [@!RFC8415]. Containers,
virtual machines, and pods then **MAY** each receive a full `/64` from the
host pool, with routing between those `/64` islands instead of NAT66 for
east-west traffic. Unique prefixes per host also improve isolation on shared
segments [@?RFC8273].

One counting template (not a mandate for every estate) assigns a `/56` to
each physical host or rack entity, providing 256 `/64` subnets: one for host
attachment where the attachment `/64` is allocated from the routed pool
rather than the shared on-link segment, and up to 255 for containers, VMs, or
pods. Arithmetic follows the policy: a `/56` per host with one `/64` per
container caps density near 256 workloads and exhausts a `/48` at 256 hosts.
Dense hosts need a shorter host prefix (for example `/52` or `/48` per host
or rack) or a design that does not give every container its own `/64` (shared
pod `/64` or overlay), without violating the limits above. Assigning only a
`/64` per host without further routed delegation is often insufficient when
containers need SLAAC or their own `/64`s.

An illustrative site-to-host ladder for a greenfield estate, using
documentation addresses [@!RFC3849]:

Level | Prefix (example) | Role
---|---|---
Site | `2001:db8:dc00::/40` | estate summarised at the WAN edge
Rack | `2001:db8:dc01::/48` | one per rack; holds on-link and routed host space
On-link | `2001:db8:dc01::/64` | node attachment addresses at the leaf
Host | `2001:db8:dc01:0100::/56` | routed to each node (static, BGP, or DHCPv6-PD)
Pods/VMs | `2001:db8:dc01:0100::/64` ... | `/64`s carved from the host pool

Nibble alignment keeps aggregation a matter of prefix truncation at every
tier. The on-link `/64` and the routed host prefixes are siblings under the
rack `/48`, not nested inside each other.

Orchestrators such as Kubernetes often need several ranges (for example
node, pod, and service). Whether those combine with a single per-host
delegation depends on the orchestrator and its CNI. Common layouts give each
node a `/64` from a pod range drawn from the host's routed pool. Prefer this
model as the renumber target when leaving a constrained layout (see below).

#### Constrained and longer-than-/64 layouts

Some estates already have only a `/64` per host, rack, or VLAN, whether from
earlier allocation choices or from external constraints. Bringing containers
or Kubernetes then needs more networks before a larger delegation arrives.
Carving prefixes longer than `/64` from that on-link block is outside the
addressing architecture for classical LAN segments [@!RFC7421] [@?RFC5375]
and **SHOULD NOT** be the design of choice when a routed `/56` or shorter
prefix can be delegated instead (see the preferred model above).

Carve-outs also change how peers reach embedded subnets. A host on the
segment treats the entire `/64` as on-link for Neighbor Discovery purposes
[@?RFC5942]: a peer sending to an address inside an embedded sub-prefix
attempts ND on the segment instead of routing via the leaf or spine, so
more-specific routes on the fabric are never consulted and the traffic fails
silently. Deployments with embedded sub-prefixes **MUST** ensure every device
on the segment either holds host routes for the embedded prefixes or is
explicitly configured without on-link semantics for the parent `/64`; ND
proxy or SDN-controlled redirection does not remove this requirement.

When a larger delegation is deferred, some operators embed a host index in a
longer prefix. The primary benefits are distributed address generation in the
orchestrator or CNI without a central round-trip per assignment, and
aggregation toward the host or rack. Human-readable location in the address
and quick triage are secondary; IPAM and retained assignment history still
work (see Security Considerations). Example: rack VLAN
`2001:db8:dc:1::/64`, host `2001:db8:dc:1::104`, containers on that host in
`2001:db8:dc:1:104::/80`. A 16-bit host index aligns with `/80`; an 8-bit
index (`0x00` through `0xff`) can use `/72`.

When a single `/64` is shared by every host on a rack or VLAN, the embedded
host index **MUST** be unique across that whole segment, not merely unique
per host. The on-link and host-route requirement above applies to every host
and appliance on that VLAN. Interface identifiers from SLAAC elsewhere in the
same `/64` can collide with the embedded index range; plan the index space
accordingly. Use these layouts only with operator-wide agreement, no SLAAC on
the carved segments, tested CNI or orchestrator support, and an explicit
renumber target or trigger toward the preferred model. Do not read them as
advice against ordinary orchestrator node `/64`s.

Point-to-point router links **MAY** use `/127` as in [@!RFC6164]. That exception
does not extend to general host or container LANs.

#### Hybrid and cloud-mapped numbering

These preferred patterns assume an operator-controlled data center fabric where the
network team can delegate prefixes freely. In hybrid environments that
connect on-premise fabric to public cloud (see (#hybrid-cloud)), operators
**MAY** choose different prefix plans so numbering stays consistent across
sites. Cloud providers impose subnet sizes, delegation limits, and aggregation
rules that cannot be changed from the data center alone.

A common public-cloud pattern (sizes vary by provider and over time; check
current provider documentation) assigns a site- or VPC-scale prefix, carves
`/64` subnets, places a single `/128` on each virtual interface, and offers
little or no prefix delegation into the guest. Some providers also offer
optional per-VM secondary space. When mapping cloud address space into
on-premise IPAM, ACLs, and runbooks, operators **MAY** mirror that cloud model
for the cloud-mapped portion. Copying a shared `/64` with `/128`-per-workload
onto a classical Neighbor Discovery fabric inherits the on-link hazard of
constrained carve-outs above: the provider's SDN, not ND, made the cloud case
work. The same **MUST**-level host-route or non-on-link requirements apply
(see (#prefix-allocation)).

When part of an estate runs cloud-dictated plans and part runs the preferred
routed-prefix model, operators **SHOULD** record which model applies to which
address block in the same numbering policy document, so ACLs and runbooks do
not assume one model estate-wide. The right trade-off depends on connectivity
model, orchestrator, and how much of the estate shares addressing with cloud
virtual networks. This document does not enumerate cloud or IaaS offerings; it
focuses on networks the operator controls directly.

Kubernetes clusters often use eBPF-based service NAT on the node. Traditional
Linux tools (`ss`, `/proc/net/tcp`) may show node-level sockets, not pod-level
flows, when NAT is involved. IPv6 routing reduces NAT use, which also
reduces the complexity inherent in NAT when tracing connections, but
does not remove the need for observability hooks at the CNI layer.
Attribution and retention implications of that NAT path are in Security
Considerations.

## Link-Local Gateways

A good practice is to place the default gateway at `fe80::1` on each
link. That choice avoids consuming a global address for the router and matches
common vendor examples. It also removes one per-host variable from
provisioning: every server on the link can use the same next-hop address,
so templates and automation do not have to compute or look up a distinct
gateway GUA for each subnet. At fleet scale that is one less place for
addressing mistakes to hide.

Because `fe80::/10` is scoped to a single link, servers **MUST** identify
the interface when using that next hop. In textual configuration and many
APIs the form is `fe80::1%eth0` when the gateway is reached via `eth0`
(see (#address-representation)). Routing tools often take the same
information as a separate device argument, for example
`ip -6 route add default via fe80::1 dev eth0`. The router platform **MUST**
actually configure `fe80::1` on the expected interface.

For SREs and provisioning check agents, the same convention simplifies
first-hop checks. They do not need the gateway's global address to verify
L3 adjacency: `ping fe80::1%eth0` (or the platform equivalent) shows whether
the router answered on that link.

### Static Addressing, Router Advertisements, and IPAM

Enterprise data centers usually prefer static addresses from an IP Address
Management (IPAM) system over SLAAC-derived random interface identifiers.
Disable Router Advertisements (RA) on server-facing switch ports (for
example by clearing the Managed and Other flags) and disable
SLAAC on servers and other endpoints when static addressing is required.
Applying both controls: at the network edge and on the host, provides
two layers of protection so hosts do not acquire unexpected addresses
alongside provisioned ones. That double safeguard also limits surprise growth
in the number of addresses the fabric and security devices must track (see
(#address-types) on multiple addresses per host).

Gateway at `fe80::1`, global addresses from IPAM, and DNS names registered
in forward and reverse zones should be one coordinated change set.

### Semantic Prefixes for Internal Traffic {#semantic-prefixes}

On IPv4, operators quickly tell internal from Internet traffic: RFC 1918
space such as `10.0.0.0/8` and `192.168.0.0/16` signals "inside the
organization" in logs, captures, and mental models [@!RFC1918]. On IPv6,
Unique Local Addresses (ULAs) in `fc00::/7` play that automatic
"private versus public" role [@!RFC4193]: a ULA is recognizably site-local
in the same way `10/8` is. Operators who want that heuristic **MAY** number
internal networks from ULA space.

This document still recommends global unicast (GUA) with semantic aggregates
and edge routing filters for most operator-owned data centers. 
Use of non-random ULAs can require
renumbering when organizations merge or interconnect previously separate
sites; some tooling and address-selection behavior still treat ULA paths
awkwardly; and globally unique internal addressing simplifies cross-site
debugging without NAT. Sites that do use ULAs internally **SHOULD** review
destination selection: known-local ULA preference over IPv4 and, for local
use, over GUA is described in [@?I-D.ietf-6man-rfc6724-update] (see also
(#address-selection) and (#address-types)).

Whether the internal plane is ULA or GUA, debugging and ACL writing are
harder unless the site designates a small set of well-known aggregates in
IPAM and teaches SREs to use them.

A practical pattern is to carve one prefix for each operational class, for
example:

* Everything in the data center: one aggregated prefix (the exact length
  depends on fleet size; a `/26` under the site GUA is an example when the
  block is purely semantic and routing summarizes wider internally)
* Everything employees: corporate VPN, office wired/wireless for staff
* Everything guest Wi-Fi: captive portal and untrusted clients

Where operators must read or type addresses by hand, aligning those class
boundaries on a nibble boundary (a multiple of four bits) keeps the hex
form easier to scan than an arbitrary bit split.

SREs then remember three networks, not hundreds of `/64`s, when filtering
pcaps, writing runbooks, or explaining an incident. Document these prefixes in
the same place as (#prefix-allocation) and (#acl-propagation) rules so logs,
firewall objects, and monitoring use consistent names (`dc-internal`,
`corp-employee`, `guest-wifi`).

How internal GUA aggregates relate to Internet routing and host egress is
covered in (#internet-egress). Topology hiding is often claimed as a benefit
of RFC 1918 addressing and NAT44. NAT is not a substitute for firewall policy,
and it does not reliably hide topology from a determined observer.
[@?RFC4864] discusses Local Network Protection for IPv6 in that historical
frame; much of that guidance is dated relative to current operational
practice. On IPv6, operators who need a stronger boundary **SHOULD** rely on
edge policy, host and network firewalls, and the egress models in
(#internet-egress), not per-host NAT66 deployed to "hide" servers.

Monitoring, security analytics, and log UIs **SHOULD** let operators assign
visible colors or tags to semantic prefix ranges, for example, external
(Internet-facing) addresses in one color, data center internal prefixes in
another, and corporate or employee VPN ranges in a third. The exact palette is
operator choice; the goal is instant recognition in dashboards, alerts, and
pcap summaries without parsing every `/64`.

## Internet Egress and Edge Gateways {#internet-egress}

An IPv6 deployment is a chance to choose a security posture, not to photocopy
IPv4 NAT and RFC 1918 habits onto IPv6. Cloning "everything behind NAT44"
often produces NAT66 or per-host masquerading. Prefer IPv6-native controls
(gateway tiers, DMZ, stateful firewalls) instead.

A common default is that arbitrary data center hosts do not reach the Internet
directly. Prefer a DMZ or dual-homed gateway tier (explicit egress frontends)
with policy, logging, and authentication. Operators **MAY** keep
data-center-internal GUA aggregates from being advertised or routed toward the
public Internet and have the edge firewall drop those sources or destinations,
so east-west and internal GUAs stay inside the operator network (see also
(#semantic-prefixes)).

Where the same class of host already had outbound Internet via NAT44, or
inbound reachability via destination NAT or port forwarding, using the host's
GUA with stateful firewalling in place of NAT is a coherent alternative: the
same address family end-to-end, with policy replacing address translation.
That model still needs clear edge policy; it is not a license for open
Internet exposure of every internal prefix.

Do not deploy ad hoc NAT66 or per-server masquerading so internal servers
"hide" behind random IPv6 ports. When gateway-mediated egress is the posture,
implement it with IPv6-native gateways rather than NAT66-as-IPv4-habit.
Internal hosts under that posture **SHOULD** reach the Internet through a
gateway at the edge (border router, firewall, or dedicated translation
cluster) with explicit policy and logging.

That edge model still helps when an IPv6-only server must reach an
IPv4-only Internet service: the server sends IPv6 to the edge; the gateway
performs NAT64 or protocol translation [@!RFC6146] (and DNS64 where
needed) on the way out. Translation is centralized, observable, and
rate-limited, not duplicated on every app host.

## Internal vs External: Where IPv6-Only Applies {#internal-external}

A practical IPv6-only data center usually means IPv6-only on internal
interfaces and east-west paths, not on every interface facing the outside
world. The Internet is not yet ready for an IPv6-only-only edge: clients,
transit, partners, and operator tooling still expect dual-stack (or IPv4
fallback) on external interfaces such as load balancers, border routers, VPN
concentrators, and customer-facing anycast fronts.

This document uses "IPv6-only," "dual-stack," and related terms informally for
deployment context. For precise, testable definitions of the connectivity
scenarios (IPv4-only, dual-stack, IPv6-only with NAT64, and
IPv6-only-strict, meaning no IPv4 connectivity, encapsulated or translated),
see [@?I-D.ietf-v6ops-ipv6-app-testing] and the terminology in
[@?I-D.ietf-v6ops-ipv6-only]. Aligning verification with those scenarios keeps
this deployment guidance consistent with application-side IPv6 testing.

Plan accordingly:

* Inside the data center: servers, containers, and service-to-service traffic
  **SHOULD** move to IPv6-only (or IPv6-primary) on internal VLANs and
  `/64` islands as readiness allows.
* At the edge: external interfaces **SHOULD** remain dual-stack until IPv4
  dependency is gone for your user base and upstream paths. The edge gateway
  performs translation when an internal IPv6-only host must reach IPv4-only
  destinations (see above).

Dual-home servers on the edge with one internal interface (IPv6-only or
IPv6-primary) and one external interface (dual-stack) simplify
administration and break-glass access: operators and automation can reach
management paths on the internal v6 network while the service still serves
dual-stack Internet clients. Document which interface is which in IPAM and
host naming; do not collapse "internal v6-only" and "external dual-stack" into
a single ambiguous address on production boxes. During migration, the internal
interface may remain IPv4-only for a time; see
(#dual-homed-transitional-routing) for routing and DNS pitfalls on those hosts.

### Dual-Homed Hosts During Internal IPv6 Rollout {#dual-homed-transitional-routing}

Edge servers often have two interfaces: an external interface toward the
Internet (dual-stack, default route) and an internal interface toward the
data center (today IPv4-only, with more-specific routes for internal
prefixes). That layout is common during brownfield migration before the internal
VLAN gains IPv6 on every host.

When internal services begin publishing AAAA records, a dual-homed host that
still has no IPv6 on the internal interface may resolve both A and AAAA for
an internal name but send IPv6 connection attempts out the default route on
the external interface. Those packets never reach the internal service. Symptoms
include long timeouts on dual-stack clients, flaky automation, and "internal
DNS works from other hosts but not from the edge box."

Operators **SHOULD** align routing policy with DNS, not assume AAAA implies
a working IPv6 path from every interface:

* Preferred long-term: enable IPv6 on the internal interface and install
  scoped routes (or policy routing) so internal GUA prefixes egress the
  internal interface (see (#semantic-prefixes)).
* Transitional mitigation: while the internal NIC remains IPv4-only, install
  an `unreachable` route for the site internal IPv6 aggregate on the host
  (for example, the `dc-internal` prefix from (#semantic-prefixes)). The kernel
  then rejects connection attempts to internal AAAA addresses immediately
  with a local "no route to host" error instead of forwarding them via the
  Internet default route. Clients that iterate all resolved addresses, or use
  Happy Eyeballs [@?RFC8305]: can fall back to the A record over the
  internal IPv4 path (see (#name-resolution)). Do not use a `blackhole`
  route for this purpose: blackhole silently discards packets and recreates
  the same timeout behavior the operator is trying to avoid.
* Border visibility: operators **MAY** also monitor or log at Internet or
  site border devices any packets destined to internal-only IPv6 aggregates
  that should never appear on external policy paths, a useful signal of
  mis-egress during rollout. Blocking those flows at the border can help, but
  treat hard denies carefully in multihomed designs.
* Alternative: split-horizon DNS so resolvers used on edge hosts do not
  return AAAA for names that are reachable only on the internal IPv4 path until
  routing is fixed.

This pattern is not a substitute for enabling IPv6 on internal interfaces;
it prevents misrouted IPv6 during rollout. Application code that stops after
the first address (`gethostbyname()`, `InetAddress.getByName()`, and similar)
will not benefit: fix routing and resolution behavior together.

Example (Linux, illustrative prefix):

    ip -6 route add unreachable 2001:db8:dc::/48

Express the same policy in configuration management on every dual-homed edge
role during the transition; remove the unreachable route when the internal
interface is dual-stack and correct scoped routes are in place.

## Frontends for IPv4-Only Services {#ipv4-only-wrappers}

Legacy applications that remain IPv4-only **SHOULD NOT** be exposed
directly to dual-stack or IPv6-only clients. Surround them with a gateway
tier (for example nginx, HAProxy, or a service-mesh ingress) that accepts IPv6 (and IPv4 if required) on the front side and speaks IPv4
only to the backend. Clients see a normal v6-capable service name; the
IPv4-only binary stays on an internal path until it is rewritten or replaced
(see (#provision-not-transform)).

In dual-stack deployments where session persistence is required, SREs **MUST**
verify that the gateway tier preserves session continuity across both IPv4 and
IPv6. Implementations that maintain separate persistence state for each address
family may experience session loss when clients alternate between IPv4 and IPv6.

An alternative on the host is NAT64 implemented with eBPF (similar in spirit
to Kubernetes node NAT). That can unblock a single service quickly but often
does not scale as a fleet-wide strategy, connection state, troubleshooting,
and upgrade churn multiply with every host doing translation. Prefer a small
number of shared frontends or edge translators over per-host NAT64 except in
controlled exceptions. See also (#icmpv6-pmtud) for VPN and middlebox
interactions with translated traffic.

## Access Control List Propagation {#acl-propagation}

When IPv6 is added to a service that already runs on IPv4, firewall and ACL
automation may lag by minutes. During that window the service can appear
healthy on IPv4 but broken on IPv6, or reachable in one direction only.
SRE runbooks **SHOULD** treat "IPv6 enabled on the host" and "IPv6 permitted
end-to-end" as separate checklist items. Do not announce IPv6 on a load
balancer until policy propagation completes. Application-level IP allow and
deny lists are a related deployment risk: enabling IPv6 can shift clients onto
addresses missing from the list, causing service disruption;
[@?I-D.ietf-v6ops-ipv6-app-testing] discusses testing for this before rollout.

Software teams **SHOULD NOT** create entirely new ACL models per address family
when the same role-based policy can express both; parallel rule sets double
drift risk. Where separate rules are unavoidable, generate them from the same
source of truth.

### IPAM-Based IPv4-to-IPv6 Mapping for ACLs

When IPAM tracks both address families, operators can derive a predictable
IPv6 address from a hostname before an AAAA record exists in DNS. That
mapping lets ACL and firewall systems publish IPv6 rules in advance, so
policy is already in place when the service starts listening on IPv6, there
is no window where the host is up on IPv6 but ACL automation is still catching
up.

This pattern requires ACL policy to be expressed by hostname (or role), not
by scattered literal addresses maintained separately per family. Given a hostname,
a controller can resolve or derive addresses with the following pseudo-rules:

1. Look up the AAAA record. If present, use that IPv6 address.
2. If no AAAA exists, look up the A record and obtain the IPv4 address.
3. In IPAM, find the IPv4 network that contains that address.
4. Find the associated IPv6 network paired with that IPv4 network in IPAM.
5. Embed the IPv4 address into the IPv6 network according to the site's
   translation plan (for example, a fixed nibble layout or well-known offset).
   The result is the predicted IPv6 address for that hostname.

The benefit is operational: ACLs for IPv6 can be built and deployed everywhere
before DNS advertises AAAA, because the IPv6 address is computable from the
same hostname and IPAM data already used for IPv4. When the service later
enables IPv6 and the AAAA is published, the pre-provisioned rules should match
without a second ACL rollout. The site translation plan in step 5 **MUST** be
documented and stable; ad hoc embedding layouts defeat this approach.

Operators **SHOULD** detect drift when DNS or IPAM changes, for example
compare published A/AAAA records to the address predicted by the embedding
plan, and alert when they diverge so pre-built ACLs are not left pointing at
the wrong host.

The same correlation policy supports an early dual-stack step on the host
without advertising AAAA in DNS. IPAM assigns the predicted IPv6 address on
the interface; the application tier can remain IPv4-only (A record only,
IPv4 listen sockets) while outbound traffic from the host uses IPv6. That
lets platform agents (configuration management, monitoring, log shippers,
vulnerability scanners, and other infrastructure daemons; see (#host-agents))
reach IPv6-only services on the fabric before application code is
ready. Inbound clients still use IPv4 until a deliberate cutover adds AAAA and
dual-stack or IPv6-only listeners; pre-provision ACLs and routing for the
predicted v6 address using the steps above.

If ACL systems cannot accept hostnames and expand them through this logic,
teams fall back to the lag problem described above. IPv6 goes live while
firewall tickets are still in flight.

## Progress Metrics

Dashboards **SHOULD** expose fleet-level indicators, for example:

* Percentage of services IPv6-only, dual-stack, or IPv4-only (by
  count and by criticality tier)
* Trend of AAAA vs A-only DNS names for production hostnames
* Ratio of ingress bytes or connections over IPv6 vs IPv4 at load balancers
* Where NAT64 or similar translation is in use, a third traffic class, pure IPv6, pure IPv4, and transitional (IPv6 inside the site, IPv4
  outside via translation) so operators can see when it is safe to remove
  translators from a segment
* Where available, TCP/TLS/QUIC connection-establishment counters split by address
  family, for example SYN or connection attempts versus successfully
  established sessions, handshake timeouts, and SYN retransmissions, so
  path or middlebox problems that drop or stall IPv6 handshakes are not hidden
  by byte or connection totals that still look healthy
* Count of hosts or pods without any IPv6 address in IPAM or configuration
  management
* Latency and QPS split by address family, or unexplained regressions
  correlated with rising IPv4 share (see (#ipv4-friction))

Set explicit targets (for example, "90% of tier-1 APIs dual-stack by Q4") and
review the same metrics in change advisory boards.

### Dual-Stack Regression and Hard Failures on IPv6

Dual-stack is a valuable migration step, but without monitoring it invites
regression. A service that passed dual-stack testing can stop working on IPv6
after an unrelated code push, for example a new dependency, a changed bind
address, or a refactored HTTP client that silently prefers IPv4. Unmonitored
dual-stack fleets often mask such regressions because IPv4 still succeeds.
Where operators apply modest IPv4 path friction (#ipv4-friction), a sudden
preference for IPv4 often appears first as increased latency or reduced
QPS on services that already export those metrics, treat those
regressions as IPv6-preference failures, not generic capacity events, until
address-family split confirms otherwise.

Treat IPv6 failures as hard failures as soon as policy allows, alert on
IPv6-only health checks, IPv6 listen-socket regressions, and rising IPv4-only
connection share for tier-1 services. Where production remains dual-stack,
synthetic probes **SHOULD** exercise IPv6 explicitly (AAAA-only paths,
IPv6 literal targets, or IPv6-only test clients), not only dual-stack clients
that can hide breakage. When probing a load balancer or VIP by address to
separate DNS or address-selection failures from the data path, HTTP and TLS
checks **SHOULD** still present the production hostname (TLS SNI and HTTP
`Host`) so the probe exercises the same certificate and virtual-host path as
real clients; a bare IP literal may pass TCP while missing application-layer
faults. [@?I-D.ietf-v6ops-ipv6-app-testing] describes
client-, server-, and network-based tracing strategies that distinguish
genuine IPv6-only-strict behavior from dual-stack masking. The sooner IPv6 errors page on-call the same way IPv4
errors do, the less likely a team discovers IPv6 rot months later during an
IPv4 decommissioning drill.

Approved IPv4-only exceptions (see (#ipv4-only-exceptions)) are the controlled
counterpart to this policy: hard failure is the default; a documented waiver
with remediation timeline is the escape hatch, not silent dual-stack masking.

### Host-Level Listen-Socket Audit

On each host, collect which services listen on IPv4-only, IPv6-only, or
dual-stack. On Linux, `ss -tulnp` (or `/proc/net/tcp` and `tcp6`) is the
usual source, but classification is non-trivial:

* Separate `tcp`/`udp` vs `tcp6`/`udp6` lines are often IPv4-only vs
  IPv6-only listeners.
* A single IPv6 socket with `IPV6_V6ONLY=0` may accept IPv4-mapped traffic
  without a matching `tcp` line: treat as dual-stack only after checking
  socket options or process documentation.
* Match rows by PID, port, and inode when correlating multiple lines for one
  daemon; export a normalized label (`v4-only`, `v6-only`, `dual-stack`,
  `unknown`) for metrics.

Run this audit on a schedule and on every deploy; alert when a tier-1 service
regresses to IPv4-only.

### Host Agents Before Application Provisioning {#host-agents}

Before any application software is installed, inventory every agent and
daemon already running on the host: configuration management, monitoring,
log shippers, vulnerability scanners, EDR, host firewalls, and other
platform packages the fleet image includes by default. These components often
bind IPv4-only, ship IPv4-only policy from a central console, or break when
the host loses IPv4 even if the workload you plan to deploy is IPv6-ready.

Run this baseline check on golden images and freshly provisioned servers, not
only on production services. A host cannot safely move to dual-stack or
IPv6-only if an unknown agent still requires IPv4 loopback for listening
(that is, it binds only on `127.0.0.1` while IPv6-only local clients must
connect), RFC 1918 reachability, or IPv4-only reporting to its controller.
IPv4 loopback on `lo` itself, including clients that dial `127.0.0.1`, is expected to remain on many platforms (for example Linux, where IPv4 cannot be
disabled in the kernel) and is not the same as routable IPv4 on application
interfaces. Export agent name, version, listen
sockets (see above), and IPv6 readiness into the same catalog as
(#application-readiness). Re-run when the image or security baseline changes.

### Traffic by Protocol and Address Family

Switches and routers expose IPv4 and IPv6 packet counters but often do
not break out TCP and UDP by IP version (TCPv4 vs TCPv6, UDPv4 vs UDPv6).
Where the platform allows, collect `tcp4`/`udp4` vs `tcp6`/`udp6` (or
equivalent flow records) on hosts, hypervisors, and top-of-rack devices.
Application SREs need L4 metrics split by address family to confirm traffic
is migrating and to find stragglers still on IPv4-only or translated paths.

Log pipelines **SHOULD** record address family explicitly (`AF_INET` vs
`AF_INET6`) rather than inferring from string shape.

### HTTP Signaling and Planned IPv4 Drills

For HTTP services, implementing [HTTP Signaling of Planned IPv4
Unavailability](https://datatracker.ietf.org/doc/draft-martin-retry-over-ipv6/)
(`566` responses, `Retry-Over-IPv6`, and related headers) gives measurable
signals during planned IPv4 outages: count `566` responses, soft vs hard
failures after IPv6 retry, and clients still hitting IPv4. That data belongs on
the same dashboards as listen-socket and byte-ratio metrics when rolling out
dual-stack or IPv6-only frontends.

### Live Traffic and Service Call Trees

Inventory and socket audits show what could run on IPv6; live traffic shows
what does. Instrument outbound and inbound connections (service mesh,
eBPF, proxy access logs, or APM) to tag each hop with address family.
Roll those tags into a call tree or dependency graph per service so teams
see, for example, "API gateway is dual-stack but 80% of backend calls still use
IPv4" or "this batch job is IPv4-only despite an IPv6-ready binary."

Use call-tree family breakdown to prioritize refactors: fix the highest-volume
IPv4-only edges first. Where translation is present, tag hops as native
IPv6, native IPv4, or transitional so dashboards show when NAT64 can
be retired from a path. Reconcile call-tree findings with the inventory, a
service marked "IPv6 ready" with no IPv6 traffic is not done.
[@?I-D.ietf-v6ops-ipv6-app-testing] describes decomposing complex, multi-service
cloud applications into per-flow test cases, matching this per-hop view.


# Part III: Tools & Best Practices

## Developer and Pre-Production Environments {#dev-environments}

Provide dual-stack (and eventually IPv6-only) networks to developers as early
as possible: ideally before production rollout, not after. Engineers who
code and debug only on IPv4-only laptops or lab VLANs ship software that
"works in the office" and fails when AAAA records appear in production.

It is customary to build and test new code in VMs or containers that mirror
production topology before release. Those evaluation environments **MUST**
include dual-stack and IPv6-only variants alongside legacy IPv4-only
images where brownfield support is still required. CI pipelines **SHOULD** run
integration tests against both address-family modes so a code push cannot
silently regress IPv6 without failing the build.
[@?I-D.ietf-v6ops-ipv6-app-testing] defines the connectivity-scenario
combinations and testing strategies these pipelines **SHOULD** cover, including
IPv6-only-strict and IPv6-only with NAT64.

Platform teams **SHOULD** publish standard developer network profiles (dual-stack
lab, IPv6-only sandbox, simulated edge with NAT64) and document how to attach
local IDEs, test harnesses, and AI coding agents to them.

## IPv6-Only Jump Hosts {#ipv6-only-jump-hosts}

Moving to IPv6 is not only a routing change, it requires a cultural shift
for SREs and SWEs who have spent years assuming IPv4 literals, RFC 1918 mental
models, and IPv4-first tooling. Make that shift visible before emergencies:
IPv6-only jump hosts, IPv6-first runbooks, and labeled lab networks teach the
new defaults while change windows are calm. Engineers under incident pressure
do not have time to learn IPv6 idioms; if the first time they need `dig -x`
on an `ip6.arpa` name or SSH over a global v6 management address is during a
sev-1, the organization has already failed the migration program.

A practical staged transition puts administrative jump hosts on an
IPv6-first path while leaving application tiers dual-stack temporarily.
[@?I-D.ietf-v6ops-ipv6-only] defines "IPv6-only," "dual-stack," and
"IPv6-only-strict" relative to an explicit scope; [@?I-D.ietf-v6ops-ipv6-app-testing]
uses those scopes as base connectivity scenarios for verification.
"IPv6-only" for a jump host therefore means different things depending on
scope; do not conflate them:

* `sshd` (and similar entry points) listen only on IPv6: employees and IT
  must reach the bastion over IPv6. The client path can still be dual-stack
  (laptop, VPN, corp Wi-Fi); the point is to force IT to provide a working
  IPv6 environment to staff so people can get in at all. That is IPv6-only
  for the SSH service scope while the operator's access network may remain
  dual-stack.
* No IPv4 address on the jump host: once operators are on the box, every
  management command and every call to management APIs (config management,
  inventory, monitoring, cloud control planes, and similar) must succeed over
  IPv6. That is closer to IPv6-only-strict for the host and its management
  dependencies: a stricter proof that the operations stack works without
  IPv4, not only that SSH answered on a AAAA.

Engineers run break-glass SSH and day-to-day tooling from those hosts. Maintain
at least one dual-stack backup jump host during migration and audit who
connects and which commands run until parity is proven.

On that dual-stack backup, operators **MAY** add noticeable but non-blocking
IPv4 friction so a session that landed on IPv4 is obvious without denying
access. Prefer a login banner that states the session used IPv4 over
multi-second delays: under incident pressure, even a few seconds of ForcedCommand
countdown can feel like an outage. If a delay is used at all, keep it minimal
and temporary, and consider reducing IPv4 SSH session timeouts instead.
Emergency access still works; the signal is that IPv6 is not functional or not
preferred, so the path can be fixed while the window is calm. IPv6 sessions
**SHOULD NOT** receive the same penalty. The same idea applies more broadly than
SSH (see (#ipv4-friction)).

Corporate and guest Wi-Fi are ops- and lab-adjacent to the data center
fabric (different device churn and trust model than server VLANs). Treat them as
useful migration exercise networks, not as a substitute for jump-host discipline;
broader enterprise wireless guidance is in [@?RFC7381]. Provide dual-stack
Wi-Fi for everyday employee devices during migration, and at least one
IPv6-only employee Wi-Fi SSID so laptops, phones, VPN clients, and
captive-portal flows are exercised on AAAA-only paths before production depends
on them. Label SSIDs explicitly (for example, `corp-dualstack` and
`corp-v6-only`) so engineers know which network they joined.

Some operators **MAY** additionally offer IPv6-only guest Wi-Fi, for
example in lab, conference, or vendor demo areas, so external teams can
demonstrate that hardware and software work without IPv4 fallback during
evaluations and acceptance testing. That network **SHOULD** be clearly marked,
rate-limited, and isolated from internal management zones; it complements jump
hosts but does not replace them for break-glass administration.

## Network Diagnostics in the Data Center {#network-diagnostics}

A data center is a closed, operator-controlled environment. Two practices
that help SREs diagnose routing, DNS, and reachability problems on both IPv4
and IPv6 are often skipped because they feel optional or risky.

### Reverse DNS

Maintain forward and reverse DNS for long-lived infrastructure: servers,
load balancers, management interfaces, and other addresses that appear in logs,
firewall hits, flow records, and packet captures. Reverse zones (PTR for
IPv4, ip6.arpa for IPv6 [@!RFC3596]) map an address back to a hostname.
That mapping is routine on IPv4 but becomes essential on IPv6, where
prefixes are not human-scannable and incidents otherwise devolve into comparing
128-bit literals. Reverse records **SHOULD** be created in the same change
workflow as forward records and IPAM assignments (see (#dns-registration)).
Spot-check with `dig -x` or equivalent on both address families before relying
on reverse lookup during an outage.

### Controlled ICMP Echo (Ping)

Teams trained to drop ICMP echo request/reply ("ping") on the public Internet
sometimes apply the same rule everywhere. Inside the data center, allowing
echo request/reply with limits: rate limits, scoped ACLs, source
restrictions to management networks or jump hosts, or equivalent controls, is
**RECOMMENDED** for troubleshooting. A successful ping confirms basic IP
reachability (when echo is permitted) without opening application ports. A
failed ping alone does not prove there is no route: filtering, rate
limits, host firewall policy, or a destination that does not answer echo can
produce the same symptom. Combine ping with `traceroute`, `tracepath`, or `mtr`,
TCP connects to a known port, or other checks before concluding "no route"
versus "route but service down."

This is separate from the ICMPv6 requirements in (#icmpv6-pmtud): Neighbor
Discovery and Path MTU Discovery need specific ICMPv6 types on production paths
and **MUST NOT** be blocked wholesale. Controlled echo is an additional
diagnostic convenience on top of that baseline. Operators **SHOULD NOT**
replace protocol-required ICMP with echo-only rules, nor block echo in ways that
remove a basic reachability tool from on-call engineers. Apply the same
philosophy to ICMPv4 echo inside the fabric: constrain abuse, but preserve
a controlled way to test L3 connectivity during incidents.

## Tracking Application and Software Readiness {#application-readiness}

IPv6 deployment exposes software that "worked on the LAN" only because the LAN
was IPv4. This section lists classes of problems seen in production data
centers and enterprise rollouts.

### Enterprise Platform Inventory

Many enterprise platforms still assume IPv4-only access paths. Examples
reported in operator experience as of this writing include Hadoop,
certain object storage APIs, Kubernetes dependencies (especially
third-party charts and sidecars), cloud firewalls (for example,
Firewalls and third-party NGFW images on cloud platforms where IPv6 support
lagged vendor roadmaps), and security analytics pipelines that ingest
NetFlow or packet metadata on IPv4 only. Re-check product status at
publication and deployment time: capability claims change. Hybrid and
multi-cloud estates need the same inventory discipline for managed services and
connectivity paths (see (#hybrid-cloud)).

Action for SRE teams: maintain a living inventory of software in the
deployment path (data plane, control plane, CI/CD, security, logging) with an
explicit IPv6 supported / broken / untested classification. Monitoring
pipelines **SHOULD** continuously discover services not yet in that inventory
(see (#observability)). Security research or monitoring that runs IPv4-only
cannot validate IPv6 attack surface; teams **SHOULD** require IPv6 parity before
accepting "no IPv6 security issues" claims.

### Dependency and Platform Readiness Gates

Many SREs and software engineers will not study address representation,
`getaddrinfo()` semantics, or Happy Eyeballs in depth, and should not have
to before every deploy. Platform teams **SHOULD** publish monitored readiness
gates: for each shared dependency (language runtime, HTTP/RPC client, database
driver, messaging library, observability agent, base container image), document
a minimum version or image tag *and* the required configuration
profile, both validated on dual-stack and IPv6-only paths.

A version or image threshold is a prerequisite, not proof that the
deployed service is IPv6-ready. The same binary can still run IPv4-only
because a feature flag, environment variable, listen address, or
endpoint-selection setting is wrong. Software version and configuration
version **MAY** be shipped as one bundle or pushed independently, the
usual case in large data centers using Puppet, Ansible, or similar.
Operators already monitor which software and configuration versions are
deployed; IPv6 gates **SHOULD** use those same signals.

Configuration commonly inherits and overrides along a hierarchy (for
example organisation, site, maintenance zone, application, host). A ready
package with a leftover override is still not ready. The gate is therefore
often "upgrade to version X" and/or "remove the override so the general
value applies": for instance dropping a host-level
`java.net.preferIPv4Stack=true` (see (#runtime-resolution)).

Example gates: *upgrade `example-http-client` to 2.4.0 or newer*; *remove
application or host overrides of `java.net.preferIPv4Stack`*. Versions or
profiles below the threshold remain blocked or flagged in the inventory
until both the package and the effective configuration match.

Automate enforcement against that catalog: compare SBOMs, lockfiles, image
scans, and configuration-management reports (resolved inheritance, not only
the default) to the matrix on a schedule and in CI (see (#observability)).
Crossing the software-version threshold **SHOULD NOT** by itself mark a
service ready. When version and configuration match the gate and
end-to-end validation on dual-stack and IPv6-only paths succeeds
(dependency bumped, agent replaced, golden image refreshed, or override
removed), operators **SHOULD** update the service readiness label without requiring every engineer to audit
socket call sites by hand. Put the gates where teams already work (service
catalog, Renovate or equivalent dependency bots, configuration-management
dashboards, deployment checklists) and **SHOULD** tie change-advisory or
promotion policy to them so unknown, below-minimum, or
misconfigured software cannot reach production dual-stack or IPv6-only
paths unnoticed.

### Static Analysis and Pull Request Automation {#static-analysis}

Manual review does not scale across large monorepos. Security and platform
teams **SHOULD** integrate IPv6 readiness checks into pull request (PR) workflows,
piggybacking on existing gates rather than relying on a separate audit cycle.

### Pattern Scanners in CI

Ship Semgrep, CodeQL, or equivalent rules that flag likely IPv4-only
patterns, for example:

* Literal `127.0.0.1` or `0.0.0.0` in listen/bind configuration (not every
  client connect to `127.0.0.1`; see (#localhost-pitfalls)), or dotted-decimal
  regexes used as addresses
* Calls to deprecated Python socket helpers (see (#language-runtimes))
* `AF_INET` sockets where dual-stack or `AF_INET6` is required
* Database columns or structs sized for IPv4-only (`CHAR(15)`, 32-bit integers)
* String splits on `.` to parse "IP addresses"
* `getaddrinfo()` (and language equivalents) that use only the first returned
  address, or that treat DNS response order as load balancing without
  within-family selection: assumptions that ordinary review often misses
  (see (#address-selection) and (#client-load-balancing))

Security teams often own the rule pack; application teams own remediation.
Rules **SHOULD** be published internally with examples and fix guidance.

### Automated Remediation Pull Requests

Beyond blocking merges, pipelines **MAY** open automatic PRs that propose
fixes when a scan finds matches on default branches or on a schedule. Some
findings are straightforward (replace `gethostbyname` with `getaddrinfo` usage);
others need context. AI-assisted patch generation can speed up bulk
refactors, but **MUST** be reviewed by a human, expect false positives
(for example, code that intentionally handles IPv4-only legacy clients).

Treat auto-generated PRs like any other contribution: tests, ownership by code
owners, and rollback plan.

### Opt-Out Annotations for Engineers

Engineers **SHOULD** be able to suppress a finding on a specific line when
the IPv4-only behavior is intentional and documented, for example, a
compatibility shim with a planned removal date. Define a codified comment
recognized by the scanner, placed immediately before the flagged line. An
example directive:

    # ipv6-readiness: ignore-next-line -- see TICKET-123

The project **MUST** document the exact directive string, required rationale
format, and whether ticket references are mandatory. Blanket disables of entire
files **SHOULD NOT** be allowed without security team approval.

## AI Coding Agent Skills

Many teams now use AI coding agents in the IDE and in CI. Add an IPv6
readiness skill (or equivalent project rule) to the agent environment, and
push the same skill into application repositories, so generated patches
default to dual-stack APIs, `getaddrinfo()`-style resolution, and
IPv6-safe listen/bind patterns. The skill **SHOULD** require agents to verify
that new network code works when AAAA records are present and when IPv4 is
absent (IPv6-only paths). Treat this as part of the same program as Semgrep
and CodeQL rules, not a substitute for automated tests on dual-stack and
IPv6-only runners (see (#dev-environments)).

## Documentation and Presentations {#documentation-examples}

Runbooks, architecture diagrams, wikis, training decks, and conference slides
**SHOULD** use IPv6 addresses in examples by default, unless the example is
inherently IPv4-specific. Using IPv4-only literals in internal documentation
normalizes the wrong protocol for new engineers and hides gaps until production
rollout. IETF documents follow the same principle: examples **SHOULD** use IPv6
and reserved documentation prefixes rather than arbitrary or production
addresses [@!RFC3849] [@!RFC5737].

When an example needs an IP address or prefix, follow IETF documentation
address rules:

* IPv6 (preferred): use the documentation prefixes reserved in [@!RFC3849]
  (`2001:db8::/32`) and [@?RFC9637] (`3fff::/20` for larger or more realistic
  layouts). Represent addresses in canonical text form per [@!RFC5952]
  (lowercase hex, suppress leading zeros, use `::` compression).
* IPv4 (only when required): use the TEST-NET blocks in [@!RFC5737]
  (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`), not production
  space, arbitrary `10.0.0.0/8` lab subnets, or other unreserved ranges that
  could collide with real deployments.
* Names: use example domain names from [@?RFC2606] (`example.com`,
  `example.net`, `example.org`) rather than real operator domains.

Review documentation the same way code is reviewed: a slide full of `10.x.x.x`
or `192.168.x.x` examples teaches habits that conflict with IPv6-first data
center operation. Prefer `2001:db8:...` and service names unless the document
explicitly covers legacy IPv4 behavior.


# Part IV: Pitfalls

## Out-of-Band Management and Network Boot {#oob-management}

Software readiness is insufficient if servers cannot be installed, booted, or
power-cycled over IPv6. This area **SHOULD** be tackled very early in an IPv6
program: before application tiers: because hardware refresh cycles can
take up to five years. A server bought today with an IPv4-only baseboard
management controller (BMC) or provisioning stack may still block IPv6-only
operation long after application code is ready. Align purchase and RFP language
with that timeline (see (#procurement)).

### Often-Forgotten Infrastructure Devices

Out-of-band work is not limited to compute IPMI, Redfish, and PXE.
Teams routinely overlook facility and operations gear that shares the same
management VLANs and must be reachable during incidents:

* UPS and power distribution monitoring
* Climate control (CRAC, chillers, environmental sensors)
* NTP appliances or stratum servers on dedicated hardware
* Console servers and serial concentrators
* KVM switches, rack PDUs, and other data center infrastructure
  management devices

These systems often ship with fixed IPv4-only interfaces, embedded web UIs
bound to `192.168.x.x`, and long firmware cadences. Include them in the same
IPv6 readiness inventory as production servers (see (#application-readiness) and
(#observability)); they become blockers during IPv4 decommissioning even when
every application pod is dual-stack.

### Firmware and PXE/UEFI Boot

Many BIOS implementations still lack usable IPv6. UEFI network boot
over IPv6 exists but varies by server vendor in ways that affect
automated provisioning. Network appliance EFI implementations are similarly
inconsistent. An IPv6-only provisioning VLAN requires explicit qualification of
every hardware generation in the fleet.

### IPMI and Redfish

IPMI over IPv6 is essential for remote power cycle and reboot when
management networks move to IPv6-only. Without a working BMC address on v6,
automation cannot recover a hung host without a physical visit. The same
requirement applies to the provisioning and reboot toolchain, imaging,
PXE/UEFI orchestration, configuration management kickstart, and out-of-band
serial concentrators **SHOULD** be dual-stack or IPv6-only capable before
internal management VLANs drop IPv4.

IPMI and Redfish IPv6 support differs by vendor and firmware generation:
some platforms support SLAAC, others DHCPv6, others require initial IPv4
configuration before enabling IPv6. Linux `ipmitool` subcommands and output
formats vary with firmware. Enterprises often defer firmware upgrades because
failed BMC updates require physical data center visits, plan IPv6 on management
networks with spare in-rack capacity and conservative change windows.

## DNS Registration and Dynamic Addressing {#dns-registration}

IPv6's default autoconfiguration (SLAAC) generates addresses from interface
identifiers. Without operational discipline, DNS lags behind actual
addresses, and break-glass access by name fails.

### SLAAC, Switches, and the DNS Gap

Wi-Fi controllers often integrate with DNS to register client names; access
switches frequently do not. To populate DNS for wired servers using SLAAC,
operators need MAC and address visibility from switches (for example, via
Neighbor Discovery logging or sFlow/IPFIX) correlated with inventory to derive
hostnames. Ideally, selected Neighbor Discovery events would be exported to
a registration service: a gap in many switch implementations.

### DHCPv6 and Hostname Registration

Enterprises that distrust client self-registration prefer DHCPv6 with
central lease logging. Clients **SHOULD** send DHCPv6 Option 39 (Client
FQDN) so the server can register forward and reverse DNS [@!RFC4704]
[@!RFC8415]. Support for Option 39 has varied by OS; operators **SHOULD**
verify current behavior on every deployed OS image (including macOS, Windows,
Linux, and container base images) rather than assuming parity.

Device-side Dynamic DNS updates remain possible but are often disabled in
enterprise policy. For why reverse zones matter during incidents, see
(#network-diagnostics).

### DHCPv6 Suitability Considerations

DHCPv4 is extremely common in IPv4 deployments, as it is best mechanism
to automatically provide network information (such as IP address, 
router, netmask, recursive DNS resolvers) to nodes.  This, combined
with a desire to have centralized logging of assigned addresses, leads
to a desire for DHCPv6 in new IPv6 deployments.  However, IPv6 includes
much of this functionality in the base protocol; a central server is not
needed. Moreover, operating system support for DHCPv6 is not as
universal as for DHCPv4, so it is not a full replacement for SLAAC.  This
means that using DHCPv6 for centralized logging of addresses or DNS
synchronization either means that some clients may be logged (as they will
use SLAAC), or some clients may not work at all (if SLAAC is disabled on
the network).  Operators **SHOULD** verify DHCPv6 support for all existing
and planned hardware before relying on it for logging features. Lease and
Prefix Delegation logs used for attribution **SHOULD** be retained with the
same discipline as other assignment history (see Security Considerations).

## ICMPv6, PMTUD, and Middleboxes {#icmpv6-pmtud}

### Do Not Block ICMPv6

Teams trained to block ICMPv4 "for security" sometimes apply the same policy
to ICMPv6. ND and PMTUD depend on ICMPv6 [@!RFC4443] [@!RFC8201]. Blocking
ICMPv6 produces hung connections, mysterious TLS timeouts, and DNS failures
that are misdiagnosed as application bugs. Filter specific message types
judiciously; do not implement blanket deny rules. For echo request/reply
used in reachability testing inside the data center, see (#network-diagnostics).

Blanket deny is often a sequencing failure, not only a knowledge gap:
security meets IPv6 for the first time at the perimeter firewall late in the
rollout, with no agreed threat model and full accountability for residual risk.
Agree filtering with security when the addressing plan is written (see
(#programme-sponsorship)), not as the last firewall change. Treat [@!RFC4890]
training as a prerequisite to the rule change.

### Path MTU Discovery

When many organizations enabled IPv6 on their web sites during World IPv6 Day
(2011) and World IPv6 Launch (2012), Path MTU Discovery failures forced
operators to lower TCP MSS on servers and load balancers until paths were
validated: a reminder that IPv6 MTU assumptions differ from internal IPv4
MTU 1500 end-to-end paths. Mobile operators (for example, T-Mobile USA and
Reliance Jio in India) run IPv6-only access networks successfully at scale;
problems on enterprise fixed networks often come from middleboxes and
policy, not from IPv6 itself.

Hard PMTUD failures also interact with DNS over large responses when
fragmentation is mishandled. If fragmented UDP is dropped, DNS appears
"flaky" only for some large records. Where classic ICMP-based PMTUD is unreliable,
operators and implementers **MAY** also use Packetization Layer Path MTU
Discovery (DPLPMTUD) [@?RFC8899].

### VPNs and NAT64

Some VPN products treat translated packets as attacks. NAT64 [@!RFC6146]
changes headers; a VPN that validates packet integrity on IPv4 paths may drop
NAT64 flows. Prefer edge gateways for translation as described in
(#internet-egress) and (#ipv4-only-wrappers) rather than sprouting translators on
every host. Long-term, VPN endpoints should be native IPv6 on the data
center side. Until then, document which access paths require IPv4 literal
connectivity vs IPv6.

## Hard-Coded Addresses and Localhost Pitfalls {#localhost-pitfalls}

Listening and connecting to loopback are different problems.

`::1` is `localhost`; `127.0.0.1` is `localhost`. Do not embed IP addresses
in application code when a name will do, especially for listen/bind
targets. Use hostnames and service discovery; resolve names at connection time.
Clients that connect to `127.0.0.1` remain acceptable where IPv4 loopback stays
on `lo` (see (#localhost-pitfalls)).

A recurring server-side defect is binding services to `127.0.0.1`
instead of `localhost` (or an explicit dual-stack listen). On dual-stack
hosts, `127.0.0.1` listens IPv4 loopback only; IPv6 clients that resolve
`localhost` to `::1` cannot connect even when the service "runs locally." The
fix is to use name-based bind targets (`localhost`), listen on both loopback
families (`127.0.0.1` and `::1`), or use explicit dual-stack sockets depending
on platform API.

Client-side use of `127.0.0.1` as a connect target is a different case.
Local agents, scripts, and libraries that dial `127.0.0.1` continue to work on
hosts where IPv4 loopback remains on `lo`, which is the normal state even on
systems that are IPv6-only on application interfaces and, on Linux, cannot
disable IPv4 in the kernel entirely. Migration programs are not required to
spend effort replacing every client connect to `127.0.0.1` when loopback IPv4 is left
in place; prioritize listen misconfigurations that block IPv6-only local
clients. To surface applications that wrongly assume IPv4 loopback is present,
[@?I-D.ietf-v6ops-ipv6-app-testing] recommends testing in an environment
without IPv4 on the loopback interface.

DNS (or an equivalent naming and service registry) becomes essential in
IPv6 because humans cannot memorize 128-bit addresses. Operational maturity
includes forward and reverse DNS for infrastructure, health checks keyed on
names, and monitoring that labels series by hostname rather than by address
literals.

Similar listen-side bugs appear with `0.0.0.0` vs `::` semantics,
health probes that curl IPv4 literals against services bound IPv6-only, and
container images that ship `/etc/hosts` without IPv6 entries.

## Resolving Hostnames to Addresses {#name-resolution}

This section covers name-to-address APIs and client resolution behavior, the
connection layer above application readiness gaps cataloged above.

Turning a hostname into addresses is a separate step from choosing which
address to connect to. Prefer an address-family-agnostic API in the OS,
library, or framework that already returns the full candidate set and supports
both IPv4 and IPv6, unless there is a specific reason to do otherwise.
Application code **MUST** obtain all candidate addresses, then apply local
policy (retries, Happy Eyeballs [@?RFC8305], load spreading, see
(#address-selection) and (#client-load-balancing)). Prefer the OS or a shared
library's Happy Eyeballs implementation over reimplementing connection racing
in each application; when a custom implementation is unavoidable, delay the
IPv4 connection attempt so IPv6 has more time to succeed first, consistent
with [@?RFC8305] and with ongoing work in the HAPPY working group.

Even with correct client retry logic, missing or wrong IPv6 routes can send
internal AAAA targets out an Internet default route. Edge hosts in transitional
layouts **SHOULD** install `unreachable` routes for internal aggregates so
address-family fallback can succeed (see (#dual-homed-transitional-routing)).

### Use getaddrinfo(), Not Legacy One-Address APIs

On POSIX systems, when a higher-level family-agnostic helper is not available,
the correct resolver entry point is `getaddrinfo()`
[@!RFC3493]. It takes a hostname (or numeric address string), service/port hints,
and an `addrinfo` hints structure, and returns a linked list of `addrinfo`
structures: one node per destination address candidate. The caller
**MUST** iterate over the entire list (the `ai_next` chain) trying to connect
to each candidate until either successful or no candidates are left,
and **MUST** release the list with `freeaddrinfo()` afterwards.

Please note: `getaddrinfo()` is the name-to-address API for retrieving a
full list; it is not the same as:

* `gethostbyname()` and `gethostbyname2()`: deprecated, not
  thread-safe, and still present in old tutorials.
* `inet_addr()`, `inet_aton()`, and `inet_pton()`: parse a
  literal address string into binary; they perform no DNS lookup and
  return a single address only.
* Higher-level HTTP or RPC helpers that resolve a name internally and connect to
  one chosen address without exposing the full set, fine for quick
  clients, unsuitable when the service relies on multiple A/AAAA records.

To request both IPv4 and IPv6 results, set `hints.ai_family` to `AF_UNSPEC`
(unless a deliberate single-family policy applies). Inspect `ai_family`,
`ai_addrlen`, and `ai_addr` on each list element; do not assume every node
has the same address family.

Language runtimes expose the same idea under different names:

* Python: `socket.getaddrinfo()` returns a list of tuples, iterate all
  entries; avoid `socket.gethostbyname()`, which returns one IPv4 address.
* Go: `net.DefaultResolver.LookupIPAddr()` or `LookupIP()`;
  better use `net.Dialer` which provides Happy Eyeballs support.
* Java: `InetAddress.getAllByName()` returns an array; `getByName()`
  returns only the first address and is a common source of "works in the lab"
  failures under round-robin DNS.
* Node.js: `dns.promises.lookup()` or `dns.lookup()` with `{ all: true }`
  as the default `lookup()` without `all: true` returns a single address;
  better use `net.connect` with `autoSelectFamily` which provides Happy Eyeballs support.

Pay special attention when connecting to a hostname (as opposed to a numeric
literal): resolution can return both IPv4 and IPv6 addresses, and often more than
one of each. A failed `connect()` to one of those addresses does not
mean the host is unreachable. Application code **MUST NOT** report the
destination as down after trying only the first AAAA or A record and never
the other family, or after IPv4 fails while unused IPv6 candidates remain (and
vice versa). Try other addresses from the resolved list, or use Happy Eyeballs
[@?RFC8305]: before concluding that the service cannot be reached. When
none of the candidates succeed, do not surface only the error from the
first attempt; preferably report all failures encountered. If this is not feasible,
report at least the most pertinent failure, typically the attempt
that progressed furthest (for example TCP handshake completed but TLS or
application protocol failed, or a clear ICMP unreachable rather than a
timeout on an earlier candidate).

### Why the Full List Matters

DNS often publishes multiple A and AAAA records for availability and load
distribution. Connecting to `result->ai_addr` and ignoring `ai_next` defeats
that design. After collecting the list, the application (or a shared library)
may ether rely on the order produced by the libc implementation (usually following  [@!RFC6724])
or apply a more sophisticated re-ordering strategy based on Happy Eyeballs,
within-family random or weighted selection for equivalent data-center backends.
There is no guarantee that the first entry is the best choice,
reflects order from DNS or is even functional at all.

Note that libc implementations may reorder the list per [@!RFC6724] before
returning it (see (#address-selection)). You still need every element, reorder
yourself if policy requires: but you cannot skip resolution and hope DNS
order survives unchanged.

### Numeric Input at the Edge

When configuration or user input contains an address literal rather than a
hostname, `inet_pton()` (or the language equivalent) converts it to binary
for storage. When input might be either a name or a literal, `getaddrinfo()`
accepts both; alternatively, try literal parse first, then fall back to DNS.
Either way, convert once to binary and use binary forms internally.

### Address Selection, gai.conf, and DNS Round Robin {#address-selection}

The Linux file `/etc/gai.conf` and the algorithms in [@!RFC6724] control
address selection order for dual-stack hosts: which address family and
which destination address are tried first. This is invisible in application
source but visible in production load distribution.

RFC 6724 has two axes that operators often conflate:

* The policy table decides which *class* wins (for example ULA vs GUA vs
  IPv4). [@?I-D.ietf-6man-rfc6724-update] updates that table so known-local
  ULA-ULA is preferred over IPv4 and, for local use, over GUA. That helps
  dual-stack sites that use ULAs internally. It does not change Rule 9.
* Rule 9 ("Use longest matching prefix") decides which *same-family*
  destination is tried first. It compares each candidate with its likely
  source address and sorts addresses deterministically [@!RFC6724].
  Resolver libraries such as glibc implement this sorting inside
  `getaddrinfo()`.

Rule 9 is a problem if you expect DNS load balancing. A rotated set of A
or AAAA records can collapse to "always try the same address first" once
Rule 9 runs, concentrating connections on one backend. The problem is subtle
on IPv4 but often severe on IPv6, especially inside a data center where
many servers are functionally equidistant and operators expect DNS or anycast
to spread load. Changing `/etc/gai.conf` adjusts precedence tables but
does not fully disable Rule 9 in all implementations.

[@?I-D.martin-ipv6-addr-selection-updates] is trying to address that gap
at the resolver: operators would configure prefix ranges for which Rule 9
does not apply, so `getaddrinfo()` preserves same-family DNS order without
application changes. That is not something operators can assume on the fleet
today.

Meanwhile, load balancing **MUST** be treated as something the client handles
(a shared library, service-discovery client, or mesh), not DNS order
after `getaddrinfo()`. The discipline matches Happy Eyeballs: do not
assume destination selection is correct for every language, runtime, and
client. Review it per client, especially inside a data center where
Rule 9 is most harmful. DNS load balancing is often an implicit
assumption buried in connection code: "we publish multiple AAAA records,
so clients will spread," so ordinary code review may never surface it.
Pattern scanners such as Semgrep or CodeQL (see (#static-analysis))
**SHOULD** flag `getaddrinfo()` and language equivalents that take only the
first result, skip within-family spreading, or otherwise treat DNS order as
load balancing, so each call site is questioned rather than assumed correct.

Mitigations while Rule 9 still reorders:

* Internal / cluster backends intended to be equivalent: within-family
  random or weighted selection (or service mesh / anycast). Do not trust
  DNS or `getaddrinfo()` order for spread. Do not shuffle the entire
  resolved list across families: that breaks IPv6 preference; partition by
  family first, then randomize or weight within each family.
* External Internet destinations: keep RFC 6724 family and prefix-class
  order (do not shuffle IPv4 with IPv6). Same-family DNS round-robin is still
  not a load-balancing strategy while Rule 9 runs.
* Prefer putting resolution, Happy Eyeballs, and within-family spreading in
  shared client libraries so each application team does not rediscover
  the same interaction (see (#client-load-balancing)).

### Runtime-Specific Resolution (Not Always glibc) {#runtime-resolution}

Examples above assume POSIX `getaddrinfo()` via glibc (or an equivalent
libc). Not every language or runtime uses libc for name resolution. Java
maintains its own resolver stack and system properties such as
`java.net.preferIPv4Stack` and `java.net.preferIPv6Addresses` that
override address-family preference independently of `/etc/gai.conf`. A JVM
configured to prefer IPv4 can appear "IPv6 broken" even when the OS resolver
returns AAAA records. Test Java services with explicit property settings and
with `InetAddress.getAllByName()`, not `getByName()`.
[@?I-D.ietf-v6ops-ipv6-app-testing] catalogs these destination-address-selection
and address-filtering deviations (including Java preferring IPv4 and resolvers
such as NGINX that ignore address-family availability) as common IPv6 failure
sources.

In extreme cases, an `/etc/resolv.conf` that lists only IPv6 nameserver
addresses can interact badly with runtimes that bootstrap DNS over IPv4 first
or assume a v4-reachable resolver path. Symptoms include slow resolution,
timeouts, or unexpected family ordering. Qualify resolver configuration on
dual-stack and IPv6-only hosts for each runtime in the fleet, not only for C
callers of `getaddrinfo()`.

## Address Representation {#address-representation}

IPv6 addresses have several equivalent textual forms [@!RFC4291]:

* Full form: `2001:db8:0:0:0:0:0:1`
* Compressed zeros: `2001:db8::1`
* Loopback: `::1` (compare IPv4 `127.0.0.1`)
* Unspecified: `::`
* IPv4-mapped IPv6: `::ffff:192.0.2.1`
* Link-local with zone identifier: `fe80::1%eth0` (required on most
  platforms when the destination is link-local, because the same
  `fe80::/10` prefix exists on every interface; see (#address-types) and
  (#internet-addressing))

Textbook examples such as `2001:db8::1` are deliberately tidy. Addresses
seen in production often look irregular or "scrambled" because the
Interface Identifier (IID) is not a small integer. Temporary addresses use
randomized IIDs [@?RFC8981]; stable addresses commonly use opaque IIDs
rather than EUI-64 MAC-derived forms [@?RFC7217] [@?RFC8064]. Even
IPAM-assigned data center hosts can look non-sequential when IIDs are
allocated for uniqueness or privacy rather than for human mnemonic value.
Operators and developers should expect that visual pattern matching on
the last hextets is unreliable; prefer DNS names, IPAM labels, and
canonical comparison (below) over eyeballing addresses.

In dual-stack environments, IPv4 addresses also appear in multiple forms
in code and configuration:

* Dotted decimal: `192.0.2.1`
* Integer (historical APIs): `3232235521`
* Hex packed in configs: `0xC0000201`
* Mapped in IPv6 APIs: `::ffff:192.0.2.1`

In software, addresses **SHOULD** be stored in a normalized form,
preferably a binary field or structure sized for 128 bits (for example
`in6_addr`, `sockaddr_storage`, or an equivalent language type), so the same
field can hold IPv4 or IPv6 and equality is unambiguous. Binary storage provides
normalization by construction. If a string form is unavoidable, apply a strict
canonicalization function (for example [@!RFC5952]) at write time and compare
only normalized values. Never parse or compare address strings ad hoc in
application logic. Provide helpers to convert between binary and human-readable
forms at display and configuration I/O boundaries. When addresses are handled as
data (logging, ACLs, management output), test that code accepts all valid
representations [@!RFC4291] and renders canonical text [@!RFC5952];
[@?I-D.ietf-v6ops-ipv6-app-testing] covers this "addresses as data" testing.

For human comparison in fixed-width tables, spreadsheets, or IPAM grids,
operators **MAY** deliberately diverge from [@!RFC5952], for example by
suppressing `::` compression or zero-padding hextets, so columns align and
adjacent addresses are easier to scan. That form **SHOULD** be consistent
within the display context. Interchange formats, APIs, logs-as-data, and
configuration that software parses **SHOULD** still use binary storage or
canonical text per [@!RFC5952]; do not treat a tabular display convention as
the on-the-wire or storage format.

Applications **SHOULD** treat names, not literal addresses, as the stable
interface (see (#name-resolution)). To turn a name into addresses, use the
APIs described in (#name-resolution), not legacy one-address helpers and
not string parsing.

## Client-Side Load Balancing {#client-load-balancing}

Client-side load balancing builds on the resolution patterns in (#name-resolution)
when services publish multiple A/AAAA records.

As described in (#address-selection), RFC 6724 Rule 9 reorders addresses
returned from DNS. In data centers that rely on multiple AAAA records for
spread, connection counts can skew badly: one backend receives most IPv6
connections while others appear idle. This section assumes the application has
already obtained the full address list using the patterns in
(#name-resolution).

Recommended pattern (when the shared library does not already encapsulate
this: prefer OS or library Happy Eyeballs and service-discovery clients
first; see (#name-resolution) and the HAPPY working group):

1. Resolve the service name to all addresses (or refresh from service discovery).
2. Partition addresses by address family.
3. Apply family preference policy (operator choice: IPv6-first, happy eyeballs,
   or parallel). For Happy Eyeballs, start IPv4 attempts after a deliberate
   delay so IPv6 connections have priority time to complete.
4. For equivalent data-center backends, randomize or round-robin within
   each family rather than trusting DNS order after `getaddrinfo()`. Rule 9
   defeats DNS load balancing today (see (#address-selection));
   [@?I-D.martin-ipv6-addr-selection-updates] is trying to fix that in the
   resolver, but clients must handle spreading until hosts implement it. When
   service discovery or endpoint metadata provides weights, prefer
   weighted selection within a family. For external Internet
   destinations, keep family preference from RFC 6724 / Happy Eyeballs; do
   not shuffle IPv4 and IPv6 together. Like Happy Eyeballs, destination
   selection is a client behavior to inventory and review, not a property
   of DNS.
5. Optionally implement retries across the full set on failure.

Endpoint freshness: treat selection policy as distinct from
discovery and refresh. Re-resolve on DNS TTL expiry or refresh from
service discovery so drained, replaced, or newly added backends enter and
leave the candidate set; otherwise clients keep balancing across stale
addresses.

Long-lived connections: for HTTP/2, gRPC, and similar multiplexed pools,
endpoint selection often occurs only when a connection is opened. Equal
distribution of connections does not imply equal distribution of
requests, and weight or membership changes may take effect only as old
connections drain.

Implement load balancing in shared client libraries so every service does
not rediscover the same RFC 6724 interaction. Most software engineers are not
DNS or path-selection specialists, and they should not have to be: put
resolution, Happy Eyeballs, and within-family spreading in one (or a small
set of) platform libraries used across the codebase, then review each client
that still rolls its own destination selection, the same discipline as
Happy Eyeballs coverage. Because DNS-spread expectations are often implicit,
pair that review with the Semgrep / CodeQL patterns in (#static-analysis)
rather than relying on humans to notice every `getaddrinfo()` call site.
Platform and SRE teams can then clear IPv6 readiness
by saying upgrade the shared client to version X and apply (or stop
overriding) the documented dual-stack profile, rather than teaching each
application team how to rewrite connection logic, the same readiness-gate
pattern as (#application-readiness).

## IP Address Storage in Application Data

Many services store client or server IP addresses in databases, logs, caches,
and message queues using fixed-width fields (32-bit integers, `CHAR(15)`)
or parsers that accept dotted decimal only. IPv6 requires structured address
types (128-bit binary, or text with adequate length) and family-aware
comparison.

Affected areas include:

* Geolocation databases (for example, MaxMind and similar) used for
  compliance, fraud, and ad targeting: coverage and accuracy for IPv6 vary
  widely.
* Real User Monitoring (RUM) and DNS steering products that map clients
  to "nearest" PoP: if the probe or edge logic is IPv4-only, steering
  decisions silently degrade for IPv6 clients.
* Rate limiting and abuse detection keyed on "IP" strings with naive
  splitting on `.` characters.

Refactoring often touches every schema, serializer, and analytics job that
touched the field: plan migration as a program, not a one-line fix.

## Databases, ACLs, and Security Tools

MySQL and MariaDB host-based ACLs are historically string comparisons
on the client address field. IPv6 literals contain colons and zone identifiers;
copying IPv4 ACL patterns without testing produces false denials or overly
broad grants. Test `USER@'2001:db8::/32'`-style entries explicitly.

Security agents (EDR, IDS, WAF) may lack IPv6 decode paths even when they claim
dual-stack support. Validate both directions: ingress to the service and
egress from the service: under IPv6-only client paths. The same teams can
extend PR checks with static analysis rules (see (#static-analysis)).

## Language Runtimes and Libraries {#language-runtimes}

Python exposes several deprecated socket helpers that are IPv4-only or
return only one address, yet remain common in production code and older
tutorials. Examples include:

* `socket.gethostbyname()` and `socket.gethostbyname_ex()`: resolve
  a name to IPv4 only; use `socket.getaddrinfo()` and iterate all results
  (see (#name-resolution)).
* `socket.gethostbyaddr()`: reverse lookup with IPv4-centric assumptions;
  prefer `getnameinfo()` with a binary `sockaddr` from the connection.
* `socket.inet_aton()` and `socket.inet_ntoa()`: convert IPv4
  literals only; use `socket.inet_pton()` and `socket.inet_ntop()` for
  both address families.

These APIs will not return IPv6 even when the host has AAAA records and
IPv6 connectivity. Replacing them is rarely a one-line change, call sites,
tests, and error handling often assume 32-bit or dotted-decimal form.

Other languages have similar legacy (`inet_aton` assumptions, IPv4-only standard
library gaps). Code review checklists **SHOULD** include:

* No unparsed string IPs in business logic
* Resolve names with a full-list API (see (#name-resolution)); never call
  legacy one-address helpers in new code
* Tests that run against IPv6 literals and DNS names with AAAA records

# Security Considerations

IPv6 restores global routability; absence of NAT is not absence of need for
firewall policy. ULAs and link-local addresses still require filtering at
boundaries. ICMPv6 filtering must preserve ND and PMTUD, including
Packet Too Big (PTB) messages that PMTUD depends on (see (#icmpv6-pmtud)).
Application-level ACLs and security products must parse IPv6 literals
correctly (see (#application-readiness)).

Security appliances and host security software are notoriously weak on IPv6:
incomplete decode, IPv4-only dashboards, agents that drop or mislabel v6
traffic, and policies that silently fail open or closed. Engage the security
organization very early in the IPv6 program, as a Part I stakeholder gate
(see (#programme-sponsorship)), in parallel with out-of-band and network design
(see (#oob-management)). In many enterprises, application SREs
do not have full visibility into which tools the security team deploys;
there is often deliberate operational secrecy around EDR, NDR, DLP, and
forensics platforms. Assume unknown agents exist on every host until proven
otherwise (see (#host-agents)); establish a shared readiness process with
security leadership rather than discovering blockers during the first IPv6-only
pilot.

Security monitoring systems **MUST** receive IPv6 traffic mirrors, tap coverage,
and metadata on parity with IPv4 before declaring IPv6 production-ready.
Validate that incident response playbooks (pcap collection, IP blocking,
geo blocking, threat intel feeds) work with 128-bit addresses and canonical
text forms [@!RFC5952]. PR static analysis for IPv4-only patterns
(see (#static-analysis)) complements but does not replace security-tool
qualification.

Operator inventory practices in (#application-readiness) also reduce supply-chain
risk from undeclared IPv4-only dependencies in the control plane.

Abuse and incident reports often ask which system owned an address months earlier
(for example, strange packets observed from a site prefix six months ago).
That need is not specific to IPv6. IPv6 makes answers harder: larger address
space, SLAAC and temporary addresses [@?RFC8981], DHCPv6 Prefix Delegation, and
short-lived containers or pods. Operators **SHOULD** retain historical IPAM
records, DHCPv6 and PD leases, DNS and reverse DNS changes, and orchestration
or CNI assignment metadata for at least as long as other security and abuse
logs for the same estate (see also (#dns-registration)). Encoding a host index
in a longer-than-`/64` prefix (see (#prefix-allocation)) can make triage
readable without tooling, but does not replace time-scoped assignment records.

Translation increases attribution cost relative to end-to-end IPv6.
Kubernetes service paths that use NAT44 in eBPF often show node-level sockets
rather than pod identity (see (#prefix-allocation)). NAT64 [@!RFC6146] and
CLAT [@?RFC6877] similarly hide the original address behind a translator.
External reports frequently cite only the post-translation address;
reconstructing the internal endpoint needs mapping logs many operators do not
keep. Prefer end-to-end IPv6 where feasible. When NAT44, NAT64, or CLAT remains,
retain translator mapping logs with the same retention discipline as IPAM
history.

# IANA Considerations

This document has no IANA actions.

# Acknowledgments {#acknowledgments}

The authors thank the following people who contributed suggestions and
editorial improvements to this document:

* Jason Healy (Suffield Academy)
* Spiro Stathakis (isp6)
* Sulabh Soneji
* Andrew Yourtchenko (Cisco)
* Brian Carpenter

<reference anchor="ARCEP-IPV6-GUIDE" target="https://www.arcep.fr/fileadmin/cru-1648459125/reprise/observatoire/ipv6/guide-entreprises-how-to-deploy-IPv6-march-2022.pdf">
  <front>
    <title>How to Deploy IPv6 in Your Enterprise (Guide for Enterprises)</title>
    <author>
      <organization>ARCEP</organization>
    </author>
    <date year="2022" month="March"/>
  </front>
</reference>

<reference anchor="ARIN-APPS-V6" target="https://www.arin.net/resources/guide/ipv6/preparing_apps_for_v6.pdf">
  <front>
    <title>Preparing Applications for IPv6: A Software Developers Guide to Writing and Migrating Networked Applications for Use on IPv6 Networks</title>
    <author>
      <organization>ARIN</organization>
    </author>
  </front>
</reference>

{backmatter}

# IPv6 Fundamentals for Software Engineers {#ipv6-fundamentals}

Software engineers who have worked only in IPv4 environments often discover
that IPv6 is not "IPv4 with longer addresses." The differences below affect
code, configuration, monitoring, and troubleshooting daily.

## Address Size and Header Format

IPv4 addresses are 32 bits; IPv6 addresses are 128 bits
[@!RFC8200]. The IPv4 header has a variable length because options are
carried in the main header. The IPv6 header has a fixed 40-byte length,
which simplifies fast-path processing on routers and hosts. Additional IPv6
options live in extension headers chained after the main header; routers
do not need to process most extension headers for forwarding
[@!RFC8200].

## Checksums, Jumbo Frames, and Fragmentation

IPv6 removed the header checksum present in IPv4; integrity is assumed to be
covered by upper-layer protocols (for example, TCP, UDP, and SCTP) and link
layers where applicable [@!RFC8200]. Operators can use jumbo frames on
supported paths to reduce per-packet overhead and acknowledgment rates on
high-throughput links. Jumbo frames are an operational choice on the LAN and
require end-to-end support; they are not an IPv6 requirement but are often
easier to reason about once NAT middleboxes are removed.

IPv4 allowed routers to fragment packets in transit. IPv6 fragments only at
endpoints [@!RFC8200]. If a packet exceeds the path MTU, the source discovers
the limit through Path MTU Discovery (see (#icmpv6-pmtud)) rather than relying
on router fragmentation. Application teams that tune MSS or disable PMTUD on
IPv4 often cannot copy those habits to IPv6: endpoints alone fragment, and
paths that depended on router fragmentation or aggressive MSS clamping may fail
until PMTUD (or DPLPMTUD [@?RFC8899]) works end-to-end (see (#icmpv6-pmtud)).

## ICMPv6 and Neighbor Discovery

IPv4 Address Resolution Protocol (ARP) is replaced in IPv6 by Neighbor
Discovery (ND) carried in ICMPv6 [@!RFC4861] [@!RFC4443]. ND resolves
addresses on the local link, discovers routers, and performs other essential
functions. ICMPv6 therefore **MUST NOT** be blocked wholesale on IPv6 paths
the way some IPv4 deployments block all ICMP. Blocking ICMPv6 breaks ND and
PMTUD and produces failures that look like application bugs.  Guidance exists
to identify essential ICMPv6 traffic that should not be blocked [@!RFC4890].

## End-to-End Connectivity

IPv4 data centers often rely on Network Address Translation (NAT), carrier-grade
NAT (CGNAT), and overlapping private address space [@!RFC1918]. IPv6 restores
the end-to-end principle: globally unique addresses (with deliberate
exceptions noted below) can be routed on the Internet without translation.
Routing replaces NAT for many multi-tenant container scenarios, which simplifies
traffic inspection but requires disciplined prefix planning (see
(#internet-addressing)).

## Address Types and Terminology {#address-types}

Careless use of the word "IPv6" causes outages. This document uses the
following terms:

Link-local address: An address in `fe80::/10` used only on a single link
[@!RFC4291]. Link-local addresses are not routed on the Internet. On
Linux, connecting to a link-local destination requires a zone identifier
(for example, `fe80::1%eth0`) because the same link-local prefix exists on
every interface.

Unique Local Address (ULA): An address in `fc00::/7` intended for local
use and not globally routed [@!RFC4193]. ULAs resemble IPv4 private space
in purpose but are uncommon in many data center designs that use provider-
aggregated global unicast space internally. Like IPv4 private address space,
ULAs can create renumbering work when companies merge or networks are
combined: a data center network is never final.

Global Unicast Address (GUA): A globally routable IPv6 address assigned
from an organization's allocation of IPv6 addresses.

Unlike IPv4, there is no RFC 1918 equivalent that dominates data center
design. With rare exceptions (link-local, ULA, and special-purpose ranges
in [@!RFC6890]), IPv6 unicast addresses are designed to be globally
unique and routable. Security boundaries are enforced by routing policy and
firewall rules, not by assuming addresses are inherently non-routable.  We
use two additional terms to distinguish addresses based on these policies:

Internal global unicast address: A globally routable IPv6 address used
inside the data center.  These addresses are reachable according to
routing and security policy, not because they are "private."

External global unicast address: A globally routable address presented to
clients on the Internet, often via load balancers or anycast.

Unlike IPv4, nodes typically have multiple IPv6 addresses assigned to each
of their interfaces.  The link-local addresses are necessary to participate
in Neighbor Discovery and so serve a vital purpose even though they are not
globally routable.  Additionally, because so many IPv6 addresses are
available, some machines may use multiple global addresses simultaneously
for purposes such as privacy or temporary use. The number of addresses per
host can matter for TCAM and ACL scale on switches and firewalls, another
reason to prefer an explicit addressing plan and to avoid unexpected
autoconfigured addresses (see (#prefix-allocation) and the RA/SLAAC double
safeguard under Static Addressing, Router Advertisements, and IPAM).