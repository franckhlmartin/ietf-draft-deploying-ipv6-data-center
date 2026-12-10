# Changelog

Significant content changes to `draft-ietf-v6ops-deploying-ipv6-datacenter.md`
(formerly `draft-martin-deploying-ipv6-data-center.md`) are recorded here.
Formatting-only edits are omitted unless they affect published semantics.

## Unreleased

## Revision -01 (WG)

- **Revision -01:** Bump Internet-Draft version and date for Datatracker
  submission.
- **Prefix allocation (Option A):** Lead with on-link `/64` plus routed
  per-host prefixes (`/56`/`/60`) via static route, BGP-to-host, or
  DHCPv6-PD; separate on-link `/64` from DFZ `/48` filtering; note
  internal DC GUA need not be announced to the Internet; Internet-wide
  addressing practice recommended but not mandatory inside the fabric,
  subject to routing software and aggregation points; cite
  RFC 7136, 7421, 7608, 6177, 7934, 8273, 5375, 6164. Document brownfield
  host-ID carve-outs (`/80`/`/72`) as deferred-renumber last resort with
  forensics/human-readability motive; note IPAM/tooling can replace
  address embedding; note cloud `/128` shared-L2 as a deliberate trade-off.
- **Security Considerations:** Retain historical IPAM/DHCP(v6)-PD/DNS/CNI
  assignment data for abuse and incident attribution; IPv6 amplifiers
  (space, SLAAC/temporary IIDs, PD, container churn); NAT44/eBPF and
  NAT64/CLAT make retrospective attribution harder than end-to-end IPv6.
- **DHCPv6:** Cross-link lease/PD log retention to Security Considerations.
- **BCP 14 hygiene:** Promote selected lowercase must/should to **MUST**/
  **SHOULD** (hybrid validation, jump-host definitions, OOB reachability,
  client spreading, Security Considerations ICMPv6/ACL parse, migration
  scope, coordinated gateway/IPAM/DNS change, ACL pre-match, native VPN
  endpoints); rename "Recommended pattern" to "Common pattern"; fix
  "may ether" typo.
- **Jump hosts:** Cite draft-ietf-v6ops-ipv6-only and
  draft-ietf-v6ops-ipv6-app-testing for scoped IPv6-only / dual-stack /
  IPv6-only-strict meaning of the two jump-host modes.
- **Security Considerations:** Name Packet Too Big (PTB) explicitly among
  ICMPv6 types that filtering **MUST** preserve for PMTUD.

## Revision -00 (WG)

First v6ops working-group revision. Continues from individual
`draft-martin-deploying-ipv6-data-center-04` under the new name
`draft-ietf-v6ops-deploying-ipv6-datacenter-00`.

- **WG adoption:** Rename source and document identity; set
  `submissiontype = "IETF"`; refresh date to 2026-12-08; update README,
  makefile, CI/Pages, and gitignore for the new filename.
