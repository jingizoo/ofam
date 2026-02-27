# TARDIS OS + SQL Upgrade (Phase 1) — Execution Plan (Wiki)

## 1. Purpose

Upgrade **TARDIS infrastructure** to TU-supported standards by uplifting **Windows Server + SQL Server** with **minimal application change**, while maintaining current functional behavior and operational cadence.

## 2. Scope

### In scope (Phase 1)

* Provision new **PreProd + Prod** infrastructure
* Install/upgrade **Windows Server** and **SQL Server**
* Configure SQL **High Availability** (2-node Availability Group per environment)
* Migrate/restore **all required databases** (incl. **TimeLord**)
* Migrate/recreate **SQL Agent jobs** and operational schedules
* Re-establish **replication/subscriptions** for listed databases
* Update TARDIS **batch** and **thick client** configuration to point to new DB endpoints
* Execute **manual regression**, batch validation, and **Finance UAT**
* Produce **PDLC/JPD** documentation + RACI + cutover plan

### Out of scope (Phase 2 / later)

* 3-tier/web/API redesign
* Replication redesign / volume reduction / aggregation changes
* New functional enhancements or integration rewrites

## 3. Assumptions

* Phase 1 keeps the **current 2-tier** pattern (thick client → SQL) unless InfoSec mandates change.
* iDynamics is a **bespoke development/support** vendor and **does not** perform TU server provisioning/migration activities (TU teams execute infra/DB work).
* Testing is **manual** (screen-by-screen) plus **batch test-data scripting** for regression validation.
* SQL target is **2019** initially; **2022 is gated** pending replication/AG constraints confirmation.

---

## 4. Current State (context)

* **TARDIS thick client**: .NET client installed on Finance PCs/laptops.
* **TARDIS batch/server process**: .NET command-line/server process (BillRun style jobs) executed on a server (currently often close to DB for performance).
* **Database**: SQL Server backend + replication to support downstream needs.
* **Credential model**: historically includes an encrypted connection string on endpoints; alternative approaches (Windows auth / vault) are possible but require decisions and constraints analysis.

---

## 5. Target Topology (minimum)

### Environments

| Environment | VM count | SQL HA pattern                    | Notes                  |
| ----------- | -------: | --------------------------------- | ---------------------- |
| PreProd     |        2 | 2-node **SQL Availability Group** | Rehearsal + regression |
| Prod        |        2 | 2-node **SQL Availability Group** | Cutover target         |

### Proposed target stack (to confirm)

| Layer | Proposed                | Notes                                                     |
| ----- | ----------------------- | --------------------------------------------------------- |
| OS    | **Windows Server 2025** | Apply TU baseline hardening                               |
| SQL   | **SQL Server 2019**     | **SQL 2022** only after replication constraints confirmed |

### Connectivity (decision point)

* If keeping current architecture, **VPN → DB port access** may be required for thick client connectivity (InfoSec approval required).
* Preferred endpoint for apps/batch: **AG Listener** (stable name vs node names).

---

## 6. Roles & Ownership Model

| Team                                                           | What they own                                                                                             |
| -------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Platform Engineer / UK IT (or TU IT GCC if access granted)** | Provision VMs, storage, base OS readiness                                                                 |
| **Network Engineer / InfoSec**                                 | Network enablement, firewall/ports, access approvals                                                      |
| **DevOps Engineer**                                            | Deploy OS + SQL binaries, configure WSFC/AG, baseline automation                                          |
| **UK SQL DBA (or TU IT GCC DBA if access granted)**            | DB restore/migration, SQL Agent jobs, replication, health/perf checks                                     |
| **iDynamics**                                                  | TARDIS app/batch compatibility validation, defect triage, required code/config changes (quoted if needed) |
| **FinSys**                                                     | Scenario/test coordination, app config coordination, validation support                                   |
| **TU Local IT**                                                | Tester laptop setup, client deployment support                                                            |
| **Finance**                                                    | UAT scripts + sign-off                                                                                    |

---

## 7. Work Plan (Actions — tabular)

### 7.1 Non-Prod (PreProd) build + rehearsal

