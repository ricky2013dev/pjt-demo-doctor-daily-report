# Healthcare AI — Data & Action Flow

## Overview

Five AI-driven goals consume a shared set of patient data sources. Each goal draws on different combinations of data to deliver its output.

---

## Master Data → Goals Map

```mermaid
flowchart LR
    subgraph DATA["📦 Data Sources"]
        direction TB
        ID["🏥 Insurance Detail\n• Policy / payer\n• Coverage dates\n• Benefit limits\n• Deductible / copay"]
        AP["📅 Appointment\n• Scheduled date\n• Provider\n• Procedure codes\n• Facility"]
        TP["📋 Treatment Plan\n• Planned procedures\n• Phase / priority\n• Estimated cost\n• Provider notes"]
        TH["🗂️ Treatment History\n• Completed procedures\n• Dates of service\n• Outcomes\n• Frequencies used"]
        CH["💳 Claim History\n• Claims submitted\n• Paid / denied\n• Remaining benefits\n• Pre-auth records"]
    end

    subgraph GOALS["🎯 Goals"]
        direction TB
        G1(["✅ Validation of\nUpcoming Treatment"])
        G2(["💡 Treatment\nSuggestion"])
        G3(["🛡️ Loss\nPrevention"])
        G4(["📑 Covered Benefit\nValidation"])
        G5(["⚡ Treatment Optimize\nSuggestion"])
    end

    ID  --> G1
    AP  --> G1
    TP  --> G1
    TH  --> G1
    CH  --> G1

    TH  --> G2
    TP  --> G2
    ID  --> G2

    CH  --> G3
    TH  --> G3
    ID  --> G3
    TP  --> G3

    ID  --> G4
    CH  --> G4
    AP  --> G4

    TP  --> G5
    TH  --> G5
    CH  --> G5
    ID  --> G5

    style DATA  fill:#f0f4ff,stroke:#6c8ebf,stroke-width:1.5px
    style GOALS fill:#fff8e1,stroke:#f0b429,stroke-width:1.5px
```

---

## Per-Goal Data Dependency

```mermaid
flowchart TD
    subgraph G1["✅ Validation of Upcoming Treatment"]
        direction LR
        V_ID["Insurance Detail"] & V_AP["Appointment"] & V_TP["Treatment Plan"] & V_TH["Treatment History"] & V_CH["Claim History"]
        --> VAL(["Approved / Pending / Denied"])
    end

    subgraph G2["💡 Treatment Suggestion"]
        direction LR
        S_TH["Treatment History"] & S_TP["Treatment Plan"] & S_ID["Insurance Detail"]
        --> SUG(["Recommended Next Procedures"])
    end

    subgraph G3["🛡️ Loss Prevention"]
        direction LR
        L_CH["Claim History"] & L_TH["Treatment History"] & L_ID["Insurance Detail"] & L_TP["Treatment Plan"]
        --> LOSS(["Risk Flag / Alert"])
    end

    subgraph G4["📑 Covered Benefit Validation"]
        direction LR
        B_ID["Insurance Detail"] & B_CH["Claim History"] & B_AP["Appointment"]
        --> BEN(["In-Scope / Out-of-Scope"])
    end

    subgraph G5["⚡ Treatment Optimize Suggestion"]
        direction LR
        O_TP["Treatment Plan"] & O_TH["Treatment History"] & O_CH["Claim History"] & O_ID["Insurance Detail"]
        --> OPT(["Optimized Procedure Sequence"])
    end
```

---

## Goal Descriptions & Key Logic

| # | Goal | Primary Inputs | Key Logic | Output |
|---|------|---------------|-----------|--------|
| 1 | **Validation of Upcoming Treatment** | All 5 sources | Coverage active? Procedure covered? Frequency limit reached? Pre-auth needed? | Approved / Pending / Denied |
| 2 | **Treatment Suggestion** | Treatment History, Plan, Insurance | What procedures are overdue or indicated by history? What does the plan omit? | Prioritized procedure list |
| 3 | **Loss Prevention** | Claim History, Treatment History, Insurance, Plan | Duplicate billing? Frequency abuse? Claim anomaly vs history? | Risk score / alert |
| 4 | **Covered Benefit Validation** | Insurance Detail, Claim History, Appointment | Is the scheduled procedure within the benefit scope and annual limit? | In-scope / Out-of-scope |
| 5 | **Treatment Optimize Suggestion** | Treatment Plan, History, Claims, Insurance | Resequence procedures to maximize coverage, minimize cost, align with benefit year | Optimized plan |

---

## Full Sequence (All Goals)

```mermaid
sequenceDiagram
    actor Provider
    participant DataLayer as Data Layer\n(5 sources)
    participant Engine as AI Engine

    Provider->>Engine: Submit patient context

    Engine->>DataLayer: Fetch all 5 sources in parallel

    Engine->>Engine: ✅ Validate upcoming treatment
    Engine-->>Provider: Approved / Pending / Denied

    Engine->>Engine: 💡 Generate treatment suggestion
    Engine-->>Provider: Recommended next procedures

    Engine->>Engine: 🛡️ Run loss prevention check
    Engine-->>Provider: Risk flag (if any)

    Engine->>Engine: 📑 Validate covered benefits
    Engine-->>Provider: In-scope / Out-of-scope breakdown

    Engine->>Engine: ⚡ Optimize treatment sequence
    Engine-->>Provider: Reordered treatment plan
```

---

## Extensibility Notes

Additional data sources that can extend any goal:

| Source | Relevant Goals |
|---|---|
| **Fee Schedule** | Validation, Covered Benefit, Optimize |
| **CDT / CPT Code Catalog** | Validation, Suggestion, Covered Benefit |
| **Referral / Authorization** | Validation, Covered Benefit |
| **Patient Demographics** | Suggestion, Loss Prevention |
| **Provider Network** | Covered Benefit, Optimize |
| **Clinical Guidelines** | Suggestion, Optimize |
