# Maersk: Integrator Strategy in a Year of Whiplash — Technical Supplement

*ITEC-617, Kogod School of Business, American University — Fall 2026*

*This supplement explains the industry economics, business model and technology concepts behind the case. Bracketed numbers refer to sources in the Additional Sources document. Definitions marked † are general industry knowledge, not drawn from a registered source; they are tracked as verification debt.*

---

## 1. How Container Shipping Makes (and Loses) Money

Container lines run large fixed networks: ships, containers, port calls and schedules that cost roughly the same whether a vessel sails full or half-empty.† Revenue depends on two variables, volume and freight rate. Because costs are largely fixed in the short run, small changes in the rate produce large changes in profit.

Maersk's own sensitivity tables make the point (Exhibit 3c of the Additional Sources). In February 2026, a $100 change in the average freight rate per forty-foot container (FFE) was expected to move full-year EBIT by $1.3 billion, while a change of 100,000 FFE in volume would move it by only $0.01 billion [1]. Rates, not volumes, drive the results.

Rates are set by the balance of ship capacity and cargo demand. Two forces dominated 2025–2026:

- **Overcapacity.** New vessel deliveries pushed supply ahead of demand, which Maersk blamed for falling rates in 2025 and for its cautious 2026 outlook [1, 12].
- **Disruption absorbs capacity.** When ships must take longer routes or wait outside congested ports, the same fleet carries less cargo per week, and effective supply shrinks.† In 2026, disruption in the Strait of Hormuz and severe port congestion did exactly that: peak global port waiting times reached 16.6 hours and spot rates rose 46% in one quarter [2, 3].

This is why the industry is cyclical and why a carrier's earnings can swing from loss to record profit within a year.

## 2. Key Measures

| Term | Meaning |
|---|---|
| **TEU / FFE** | Twenty-foot equivalent unit / forty-foot equivalent unit, standard measures of container capacity and volume. One FFE equals two TEU.† Maersk's 2026 vessel orders were 18,600 TEU ships [12, 3]. |
| **Spot vs. contract rates** | Spot rates are prices for immediate shipments; contract rates are agreed for a period, often a year.† A carrier's exposure to spot rates determines how quickly market moves reach its results. |
| **SCFI** | Shanghai Containerised Freight Index, a widely used index of spot rates for exports from Shanghai.† Maersk cited it for the 46% rise in Q3 2026 [3]. |
| **Utilisation** | Share of available vessel (or terminal) capacity that is used. Maersk's Ocean utilisation was 96% in each of the first three quarters of 2026 [12, 2, 3]. |
| **Bunker** | Ship fuel. Fuel surcharges (Maersk's releases refer to "BAF" and "FFF" coverage) pass part of fuel-price changes to customers [1, 3].† |
| **EBIT margin** | Earnings before interest and taxes as a share of revenue; the measure Maersk uses for segment profitability targets. |
| **Underlying EBIT** | EBIT adjusted for items management considers non-recurring; Maersk's guidance is stated on this basis [1].† |
| **Free cash flow** | Cash from operations after capital expenditure; for Maersk, swung from a guided floor of –$3.0bn in February to more than $3.0bn in November 2026 [1, 3]. |

## 3. The Integrator Business Model

A traditional container line sells port-to-port transport. Freight forwarders, trucking firms, warehouse operators and customs brokers handle the rest, so a shipper may deal with many providers for one shipment.† An **integrator** sells the whole chain.

Maersk organises this through three segments [1]:

| Segment | What it does | Economics |
|---|---|---|
| **Ocean** | Container shipping network | Asset-heavy, highly cyclical, rate-driven |
| **Logistics & Services** | Landside (inland transport, drayage, depots, customs), Forwarding (air, LCL, project cargo), Solutions (supply-chain management, e-commerce, warehousing) [6] | Lower margin than terminals, steadier, depends on customer relationships and systems |
| **Terminals** | Port terminals operated by APM Terminals | Infrastructure-like; Maersk's adjusted Terminals EBIT margin was 32.5% in Q3 2026 [3] |

**The argument for integration:** customers get one provider, one data view and fewer hand-offs; the provider earns more per customer and makes relationships harder to switch, reducing exposure to the freight cycle [5].

**The argument against:** forwarding and logistics are fragmented, competitive businesses, and a carrier competes with forwarders that are also its customers.† Integration requires large acquisitions and complex system integration, and the margins are thin. Bernstein judged the commercial risks too high [7].

**What 2026 adds:** L&S benefited from disruption by offering "landbridge" overland routes around the blocked Gulf sea lanes [2, 3]. That is integration's promise in action, but it is also growth that may fade when disruption does.

## 4. Network Design

Maersk launched a new **East-West network** in 2025 and reported more than 90% on-time arrivals on average [1]. The Loadstar attributed part of APM Terminals' 2025 growth to volumes from Gemini [6], Maersk's vessel-sharing cooperation with another carrier.<!-- VERIFY: Gemini partner identity (Hapag-Lloyd) not in registered sources (VD-005) --> Clerc credited the "flexible Ocean network" with lowering Ocean unit cost by 7% in Q1 2026 [12]. Reliability is a selling point for an integrator, because downstream services (warehousing, inland transport) depend on ships arriving when planned.

## 5. Digital Concepts in the Case

| Concept | Meaning in Maersk's context |
|---|---|
| **Platform consolidation** | Replacing many legacy and acquired systems with one platform so services can share data. Jany described this as Phase 1, complete by May 2025 [4]. |
| **Master data** | The core reference data (customers, locations, products) that every system relies on. Jany called cleaning it foundational [4]. |
| ***Happy flow* vs. *unhappy flow*** | Maersk's terms for the intended workflow versus users working around a system. Jany said 80–90% of users can end up in the unhappy flow if systems ignore real processes [4]. |
| **Human-in-the-loop GenAI** | AI drafts an output and a person approves it. Maersk's customer-service tool works this way [4]. |
| **Decision coordination** | Linking decisions across services so that, for example, a ship delay automatically informs warehouse and inland plans. Frazer argued this is the next phase of integrated logistics [5]. |

## 6. Gaps Students Should Note

The registered sources contain no competitor financials, no market-share figures, and no independent data on Maersk's technology spending or results. All quotable sources are Maersk's own releases. Students comparing Maersk with rivals that did not pursue integration should treat any such comparison as outside this package's evidence.
