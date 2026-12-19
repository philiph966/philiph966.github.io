---
title: "Distributed Modular Nuclear Power Generation as an Alternative to Extra-High-Voltage Transmission Expansion in Western Ohio"
date: 2026-12-19 15:46:00 -0500
author: "Philip A. Hill"
categories: [Energy, Infrastructure]
tags: [Ohio, nuclear-energy, SMR, distributed-generation, grid-resilience, transmission]
description: "An engineering discussion of distributed small modular nuclear reactors as a potential alternative to major transmission expansion in western Ohio."
---

## Executive Summary

Growing electrical demand in western Ohio, including demand from data centers and industrial development, is driving proposals for major extra-high-voltage transmission infrastructure. These investments raise questions concerning lifecycle costs, agricultural land use, electrical reliability and national security.

An alternative worthy of formal engineering evaluation is the deployment of geographically distributed small modular nuclear reactors (SMRs) near major electrical load centers. Such an architecture could reduce dependence on long-distance transmission while retaining regional grid interconnections for redundancy and load balancing.

This paper proposes an independent technical and economic alternatives analysis. It does not establish that distributed nuclear generation can replace any specific transmission project or satisfy its required in-service date.

## 1. Centralized versus distributed generation

A conventional centralized architecture relies on large generating facilities connected to distant load centers through high-voltage transmission corridors. A distributed architecture places smaller generating facilities closer to consumption.

```text
CENTRALIZED GENERATION

              Large power plant (1,200 MW)
                          |
              High-voltage transmission
          +---------+-----+-----+---------+
          |         |           |         |
        300 MW    300 MW      300 MW    300 MW
         Load      Load        Load      Load

DISTRIBUTED GENERATION

        300 MW    300 MW      300 MW    300 MW
          SMR       SMR         SMR       SMR
          |         |           |         |
          +---------+-----------+---------+
          |      Regional interconnection |
          |         |           |         |
        300 MW    300 MW      300 MW    300 MW
         Load      Load        Load      Load
```

*Figure 1. Conceptual architectures with equivalent nameplate generation capacity. Neither illustration includes reserve capacity.*

Distributed generation would not eliminate transmission requirements. However, depending on load location and regional power flows, it could reduce the need for new long-distance transmission corridors.

## 2. Western Ohio electrical demand

Major transmission proposals in western and central Ohio, including Grid Growth West, warrant examination alongside emerging generation technologies. The relevant project scope, regulatory status, demand forecasts and required in-service dates should be confirmed directly with PJM, AES Ohio and the Ohio Power Siting Board before undertaking a project-specific analysis.

For illustration, consider a regional incremental electrical demand of 1,500 MW. This is a study assumption, not an independently verified demand forecast.

| Reactor electrical output | Units required for 1,500 MW |
| ---: | ---: |
| 5 MW | 300 |
| 50 MW | 30 |
| 75 MW | 20 |
| 150 MW | 10 |
| 300 MW | 5 |

These figures exclude reserve capacity. Reactors in the 75–300 MW range merit investigation because they may offer a balance between geographic diversification and economies of scale.

## 3. National security and grid resilience

Distributed generation could improve resilience against natural disasters, equipment failures and deliberate disruption of electrical infrastructure. The benefits depend on the system architecture and its ability to maintain essential services during disturbances.

| Consideration | Centralized generation | Distributed nuclear generation |
| --- | --- | --- |
| Long-distance transmission dependence | Generally greater | Potentially lower |
| Geographic concentration | Greater | Lower |
| Generator outage consequences | Potentially widespread | Potentially more localized |
| Fuel supply continuity | Technology dependent | Potentially long refueling intervals |
| Autonomous regional operation | Design dependent | Possible with suitable microgrids |
| Physical security | Concentrated facilities | More facilities to protect |
| Cybersecurity | Required | Required across distributed systems |

An important design objective is **islanding capability**: the ability of a regional electrical network to disconnect safely from the larger grid while continuing to supply essential local services.

This requires appropriate protection systems, frequency and voltage regulation, load management, energy storage or other balancing resources, and restart capability. Nuclear facilities must also maintain safe shutdown and cooling under abnormal conditions. Distributed generation does not automatically confer these capabilities.

## 4. Illustrative economic analysis

Consider six 300 MW reactors serving a hypothetical 1,500 MW regional demand.

| Parameter | Assumption |
| --- | ---: |
| Reactor count | 6 |
| Installed generating capacity | 1,800 MW |
| Capacity with one reactor offline | 1,500 MW |
| Installed capital cost | $6,000/kW |
| Total capital investment | $10.8 billion |
| Economic operating life | 60 years |
| Capacity factor | 90% |
| Discount rate | 6% |
| Fuel and operating costs | $30/MWh |
| Annual generation | 14.1912 TWh |
| Simplified levelized generation cost | $77.09/MWh (7.71 cents/kWh) |