|    ID | Workstream            | Action                                                                                           | Primary Owner                    | Inputs / Dependencies                | Output / Acceptance                     |
| ----: | --------------------- | ------------------------------------------------------------------------------------------------ | -------------------------------- | ------------------------------------ | --------------------------------------- |
| NP-01 | Provisioning          | Provision **2× PreProd VMs** + storage                                                           | Platform Eng (UK IT / TU IT GCC) | VM approvals, sizing                 | VMs created + reachable                 |
| NP-02 | Network               | Network enablement (DNS/IPs/routing)                                                             | Network Eng                      | VLAN/subnet, firewall intake         | Connectivity baseline ready             |
| NP-03 | OS                    | Deploy **Windows Server 2025** + hardening                                                       | DevOps                           | OS images/baseline                   | OS compliant with TU baseline           |
| NP-04 | SQL                   | Install SQL (2019; 2022 gated)                                                                   | DevOps + DBA                     | Service accounts, storage            | SQL installed + patched                 |
| NP-05 | HA                    | Configure **WSFC + AG (2-node)** + Listener                                                      | DevOps + DBA                     | AD objects, ports, quorum            | AG + listener working                   |
| NP-06 | DB Migration          | Restore/migrate DBs (incl **TimeLord**)                                                          | DBA                              | Backups, restore access              | DBs online; DBCC OK                     |
| NP-07 | SQL Agent             | Migrate/recreate SQL Agent jobs + schedules (initially disabled)                                 | DBA                              | Job inventory, proxies               | Job parity achieved                     |
| NP-08 | Replication           | Configure **Subscriber** on new PreProd                                                          | DBA                              | Replication topology                 | Subscriber configured                   |
| NP-09 | Replication           | Recreate replication for: **Admin, Audit, ML_Main5, OL_Audit, Threesixty, audit_Call_Validate**  | DBA (+ Source Systems if needed) | Publisher access if changes required | Replication healthy; latency acceptable |
| NP-10 | Server Jobs           | “Other jobs” parity on new server (same as old)                                                  | DBA                              | Old server job list                  | Operational parity                      |
| NP-11 | TARDIS Batch          | Configure batch process (BillRun jobs) to new DB/Listener; update connection strings if required | iDynamics + FinSys               | New endpoint, credential model       | Batch runs successfully                 |
| NP-12 | Thick Client          | Install/config tester thick client; point to new DB/Listener                                     | iDynamics + FinSys + TU Local IT | Installer, endpoint, access          | User can login + navigate               |
| NP-13 | Test Data             | Create/seed test scenarios (UI + batch)                                                          | FinSys + Source Systems          | Scenarios, templates                 | Repeatable test dataset                 |
| NP-14 | Execution             | Execute scheduled jobs in PreProd (controlled window)                                            | DBA (+ FinSys if access)         | Enable schedules for test            | Jobs complete; logs captured            |
| NP-15 | Functional Validation | Manual screen-by-screen regression; side-by-side output checks                                   | iDynamics + FinSys               | Old vs new compare                   | Pass/defects logged                     |
| NP-16 | Finance UAT           | Finance user testing + sign-off                                                                  | Finance                          | UAT scripts/access                   | UAT sign-off                            |

---

### 7.2 Production build + cutover

|    ID | Workstream       | Action                                                    | Primary Owner                    | Inputs / Dependencies | Output / Acceptance                |
| ----: | ---------------- | --------------------------------------------------------- | -------------------------------- | --------------------- | ---------------------------------- |
| PR-01 | Provisioning     | Provision **2× Prod VMs** + storage                       | Platform Eng (UK IT / TU IT GCC) | VM approvals, sizing  | Prod VMs ready                     |
| PR-02 | OS/SQL/HA        | Deploy OS + SQL + WSFC/AG + Listener (prod)               | DevOps + DBA                     | Same as PreProd       | AG stable + listener working       |
| PR-03 | Migration        | Final backup/restore/migration to prod                    | DBA                              | Cutover window        | DBs online; checks pass            |
| PR-04 | Jobs/Replication | Enable jobs + replication in prod (controlled)            | DBA                              | PreProd learnings     | Replication healthy; schedules set |
| PR-05 | App Switch       | Update batch config + client endpoint(s) to prod listener | iDynamics + TU Local IT + FinSys | Deployment method     | Connectivity + smoke tests OK      |
| PR-06 | Go/No-Go         | Run smoke + critical flows + batch verification           | Finance + FinSys + iDynamics     | Acceptance checklist  | Go/No-Go recorded                  |
| PR-07 | Hypercare        | Monitoring + reconciliation + close-out                   | DBA + FinSys + iDynamics         | Dashboards/logs       | Stable ops + closure               |

---

## 8. Resource Profile (minimum ROM)

| Role              | Responsibilities                                                   |  Duration (ROM) |
| ----------------- | ------------------------------------------------------------------ | --------------: |
| Platform Engineer | Provision 4 VMs (2× PreProd, 2× Prod), storage, network attachment |         2 weeks |
| Network Engineer  | Network enablement + firewall workflow                             |         2 weeks |
| DevOps Engineer   | Deploy OS + SQL + configure AGs                                    |         2 weeks |
| Developer         | Deploy TARDIS server components/config; assist config changes      | part of 6 weeks |
| Tester + Dev      | Manual regression + batch validation support                       |         6 weeks |

**ROM cost (people):** ~**$150k** (indicative estimate shared by UK Architecture).
**Note:** External resources may increase elapsed time due to onboarding and need internal mentoring.

---

