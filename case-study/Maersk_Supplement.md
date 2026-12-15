# Maersk: Integrator Strategy in a Year of Whiplash — Technical Supplement

*ITEC-617, Kogod School of Business, American University — Fall 2026*

*This supplement explains the industry economics, competitive landscape and technology concepts behind the case. Bracketed numbers refer to the Bibliography in the Additional Sources document. Statements marked † are general industry knowledge rather than drawn from a registered source; they are tracked as verification debt (VD-006).*

---

## 1. Industry Economics and Market Size

**Size of the market.** Seaborne trade reached 12.3 billion tons in 2025, up 1.9% [17]. UNCTAD projected zero growth in total maritime trade for 2026, but 3.3% growth in containerized trade, the segment Maersk serves [17]. Measured by ships, the market is concentrated: the ten largest container lines operate about 85% of global capacity, and the top five about 65.5% [16]. MSC's 7.48 million TEU equals 21.5% of the total, implying a global fleet of roughly 35 million TEU *(calculated)*. The registered sources give no dollar size for the container shipping or logistics markets.

**Why earnings swing.** <mark>Container lines run large networks whose costs change little whether a ship sails full or half-empty.† Revenue depends on volume and on the freight rate, and because costs are largely fixed in the short run, small rate changes produce large profit changes.</mark><sup>F15</sup> Maersk's own estimate in February 2026: a $100 change in the freight rate per forty-foot container (FFE) would move full-year EBIT by $1.3 billion, while 100,000 FFE more or less volume would move it by only $0.01 billion [1] (Additional Sources, Section 3c).

**Supply versus demand.** Rates follow the balance of ship capacity and cargo:

- *Overcapacity.* New vessel deliveries outpaced demand in 2025; Maersk blamed lower rates on supply overcapacity [1]. The pipeline is large: the global orderbook stood at about 15.1 million TEU at the end of October 2026, almost 44% of the existing fleet, and Drewry forecasts fleet growth of 8.8% in 2027, 12.1% in 2028 and 10% in 2029 [16].
- *Disruption absorbs capacity.* Longer routes and port queues mean the same ships carry less cargo per week [16, 17]. In 2026, Strait of Hormuz traffic fell by roughly 95% in gross tonnage by early March [17], and peak global port waiting times reached 16.6 hours in Q3 [3]. Container spot rates more than doubled between January and August 2026 [17].

<mark>The tension for any carrier is that the disruptions which lifted 2026 profits are temporary, while the new ships are not. If routes normalize just as deliveries peak, rates could fall sharply [16].</mark><sup>F16</sup>

## 2. Competitive Landscape

### Container carriers

| Rank | Carrier | Fleet (TEU) | Share | Orderbook (TEU) |
|---|---|---|---|---|
| 1 | MSC | 7.48m | 21.5% | ~3.38m |
| 2 | Maersk | 4.71m | 13.5% | ~1.80m |
| 3 | CMA CGM | 4.48m | 12.9% | ~1.68m |
| 4 | COSCO | 3.70m | 10.7% | ~1.87m |
| 5 | Hapag-Lloyd | 2.41m | 6.9% | not stated |

Source: Alphaliner data as of November 10, 2026, via trans.info [16]. Shares measure operated fleet capacity, not cargo carried or revenue.

**Two strategies.** MSC has chosen scale in ships: its fleet is about 2.77 million TEU larger than Maersk's, and its orderbook equals 45% of its current fleet [16]. Maersk chose a different path. <mark>According to Alphaliner, as reported by The Loadstar, Maersk deliberately capped its fleet from early 2024, and its share fell to about 13.7%, its lowest in some 20 years [19].</mark><sup>F17</sup> (That reported cap of 4.1–4.3 million TEU does not match the 4.71 million TEU in the November ranking; the difference is unreconciled.) <mark>Maersk put its capital into logistics and terminals instead, which is the integrator bet.</mark><sup>F18</sup>

### Logistics and freight forwarding