- **Editorial (Andrew Yourtchenko / #32):** Thin decorative bold and mmark
  em-dashes (` --- `); keep RFC 2119 keywords bold; fix awkward joins from the
  dash rewrite; spot-fix Claudism-style seams (aphoristic openers, staccato
  fragments, "landscape") without changing technical recommendations.
- **Semantic prefixes (Brian Carpenter / #33):** Discuss ULAs as the automatic
  private/public heuristic; keep GUA + semantic aggregates + edge filters as
  the primary DC recommendation; note topology hiding vs RFC 1918/NAT44 and
  cite RFC 4864 as dated Local Network Protection background.
- **Address representation (Brian Carpenter / #34):** Mention
  `fe80::1%eth0` zone form; explain scrambled production IIDs (temporary and
  opaque stable IIDs).
- **Link-local gateways:** Require zone/interface with `fe80::1`; rationale
  for same next hop at scale and SRE first-hop check via `ping fe80::1%eth0`.
- **Acknowledgments:** Add Brian Carpenter.
- **Build/lint:** Strip deprecated `seriesInfo/@status` in `fix-mmark-xml.py`
  (mmark already sets `rfc/@category`); keep `submissionType` on `<rfc>` for
  the WG stream.

## Revision -03
- **Revision -03:** Bump Internet-Draft version and date for Datatracker
  submission; align Abstract with the four-part layout.
- **Authors:** Add Philipp S. Tiesel (SAP SE) as co-author.
- **Section reshuffle (major):** Redistribute content into Parts I–IV
  (migration strategies, build, tools, pitfalls); move IPv6 fundamentals to
  an appendix; rewrite §1.3 Document Structure and role-based reading paths
  (including SRE/SWE).
- **Reasons to start IPv6-only programs (Part I, new):** Organizational
  scoping for manageable IPv6-only slices; hitch migration to hardware refresh,
  DC buildout, re-platforming, cloud moves, AI, zero trust, and
  containerization; cost/complexity rationale when IPv4 renumbering would
  otherwise dominate.
- **Programme sponsorship (Part I, new):** Business sponsor vs exception
  approver vs escalation; early security/network/platform/tier-1 stakeholders;
  wire §1.1, reading paths, ICMPv6 sequencing, and Security Considerations.
- **Procurement and long-lead hardware (Part I, new):** RFP/purchase IPv6
  requirements at kickoff; owned vs uncontrolled systems; lab acceptance
  before racking; cross-link from OOB refresh cycles.
- **Noticeable IPv4 friction (Part I, new):** Soft-failure intent --- culture
  training on dual-stack jump hosts (SSH countdown) and optional modest IPv4
  traffic shaping so silent IPv4 preference is noticeable; latency/QPS as
  existing signals; clarify jump-host modes (no IPv4 on the host vs delayed
  IPv4).
- **Cloud provider gap analysis:** Label by default client path; add
  `supported-not-default` distinct from `partial`; prefer operator-owned names
  independent of provider hostname taxonomy; drop vendor-specific examples;
  refine hybrid scoping for operator-owned DCs that connect to cloud.
- **Prefix allocation:** Frame `/56`-per-host as one template among others
  (including `/64` per VLAN/link with longer host carve-outs such as `/80`);
  lead with an explicit per-role numbering policy sized for growth; note when
  `/64` is hard (SLAAC / some TCAM) vs closed-DC longer prefixes; mention
  Kubernetes/CNI needing multiple ranges without a cluster recipe; clarify
  `/72` carve-out vs node `/64`.
- **Observability / probes (Sulabh feedback):** Per-AF TCP handshake metrics;
  when probing VIPs by address, still present production SNI/`Host`; clarify
  that a failed ping alone does not prove "no route."
- **Client-side load balancing:** Weights from service discovery, endpoint
  freshness, and long-lived multiplexed-pool caveats; prefer shared-library
  Happy Eyeballs / spreading (upgrade-as-readiness-gate) over per-app
  reimplementation.
- **Address selection / client LB (Rule 9):** Frame RFC 6724 Rule 9 as breaking
  DNS load balancing; cite draft-martin-ipv6-addr-selection-updates as the
  attempted OS fix and draft-ietf-6man-rfc6724-update for the orthogonal
  policy-table/ULA axis; until Rule 9 is fixed on hosts, clients must handle
  spreading and review destination selection per client (Happy Eyeballs
  parallel), especially for DC backends. When all candidates fail, report the
  most pertinent error (furthest progress), not only the first attempt.
- **Application readiness (dependency gates):** Version/image is a
  prerequisite, not proof of IPv6 readiness; pair it with the effective
  configuration profile (CM inheritance/overrides, independently deployed
  config versions) and end-to-end path validation.
- **Address representation:** Operators MAY use consistent non-RFC 5952 text
  forms in comparison tables for scanning; interchange/storage still binary or
  RFC 5952.
- **Name resolution (`getaddrinfo`):** Iterate candidates until connect succeeds;
  prefer runtime Happy Eyeballs helpers (`net.Dialer`, Node `net.connect`
  `autoSelectFamily`); correct Node lookup API naming.
- **ICMPv6 / PMTUD:** Cite DPLPMTUD (RFC 8899) alongside classic PMTUD where
  ICMP-based discovery is unreliable.
- **Acknowledgments:** Spiro Stathakis (isp6), Sulabh Soneji, Andrew
  Yourtchenko (Cisco).

## Revision -02
- **Revision -02:** Bump Internet-Draft version and date for Datatracker
  submission; build outputs renamed to match.
- **Related Guides (§1.2) and IPv6 testing cross-references:** Add informative
  references to `draft-ietf-v6ops-ipv6-app-testing` (the application IPv6-testing
  companion) and `draft-ietf-v6ops-ipv6-only` (IPv6-only/IPv6-Mostly terminology).
  Cite the app-testing draft for addresses-as-data testing (§2.6), dual-stack
  regression tracing and per-flow call trees (§5.3, §5.8), allow/deny lists at
  ACL propagation (§8.7), connectivity-scenario coverage in CI (§12.3), testing
  without IPv4 loopback (§12.4), and address-selection/filtering failure modes
  (§13.5); align connectivity-scenario terminology in §8.5.
- **Localhost pitfalls (§11.4):** Distinguish **listen/bind** (must cover `::1` or
  `localhost`) from **client connect** to `127.0.0.1` (acceptable when loopback
  IPv4 remains on `lo`); note Linux cannot disable kernel IPv4 entirely.
- **Naming services (§2.9), host agents (§5.5), static analysis (§11.8):**
  Cross-link localhost guidance; narrow CI rules to listen/bind patterns, not
  every `127.0.0.1` literal.
- **Prefix allocation (§8.1):** Hybrid environments **MAY** adopt cloud-aligned
  numbering on bare metal when provider constraints simplify cross-site IPAM;
  reaffirm operator-controlled fabric scope.
- **Introduction (§1.1) and hybrid cloud (§10):** Clarify scope --- operator-owned
  data centers, not native IaaS deployment; cloud constraints still matter for
  hybrid on-premise programs.
- **Front matter:** Add removable "About This Document" note (GitHub source,
  Datatracker status, v6ops mailing list).
- **Internal vs external (§8.5):** Dual-homed edge hosts during internal IPv6
  rollout --- unreachable (not blackhole) routes when internal NIC is still
  IPv4-only; cross-link from name resolution (§12).

## Revision -01
- **Revision -01:** Bump Internet-Draft version for Datatracker submission; build
  outputs renamed to match (makefile reads version from front matter).
- **Document structure (major):** Reorganize after §2 into a dual-track layout —
  **Part I** (§4 transition, §5 observability) and **Part II** (§7 OOB through
  §14 diagnostics, bottom-up). Rewrite §1.3 with rationale and role-based
  reading paths; update Abstract. No substantive content removed.
- **Acknowledgments (§17):** List document contributors (Jason Healy).
- **Introduction (§1):** Correct SRE expansion to Site Reliability Engineers.
- **Static addressing (§8.2):** Disable RA on switch ports and SLAAC on hosts
  (two layers of protection).
- **Build:** Drop `stream = "IETF"` for individual Datatracker submission; strip
  default `submissionType="IETF"` in `fix-mmark-xml.py` (fixes idnits
  SUBMISSION_TYPE_UNEXPECTED).
- **Introduction (§1):** Remove v6ops charter paragraph; expand Related Guides
  with RFC 7381 and RFC 4038.
- **Name resolution (§12):** Hostname connect retry across A/AAAA; Happy
  Eyeballs IPv4 delay; runtime-specific resolution (Java, non-glibc).
- **Addressing (§8):** `fe80::1` gateway as good practice; prefix allocation
  (/72 in closed DCs, NAT tracing); internal prefix routing filter; semantic
  prefix coloring in monitoring UIs; host IPv6 via IPAM correlation without
  AAAA for outbound/agent dual-stack staging.
- **Application readiness (§11):** Developer dual-stack/IPv6-only test
  environments; AI coding agent IPv6 skills in CI; dependency readiness gates
  (minimum library/image versions monitored in CI and inventory).
- **Network diagnostics (§14):** Reverse DNS and controlled ICMP echo inside
  the fabric.
- **ICMPv6 (§10):** World IPv6 Day/Launch PMTUD anecdote replaces LinkedIn
  example.
- **Observability (§5):** Dual-stack regression monitoring; treat IPv6 failures
  as hard failures.
- **Out-of-band (§7):** IPMI over IPv6 for remote reboot and provisioning.
- **Hybrid cloud (§10, new):** On-premise plus AWS/Azure/GCP; gateway vs direct
  connectivity models; provider IPv6 gap matrix; cloud as uncontrollable platform
  software --- inventory and support cases early.
- **Transition (§4):** Cultural shift and jump hosts before emergencies; dual-stack
  and IPv6-only employee Wi-Fi; optional IPv6-only guest Wi-Fi for vendor demos;
  IPv4-only exception process with remediation plans (security-style waivers).
- **Internal vs external scope (§8.5):** IPv6-only on internal interfaces;
  dual-stack external edges; dual-homed edge servers for administration.