The capital recovery factor (CRF) and simplified levelized cost of electricity (LCOE) are calculated as follows:

```text
CRF = r / [1 - (1 + r)^(-n)]
Annual generation = Capacity (MW) × 8,760 × Capacity factor
LCOE = Capital investment × CRF / Annual generation + Operating cost per MWh
```

Here, `r` is the discount rate and `n` is the economic operating life in years.

These assumptions are illustrative, not vendor quotations. The calculation excludes separately modeled construction-period financing, taxes, decommissioning, network upgrades and reserve costs. The assumed capital cost may be optimistic for first-of-a-kind SMRs. The 1,800 MW configuration also does not guarantee continuous delivery of 1,500 MW under all contingencies.

The proper economic comparison is not nuclear generation cost versus transmission construction cost alone. Transmission infrastructure does not generate electricity.

```text
Centralized system cost = Generation + Transmission + Losses + Reserves
Distributed system cost = Local generation + Network + Losses + Reserves
```

Both alternatives should be evaluated over a common study period with equivalent reliability requirements, consistent financing assumptions and sensitivity analyses.

## 5. Potential regional benefits and limitations

Potential benefits include:

- Preservation of agricultural land through potentially reduced transmission rights-of-way.
- Lower transmission losses where generation is located near demand.
- Permanent technical employment and local economic development.
- Reduced dependence on imported electrical power.
- Potential industrial utilization of reactor waste heat.
- Incremental capacity expansion as electrical demand materializes.

Limitations include reactor licensing, uncertain first-of-a-kind costs, fuel availability, cooling and water requirements, spent fuel management, physical security and limited commercial manufacturing experience. Local generation can also create new transmission requirements when generation exceeds local demand.

## 6. Proposed phased evaluation

| Period | Proposed activity |
| --- | --- |
| 2027–2028 | Independent feasibility study and regional power-flow analysis |
| 2028–2030 | Technology selection, licensing preparation and commercial agreements |
| 2030–2035 | Potential initial SMR installations, subject to readiness and approvals |
| 2035–2045 | Expansion based on demonstrated economics and reliability |
| Beyond 2045 | Continued evaluation of distributed generation opportunities |

This is a proposed study and deployment scenario, not a confirmed commercial schedule. Near-term reliability requirements may necessitate transmission construction before SMRs become available.

## 7. Organizations and technical resources

| Organization | Potential role |
| --- | --- |
| [PJM Interconnection](https://www.pjm.com/) | Regional planning, power-flow and contingency analysis |
| [Ohio Power Siting Board](https://opsb.ohio.gov/) | Infrastructure siting and certification |
| [Public Utilities Commission of Ohio](https://puco.ohio.gov/) | Utility regulation and cost recovery |
| [Ohio Consumers' Counsel](https://www.occ.ohio.gov/) | Residential ratepayer interests |
| [AES Ohio](https://www.aes-ohio.com/) | Local utility planning and load forecasts |
| [Idaho National Laboratory](https://inl.gov/) | Advanced nuclear and microgrid research |
| [U.S. Department of Energy — Office of Nuclear Energy](https://www.energy.gov/ne/office-nuclear-energy) | Reactor development and commercialization |
| [U.S. Nuclear Regulatory Commission](https://www.nrc.gov/) | Nuclear reactor licensing and safety |
| [The Ohio State University](https://www.osu.edu/) | Potential independent engineering and economic research |

These links are institutional starting points rather than citations establishing specific project milestones.

## 8. Proposed question for PJM and Ohio regulators

> Has PJM conducted a comprehensive technical, economic and national security evaluation of distributed small modular nuclear generating facilities as an alternative, either in whole or in part, to the proposed expansion of extra-high-voltage transmission infrastructure across western and central Ohio?
>
> Such an evaluation should consider total lifecycle costs, preservation of agricultural land, projected reactor commercialization schedules, transmission losses, regional islanding capability and resilience against natural disasters and deliberate disruption of the national electrical grid.

## Conclusion

Distributed modular nuclear generation warrants consideration as a long-term component of western Ohio's electrical infrastructure strategy. Its potential to reduce transmission requirements and improve regional resilience should be evaluated through rigorous power-flow modeling, contingency analysis, lifecycle cost comparisons and credible reactor deployment schedules.

The objective is not to oppose necessary transmission development, but to determine whether some investments can be deferred, downsized or avoided while maintaining equivalent or improved electrical reliability.

Infrastructure decisions made today may shape Ohio's electrical system for the next half-century. A comprehensive alternatives analysis would help ensure that emerging generation technologies receive appropriate consideration before long-lived infrastructure commitments are made.

---

*Technical discussion paper. Numerical examples are illustrative and do not constitute a completed engineering feasibility study. Project-specific facts and regulatory milestones require verification before use in formal proceedings.*
