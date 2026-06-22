# From Helpdesk to Networking in Bristol — A Pragmatist's Roadmap

*Researched June 2026 for a Bristol-based career changer. You already have the helpdesk-entry plan handled (A+, ServiceNow, AD/Entra). This report is only about the **networking part that comes after**, and which flavour of it to aim at given that you want the steady, un-hyped, AI-resistant path — not the glamorous, crowded one.*

> **Note on figures:** Several authoritative sites (ITJobsWatch, gov.uk, BLS, Gartner) block automated fetching, so some numbers were extracted from search summaries quoting those pages. They're consistent across multiple independent sources, but treat any single load-bearing figure as "verify before you bet on it." Sources are linked throughout.

---

## 1. The headline answer

For *your* specific criteria — least likely to be eaten by AI, least oversaturated, least glamorous/hyped — the winner is not a technology. It's a **context**:

> **Become a network / infrastructure engineer inside the UK cleared defence & government sector (Bristol/Corsham/Cheltenham), and keep yourself on the "design + automation" side of the work rather than the "press buttons in the NOC" side.**

The clearance is the moat. It single-handedly satisfies all three of your requirements at once, which no pure technology choice does:

- **AI-resistant** — a UK SC/DV clearance can only be held by a vetted, UK-resident, on-site human. You cannot offshore it and you cannot automate the *accountability* for classified infrastructure. ([focuscloudgroup.org](https://www.focuscloudgroup.org/resources/blog/security-clearance-it-jobs-in-the-microsoft-ecosystem--a-global-guide/))
- **Not saturated** — only ~180,000 people in the entire UK hold active clearance, versus ~1.98 million tech professionals. The cleared-*and*-skilled intersection is a tiny pool. ([brightboxgrp.com](https://www.brightboxgrp.com/articles/war-for-security-cleared-resource))
- **Not glamorous** — defence networking is deeply unsexy. No one makes TikToks about patching switches at Abbey Wood. That's exactly why it pays a premium and isn't flooded with bootcamp grads.

And it happens to be sitting on your doorstep. Bristol is arguably the best city in the UK outside London to run this exact play.

---

## 2. The three networking paths, explained plainly

You said you don't know which is which. Here they are, day-to-day, with UK pay.

### Path A — Traditional Network Engineer / Administrator (routing & switching, Cisco)
**What you actually do:** configure and maintain routers, switches, firewalls, VLANs, DNS/DHCP, IP addressing; monitor performance; patch firmware; troubleshoot outages; document configs. "Administrator" = day-to-day operations/maintenance (lower paid). "Engineer" = designing and building new infrastructure (higher paid).

**UK pay:** Junior ~£30k → Network Engineer median **£60k** → Senior **~£65k** (London £72.5k). Network *Administrator* (ops title) is notably lower at **~£34k**. ([ITJobsWatch — Network Engineer](https://www.itjobswatch.co.uk/jobs/uk/network%20engineer.do), [Senior](https://www.itjobswatch.co.uk/jobs/uk/senior%20network%20engineer.do), [Administrator](https://www.itjobswatch.co.uk/jobs/england/network%20administrator.do))

### Path B — Network Security Engineer (firewalls, SIEM, SOC, defence)
**What you actually do:** write firewall policies and ACLs, run VPNs/IDS/IPS, harden devices, and/or monitor SIEM dashboards in a SOC triaging alerts and investigating incidents.

**UK pay:** Junior/SOC analyst £25k–£40k → mid £45k–£60k → Hays guide £54k–£95k; CISO ceiling £110k–£185k+. ([secure-recruitment.com](https://www.secure-recruitment.com/the-2025-uk-cybersecurity-specialist-salary-guide/), [stationx.net](https://www.stationx.net/entry-level-cyber-security-salaries/))

### Path C — Cloud Network Engineer (AWS/Azure, VPCs, SD-WAN, hybrid)
**What you actually do:** design virtual networks (AWS VPCs / Azure VNets), subnets, route tables, cloud VPNs, hybrid connectivity (SD-WAN/MPLS); automate it all with infrastructure-as-code.

**UK pay:** highest of the three — Cloud Network Engineer median **£70k**, AWS specialism **£75k**; entry £30k–£45k, senior £70k–£100k+; contract £600–£800/day. ([ITJobsWatch — Cloud Network Engineer](https://www.itjobswatch.co.uk/jobs/uk/cloud%20network%20engineer.do), [AWS Engineer](https://www.itjobswatch.co.uk/jobs/uk/aws%20engineer.do))

**Rough pay ranking:** Cloud (~£70–75k) > Network Engineer (~£60k) > Network Admin (~£34k); Security overlaps and has the highest ceiling.

---

## 3. The core decision: what to avoid, and why

The evidence pushes back hard against the paths that *feel* like the obvious modern choices.

### ❌ Avoid entry-level cybersecurity as your target — it's the over-hyped, oversaturated one
You suspected this, and you were right.
- A single junior cyber role can draw **5,000+ applications**; **63%** of cyber postings demand 2–6 years' experience and only **~17%** are genuinely entry-level. ([programs.com](https://programs.com/resources/cybersecurity-graduate-unemployment/))
- Cyber-grad unemployment is reported at **~9%, nearly double** the ~5% all-graduate rate — directly contradicting the famous marketing line of "0% cybersecurity unemployment." ([programs.com](https://programs.com/resources/cybersecurity-graduate-unemployment/))
- **ISC2 quietly dropped its global "workforce gap" headline number in 2025**, saying members need *specific skills, not headcount*. The "3.5 million unfilled jobs" figure is a single vendor's projection (Cybersecurity Ventures), and a CISA advisor has publicly called the shortage **"largely a myth."** ([meritalk.com](https://www.meritalk.com/articles/isc2-report-cyber-experts-say-they-need-skills-more-than-headcount/), [afcea.org](https://www.afcea.org/signal-media/cyber-edge/cyber-workforce-shortage-myth))
- **UK cyber job postings fell ~33% in 2024** to 32,370, and the genuine UK gap is in *basic* skills at SMEs — not the glamorous pentest roles people train for. ([gov.uk DSIT 2025](https://www.gov.uk/government/publications/cyber-security-skills-in-the-uk-labour-market-2025/cyber-security-skills-in-the-uk-labour-market-2025))

This doesn't mean *security* is dead — it means **chasing a "cyber security analyst" first job is the crowded route**. Security skills bolted onto a network-engineering foundation (inside a cleared role) is the smart route.

### ⚠️ Be careful which *part* of networking you do — AI splits the field in two
The automation line runs straight through network engineering:
- US **Network Architects: +12%** growth to 2034, ~$130k median. US **Network/Systems Administrators: −4%**, explicitly because of automation, DevOps and Networks-as-a-Service. ([BLS Architects](https://www.bls.gov/ooh/computer-and-information-technology/computer-network-architects.htm), [BLS Admins](https://www.bls.gov/ooh/computer-and-information-technology/network-and-computer-systems-administrators.htm))
- Gartner: GenAI will produce **25% of initial network configs by 2027** (was <3% in 2024); 30% of enterprises will automate >half their network activity by 2026. ([Gartner](https://www.gartner.com/en/newsroom/press-releases/2024-09-18-gartner-says-30-percent-of-enterprises-will-automate-more-than-half-of-their-network-activities-by-2026))
- Real example: Intel went from 20 engineers/3,000 devices (2019) to **13 engineers/5,500 devices (2025)** by upskilling into automation. ([networkworld.com](https://www.networkworld.com/article/4123790/network-engineers-take-on-netdevops-roles-to-advance-stalled-automation-efforts.html))

**Translation:** L1 NOC monitoring and repetitive config = exposed. Design, troubleshooting novel failures, and **NetDevOps (Python + infrastructure-as-code)** = safe and rising. So learn the automation, don't fear it — it's your insurance policy.

### 🏆 The genuinely un-saturated niches (if you want to go even further off the beaten path)
The single most AI/saturation-proof corner the research surfaced is **OT/ICS/SCADA networking** — the industrial networks behind power, manufacturing, defence platforms, utilities. It's niche, on-site, accountability-heavy, undersupplied, and bootcamp grads don't touch it (OT security market ~$15.6B→$32.4B 2020–2025). ([infosecinstitute.com](https://www.infosecinstitute.com/roles/ot-security-practitioner-careers/)) Adjacent: **data-centre physical infrastructure** — ~340,000+ unfilled roles driven by the AI buildout. ([introl.com](https://introl.com/blog/data-center-workforce-shortage-340000-unfilled-positions-2026)) File these as "level-up directions" once you're established — both pair naturally with defence/industrial Bristol employers.

---

## 4. Why Bristol makes this easy

Bristol/South West is one of the densest cleared-tech clusters in the UK:

- **MOD Abbey Wood (Stoke Gifford)** — HQ of Defence Equipment & Support, ~11,500 staff, the regional anchor for cleared IT work. ([des.mod.uk](https://des.mod.uk/who-we-are/locations/bristol/))
- **Defence primes on the doorstep:** Leonardo (Bristol = HQ of its UK Cyber & Security team, ~150 staff), Thales (16 UK sites, SW cyber roles), Babcock (live *Network Security Engineer* roles at Corsham), QinetiQ, Leidos, CGI, BAE, MBDA. ([leonardo](https://uk.leonardo.com/en/about/uk-locations/bristol), [babcock](https://jobs.babcockinternational.com/Babcock/job/Corsham-Network-Security-Engineer-SN13-9NP/1277215101))
- **MOD Corsham** — the MOD's actual digital/cyber hub, ~25 min from Bristol.
- **GCHQ / NCSC in Cheltenham** (~45–50 miles) — volume recruiter for cyber/network ops, DV-level. ([gchq-careers](https://www.gchq-careers.co.uk/jobs.html))
- **Aerospace at Filton:** Airbus, Rolls-Royce, GKN — Northern Europe's largest aerospace engineering cluster.
- **Finance/commercial:** Hargreaves Lansdown runs a 500+ strong Bristol IT team (Kafka/Kubernetes/Splunk) and hires from Helpdesk up to Senior Identity Engineer — a strong *non-defence* fallback ladder. ([hargreaveslansdownjobs](https://www.hargreaveslansdownjobs.co.uk/departments/it))
- Plus NHS (UHBW), University of Bristol, Bristol City Council, and a busy **MSP cluster** (Stripe OLT, Dial A Geek, Croft, Systemagic, ARO) — MSPs are a classic helpdesk→networking on-ramp.

**Cleared-role density:** ~202 SC-cleared roles and ~82 defence roles show on the Bristol job boards at any time; SecurityClearedJobs runs dedicated Bristol/Corsham feeds. SC network roles in the area routinely advertise £50–56k (5 days on-site), and Corsham senior network roles £62–72k. ([totaljobs SC Bristol](https://www.totaljobs.com/jobs/sc-cleared/in-bristol))

### Bristol salary ladder (realistic)
| Stage | Typical Bristol pay |
|---|---|
| 1st line / helpdesk (your entry) | ~£23k–£27k ([reed](https://www.reed.co.uk/jobs/1st-line-support-jobs-in-bristol)) |
| 2nd line support | ~£28k–£38k |
| Network / Infrastructure Engineer | ~£40k–£55k (Bristol avg runs a touch below UK median) |
| **+ SC clearance** | **£50k–£72k** ([robert half Bristol](https://www.roberthalf.com/gb/en/job-details/security-network-engineer/bristol)) |
| Senior / DV-cleared / contract | £72k–£100k, or £475+/day contracting |

---

## 5. The clearance moat — how it actually works

This is the part most people don't understand, so it's your edge.

- **You cannot apply for clearance yourself.** It must be *sponsored* by an employer for a specific role that needs it. The clearance is owned by the sponsor, not you. This is *good news*: it means the only way in is through a job, and once you're in, you're scarce. ([gov.uk sponsor guidance](https://www.gov.uk/guidance/united-kingdom-security-vetting-sponsor))
- **Levels:** BPSS (basic screening, ~1–2 weeks) → CTC (~3 yrs residency) → **SC** (5 yrs UK residency, the common defence-IT level) → **DV** (7 of last 10 yrs residency, for TOP SECRET / GCHQ). ([gov.uk clearance levels](https://www.gov.uk/government/publications/united-kingdom-security-vetting-clearance-levels/national-security-vetting-clearance-levels))
- **Timelines (2025–26 reality):** SC commonly 6–12 weeks; DV up to ~9 months. ([morson](https://www.morson.com/how-do-i-get-security-clearance-in-the-uk))
- **The pay premium is real:** median **DV-cleared Network Engineer ~£72k vs ~£60k** non-cleared — roughly a **£12k / ~20% uplift** for the same technical job. Industry rule of thumb is +10–15% for SC, more for DV. ([ITJobsWatch DV Network Engineer](https://www.itjobswatch.co.uk/jobs/uk/dv%20cleared%20network%20engineer.do))
- **Eligibility check for you:** SC needs 5 continuous years UK residency and is "not routinely available to non-UK nationals." Main disqualifiers are unresolved serious debt and undisclosed criminal history. Worth confirming you meet the residency bar before betting on this route.

**The play:** get a permanent role at an MSP-serving-government or a defence prime → they sponsor your SC (free to you) → stay ~2–3 years building *cleared* network experience → then you can move into far higher-paid cleared contracting, with clearance being portable between cleared employers. ([sandersonplc](https://www.sandersonplc.com/blog/sc-clearance-in-2026-what-you-need-to-know/))

---

## 6. The concrete roadmap (helpdesk → cleared network engineer)

**Phase 0 — now to ~3 months: land the helpdesk job.** (Your existing plan — A+, ServiceNow, AD/Entra. Don't change it.) *When choosing between offers, bias toward an MSP that serves government/defence clients, or a 1st-line role at a defence contractor — that's your clearance on-ramp.*

**Phase 1 — months ~3–9: get the networking foundation.**
- **CompTIA Network+ (N10-009).** Free course: **Professor Messer** (87 videos, ~13 hrs). You already trust him from A+. Exam ~£265–£315 inc. VAT. ([Professor Messer N10-009](https://www.professormesser.com/network-plus/n10-009/n10-009-video/n10-009-training-course/))
  - *Sequencing note:* since you'll have A+ and a helpdesk job, some advise skipping Network+ and going straight to CCNA, because CCNA is what UK network ads actually name. Reasonable take: do Network+ if you want a confidence-building win and a line on the CV fast; otherwise go straight to CCNA. ([examcert](https://www.examcert.app/blog/comptia-network-plus-vs-ccna-which-first/))

**Phase 2 — months ~6–14: the cert that matters most.**
- **Cisco CCNA (200-301).** This is *the* one UK hiring managers name for junior network roles. ~200–300 study hours, realistically 4–6 months at ~10 hrs/week. Exam ~$300–330 + UK VAT (confirm at Pearson VUE checkout).
  - Free course: **Jeremy's IT Lab** on YouTube — widely regarded as the best free CCNA resource, full labs included. ([Jeremy's IT Lab](https://www.youtube.com/playlist?list=PLhTW6Fulbw1Tqaa9cTEpAZo86TCO6xfYS)) Backup: **David Bombal** (free) and **Cisco Networking Academy** (free).

**Phase 3 — ongoing: build a homelab you can talk about in interviews.** This is what separates the lower CCNA salary band from the higher one. ([certempire](https://certempire.com/is-ccna-worth-it/))
- Free tools: **Packet Tracer** (beginner), **GNS3** / **EVE-NG Community** (real images, multi-vendor).
- Projects, in order: subnetting drills → VLANs + inter-VLAN routing (router-on-a-stick) + DHCP → a **pfSense/OPNsense firewall** with segmented VLANs (Management/Lab/Servers), NAT and firewall rules → then deliberately break things and practise troubleshooting with `show` commands and Wireshark. ([layer8packet](https://www.layer8packet.io/home/building-a-home-lab-for-network-engineers-a-comprehensive-guide)) *You already have a homelab — point it at this.*

**Phase 4 — your AI insurance + your specialisation (months ~12+):**
- **Learn network automation: Python basics + Ansible + a touch of infrastructure-as-code.** This is what keeps you on the *safe* (architect/NetDevOps) side of the AI line rather than the *exposed* (manual NOC) side. Your existing HTML/CSS/JS means you're not scared of code — lean into that; it's a genuine advantage over typical network candidates.
- **Then pick a specialisation that deepens the moat**, e.g. a firewall vendor cert (**Fortinet FCP** or **Palo Alto PCNSA** — both heavily used in defence) or **Azure Network Engineer (AZ-700)** for the cloud-hybrid angle. Multi-vendor firewall skill (Cisco ASA / Palo Alto / FortiGate) is repeatedly cited as market-rewarded in Bristol.

**Alternative route worth knowing:** there's a funded **Level 4 Network Engineer apprenticeship (ST0127)**, ~24 months, employer-paid. If a defence employer offers an apprenticeship that includes clearance sponsorship, that can be a faster, paid path than self-study. ([apprenticeship standard](https://skillsengland.education.gov.uk/apprenticeship-standards/st0127-v1-2))

---

## 7. Bottom line — what I'd actually do in your shoes

1. **Target:** network/infrastructure engineer, **not** "cyber analyst" (crowded) and **not** manual NOC admin (AI-exposed).
2. **Moat:** get into a **cleared defence/government context** in Bristol/Corsham — it solves saturation, AI, and offshoring in one move, and pays ~20% more.
3. **On-ramp:** make your *helpdesk* job one that touches government/defence (MSP or prime) so they sponsor your SC clearance.
4. **Certs:** Network+ (optional, fast win) → **CCNA** (the real one) → a firewall or Azure cert later.
5. **Insurance:** learn **Python + automation** so you're the engineer using the AI tools, not the one replaced by them. Your web-dev background makes this easy.
6. **Homelab:** build and document VLANs + a pfSense firewall lab you can demo in interviews.
7. **Stretch niches** if you want maximum obscurity-equals-security: **OT/ICS/SCADA** networking — perfectly aligned with Bristol's defence/industrial base.

It's unsexy, it's regional, it's clearance-gated, and that is *exactly* why it's a durable, hard-to-replace career for someone who wants a solid living without chasing hype. Bristol is one of the best places in the country to run it.

---

### Honesty caveats
- "AI won't replace network engineers" pieces often come from training vendors with a reassurance incentive; the *neutral* signal (BLS split, Gartner automation %, ISC2 dropping its gap number) is the more reliable read, and it still supports the design+automation+clearance strategy above.
- Bristol salary specifics vary by source and methodology (advertised medians vs self-reported averages); treat ranges as directional.
- Confirm your own SC residency eligibility (5 continuous UK years) before committing to the defence route.