## 9. RACI (Phase 1 — to lock in meeting)

| Workstream                               | Responsible (does)                              | Accountable (owns outcome) | Consulted       |
| ---------------------------------------- | ----------------------------------------------- | -------------------------- | --------------- |
| VM provisioning + OS baseline            | **TU IT GCC** (if access) / else UK IT          | Infra Lead                 | Network/InfoSec |
| SQL install + AG                         | **TU IT GCC DBA** (if access) / else UK SQL DBA | DBA Lead                   | UK Architecture |
| DB restore/migration                     | DBA team                                        | DBA Lead                   | FinSys          |
| SQL Agent jobs                           | DBA team                                        | DBA Lead                   | FinSys          |
| Replication/subscriber/publisher changes | DBA + Source Systems                            | DBA Lead                   | UK Architecture |
| TARDIS batch + client config             | iDynamics + FinSys                              | App Owner                  | TU Local IT     |
| Regression + batch validation            | iDynamics + FinSys                              | App Owner                  | DBA             |
| Finance UAT                              | Finance                                         | Finance Owner              | FinSys          |
| Firewall/ports approvals                 | UK InfoSec/Network                              | Security Owner             | App Owner/DBA   |

---

## 10. Testing & Evidence (what “done” means)

### Manual regression (iDynamics approach)

* “Every screen” walkthrough in thick client:

  * Side-by-side: old DB vs new DB environment (where feasible)
  * Validate key buttons/controls populate same values and behaviors

### Batch validation

* Run batch process against test data:

  * Compare outputs between old and new environments
  * Reuse/refresh batch test-data generation script as needed

### Evidence artifacts to capture

* SQL/OS build versions + patches
* AG configuration proof (listener, failover test results)
* DB restore logs + DBCC check results
* Job inventory parity report (old vs new)
* Replication health snapshot (latency, failures)
* Test logs + defect list + UAT sign-off

---

## 11. Key Decisions / Open Questions (must resolve to proceed)

| Decision                   | Options                                               | Owner               | Why it matters                        |
| -------------------------- | ----------------------------------------------------- | ------------------- | ------------------------------------- |
| SQL target                 | 2019 now; 2022 later                                  | UK Arch + DBA       | Replication/AG compatibility gating   |
| Thick client connectivity  | Keep 2-tier (VPN→DB ports) vs alternative containment | InfoSec + Arch      | Security approval + feasibility       |
| Who executes infra/DB work | TU IT GCC vs UK teams                                 | TU Leadership       | Drives cost + schedule                |
| Batch placement            | On SQL nodes vs separate batch VM                     | Arch + DBA          | Perf vs separation and supportability |
| Credential model           | Current encrypted config vs vault vs AD-integrated    | InfoSec + App Owner | Audit exception closure               |

---

## 12. Risks & Mitigations

| Risk                                     | Impact                      | Mitigation                                                                       |
| ---------------------------------------- | --------------------------- | -------------------------------------------------------------------------------- |
| Replication constraints with SQL 2022/AG | Delays or redesign pressure | Start with SQL 2019; confirm constraints before 2022                             |
| InfoSec rejects VPN→DB access            | Thick client blocked        | Use AG listener with restricted access; evaluate vault/alternate access patterns |
| Resource availability (platform/DBA)     | Timeline slips              | Lock RACI + book resources early; minimize scope creep                           |
| Manual testing takes longer              | Extended validation         | Prioritize critical flows; run structured checklist; parallelize tester/SMEs     |
| Environment/domain constraints           | Auth model blocked          | Decide early; document compensating controls if required                         |

---

## 13. PDLC / JPD Deliverables (required for kickoff)

* Confluence **JPD** containing:

  * Scope (Phase 1), assumptions, target topology (4 VMs, AG), RACI
  * Work plan (tables above), risks, decisions, ROM resource profile/cost
  * Test plan + acceptance criteria
  * Cutover + rollback outline
* Change records: firewall/ports, service accounts, access approvals
* Cutover communications plan (Finance + support teams)

---

## 14. What to align in the next 10-minute meeting (explicit outcomes)

* Confirm **RACI**: whether **TU IT GCC** will own VM/OS/SQL/DB/replication execution if access is granted
* Confirm **target versions**: Windows 2025 + SQL 2019 (2022 gated)
* Confirm **4-VM / AG** topology is the minimum agreed design
* Confirm **InfoSec stance** on VPN→DB ports (if keeping 2-tier)
* Confirm **deliverables**: iDynamics support matrix + test checklist + estimate “menu” (OS only / SQL only / both) and TU’s infra timeline inputs

* ## Meeting outcome section (Dan / UK Architecture) — answers Suresh’s questions

### What we decided (Phase 1 scope + approach)