Maersk's L&S business competes with large freight forwarders that do not own ships. In Armstrong & Associates' 2026 ranking, Kuehne+Nagel and DSV tied for first, followed by DHL, Sinotrans and Nippon Express [18]. Their 2025 revenue ran from $33.8 billion (Kuehne+Nagel) to $37.4 billion (DSV) [18]. DSV rose from 10th place in 2010 through acquisitions, most recently DB Schenker [18]. <mark>These figures come from search snippets and have not been checked against the full ranking.</mark><sup>F19</sup>

**Why it matters.** <mark>Forwarders are also major buyers of ocean freight, so a carrier that competes with them in logistics risks selling ship space to its own rivals.†</mark><sup>F15</sup> Bernstein judged the commercial risk of Maersk's strategy too high [7].

## 3. The Integrator Business Model

| Segment | What it does | Economics |
|---|---|---|
| **Ocean** | Container shipping network | Asset-heavy, highly cyclical, rate-driven |
| **Logistics & Services** | Landside (inland transport, depots, customs), Forwarding (air, LCL, project cargo), Solutions (supply-chain management, e-commerce, warehousing) [1, 6] | <mark>Thinner margins (5.8% in Q3 2026) but steadier</mark><sup>F20</sup>; depends on customer relationships and systems [3] |
| **Terminals** | Port terminals run by APM Terminals | Infrastructure-like; adjusted EBIT margin 32.5% in Q3 2026 [3] |

The promise is one provider, one data view and fewer hand-offs for the customer, and stickier relationships with less exposure to the freight cycle for Maersk [5].

## 4. Technology Concepts

| Concept | Meaning in this case |
|---|---|
| **Platform consolidation** | Replacing many legacy and acquired systems with one platform so services share data; Phase 1 of Maersk's transformation, complete by May 2025 [4] |
| **Master data** | Core reference data (customers, locations, products) that every system relies on; <mark>former CFO Jany</mark><sup>F21</sup> called cleaning it foundational [4] |
| ***Happy flow* / *unhappy flow*** | Maersk's terms for the intended workflow versus users working around a system; Jany said 80–90% of users can end up in the unhappy flow [4] |
| **Human-in-the-loop AI** | AI drafts an output and a person approves it, as in Maersk's customer-service tool [4] |
| **Decision coordination** | Linking decisions across services so a ship delay can automatically inform warehouse and trucking plans; argued to be the next phase of integrated logistics [5] |
| **Landbridge** | Overland routes that replace a blocked sea leg; a 2026 growth driver for Maersk's Landside business [2] |
| **Port digital systems** | UNCTAD urged ports to invest in digital systems and cybersecurity as congestion grows [17] |

## 5. Glossary

| Term | Definition |
|---|---|
| **TEU / FFE** | <mark>Twenty-foot / forty-foot equivalent unit, standard measures of container capacity; one FFE equals two TEU.†</mark><sup>F15</sup> |
| **Spot vs. contract rate** | <mark>Price for an immediate shipment vs. a rate agreed for a period, often a year.†</mark><sup>F15</sup> |
| **SCFI** | <mark>Shanghai Containerised Freight Index, a benchmark for spot rates out of Shanghai [3].†</mark><sup>F15</sup> |
| **Utilisation** | Share of vessel or terminal capacity in use; Maersk's Ocean utilisation was 96% in Q1–Q3 2026 [12, 2, 3]. |
| **Orderbook** | Ships ordered but not yet delivered [16]. |
| **Bunker / BAF** | <mark>Ship fuel / bunker adjustment factor, a surcharge passing fuel-cost changes to customers [1].†</mark><sup>F15</sup> |
| **Ton-miles** | Cargo weight multiplied by distance; rises when ships take longer routes [17]. |
| **Freight forwarder** | <mark>Firm that arranges transport across carriers for shippers without operating the main vessels.†</mark><sup>F15</sup> |
| **LCL** | <mark>Less-than-container load: shipments that share a container [1, 6].†</mark><sup>F15</sup> |
| **Drayage** | <mark>Short-distance trucking of containers to and from ports.†</mark><sup>F15</sup> |
| **Underlying EBIT** | <mark>EBIT adjusted for items management treats as non-recurring; the basis of Maersk's guidance [1].†</mark><sup>F15</sup> |
| **Free cash flow** | <mark>Operating cash flow after capital expenditure.†</mark><sup>F15</sup> |