* **Phase 1 is a lift-and-shift upgrade only**: upgrade **Windows Server + SQL Server**, rebuild **replication + SQL Agent jobs**, and repoint **TARDIS thick client + batch** to the new SQL endpoint.
* **No modernization in Phase 1** (no 3-tier, no volume reduction/aggregation, no replication redesign beyond “repoint/rebuild”).
* **New infrastructure is required**: **PreProd + Prod**, with **High Availability (2-node Availability Group)** per environment, and app connections via **AG listener**.
* **Replication must be repointed** to the new database platform (subscriber + any publisher-side changes if required).

---

### Upgrade options (menu for Tier CO / Steering)

| Option                                         | What changes                                       | What stays                        | When/Why to choose                                        | Notes / dependencies                                                                    |
| ---------------------------------------------- | -------------------------------------------------- | --------------------------------- | --------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| **A. OS upgrade only**                         | New Windows Server build for target hosts          | SQL version unchanged (temporary) | Short-term risk reduction if SQL upgrade must be deferred | Feasibility depends on target OS + current SQL compatibility; still requires regression |
| **B. SQL upgrade only**                        | Upgrade/migrate SQL to target version              | OS unchanged (temporary)          | Useful if OS uplift is blocked by VM migration timing     | Still requires replication/job rebuild + full validation                                |
| **C. OS + SQL together (recommended)**         | Upgrade both OS and SQL on new platform            | None                              | Best path to reduce support risk and avoid repeat testing | Aligns with planned infra refresh; single regression cycle                              |
| **D. 3-tier modernization (Phase 2 ROM only)** | Web/API middle tier, remove direct DB from clients | Major change                      | Longer-term strategy, not needed for July–Sep uplift      | Requires separate discovery, sizing, and design                                         |

**Agreement:** Phase 1 focus is **Option C** unless PDLC / infra constraints force A or B.

---

### Tentative timeline (aligned to Dan discussion)

* **Nutanix / VM migration target:** virtual servers moving off VMware to **Nutanix by August** (needs coordination on where TARDIS will land).
* **Execution window for Phase 1 upgrade:** **July–September**, with a goal to be **complete by October** to avoid **end-of-year processing** impact.
* Work must be routed through **PDLC** for resourcing and governance visibility.

---

### “Who does what” (RACI direction agreed)

* **UK Platform + Network teams** will own infrastructure/network enablement work (with some capability potentially in GCC, but still under UK ownership/governance).
* **DBA team** owns SQL install/config, migration/restore, jobs, replication rebuild/repoint.
* **iDynamics** owns **application-level validation** and any required **TARDIS code/config changes** (not server provisioning/migration).
* **Finance/FinSys** support scenario definition + validation/UAT sign-off.

> **Key Suresh question:** Can TU IT GCC absorb the work?
> **Answer:** Potentially, **if access is granted**, but UK PDLC governance expects UK Platform/Network/DBA ownership. If GCC executes, it must be explicitly approved in PDLC with clear access prerequisites and accountable UK owners.

---

### Minimum resource profile (Dan’s ROM to support costing)

* **1 Platform Engineer**: provision **4 new VMs** (2× PreProd, 2× Prod), storage, network attachment
* **1 Network Engineer**: enable new servers on the network
* **1 DevOps Engineer**: deploy OS + SQL and configure **2-node Availability Group**
* **1 Developer**: deploy TARDIS solution/config to servers
* **1 Developer + 1 Tester**: manual validation/regression

**ROM durations:** Platform/Network ~2 weeks; DevOps ~2 weeks; Dev+Tester ~6 weeks.
**ROM people cost:** ~**$150k** (indicative).

---

### Governance / PDLC outcome (how we proceed)

* Work must be **intaked into PDLC** via a **Confluence JPD** page/template.
* **PAC Committee** review is required for visibility and to avoid conflicts with other programs.
* PDLC output: prioritized timeline + resource commitments (vs ad-hoc staffing).

---

### Action items (to unblock cost + schedule this week)

1. **Prepare 1-page summary for Suresh (Tier CO)** with the **three upgrade options (A/B/C)** and tentative **July–Sep** plan (target complete by Oct).
2. **Send TARDIS architecture diagrams** to the lead analyzing **BI/PeopleSoft coupling** and confirm whether invoicing/BI flows are impacted.
3. **Populate PDLC intake (Confluence JPD)** with scope, topology (4 VMs, 2-node AG), RACI, timeline, risks; present to **PAC** for resourcing.
4. Track PMO/PDLC engagement and **notify project lead** when PMO initiates next gate steps.
5. **Confirm with Nutanix team** where TARDIS lands and whether Aug migration supports provisioning/cutover sequencing.
6. Build a **target delivery plan** for **July–Sep execution** and request resource commitments via PDLC.
7. Complete **BI platform + TARDIS coupling assessment** and required actions by **July/Aug**.

If you want, paste your PDLC Confluence template headings and I’ll format this section to match it exactly.

