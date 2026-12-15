# Maersk: Integrator Strategy in a Year of Whiplash — Technical Supplement

*ITEC-617, Kogod School of Business, American University — Fall 2026*

> **AI disclosure:** This case study was made with AI collaboration (Claude, Perplexity) and reviewed and verified by the author.

*This supplement explains the industry economics, competitive landscape and technology concepts behind the case. Bracketed numbers refer to the Bibliography in the Additional Sources document.*

---

## 1. Industry Economics and Market Size

**Size of the market.** Seaborne trade reached 12.3 billion tons in 2025, up 1.9% [17]. UNCTAD projected zero growth in total maritime trade for 2026, but 3.3% growth in containerized trade, the segment Maersk serves [17]. Measured by ships, the market is concentrated: the ten largest container lines operate about 85% of global capacity, and the top five about 65.5% [16]. MSC's 7.48 million TEU equals 21.5% of the total, implying a global fleet of roughly 35 million TEU *(calculated)*. The registered sources give no dollar size for the container shipping or logistics markets.

**Why earnings swing.** A carrier's revenue depends on the volume it carries and the freight rate, the charge it makes for carrying cargo [21]. Maersk's own sensitivity estimates show that the rate matters far more. Its estimate in February 2026: a $100 change in the freight rate per forty-foot container (FFE) would move full-year EBIT by $1.3 billion, while 100,000 FFE more or less volume would move it by only $0.01 billion [1] (Additional Sources, Section 3c).

**Supply versus demand.** Rates follow the balance of ship capacity and cargo:

- *Overcapacity.* New vessel deliveries outpaced demand in 2025; Maersk blamed lower rates on supply overcapacity [1]. The pipeline is large: the global orderbook stood at about 15.1 million TEU at the end of October 2026, almost 44% of the existing fleet, and Drewry forecasts fleet growth of 8.8% in 2027, 12.1% in 2028 and 10% in 2029 [16].
- *Disruption absorbs capacity.* Longer routes and port queues mean the same ships carry less cargo per week [16, 17]. In 2026, Strait of Hormuz traffic fell by roughly 95% in gross tonnage by early March [17], and peak global port waiting times reached 16.6 hours in Q3 [3]. Container spot rates more than doubled between January and August 2026 [17].

The two forces can reverse together. A return to Red Sea routings would raise effective capacity, because the same services would need fewer ships [16], at the same time as the orderbook described above is delivered [16]. How fast either happens is not known from the sources.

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

**Two strategies.** MSC has chosen scale in ships: its fleet is about 2.77 million TEU larger than Maersk's, and its orderbook equals 45% of its current fleet [16]. Maersk chose a different path. In June 2026, The Loadstar reported Alphaliner's view that Maersk had deliberately capped its fleet from early 2024 and that its share had fallen to about 13.7%, its lowest in some 20 years [19].[^1] Maersk is still adding ships, with about 1.80 million TEU on order against MSC's 3.38 million [16], including 34 vessels ordered in 2026 [12, 3]. But it has grown its fleet more slowly than MSC while also investing in logistics and terminals [12, 2, 3]: that combination is the integrator bet.

### Logistics and freight forwarding

Maersk's L&S business competes with the largest freight forwarders. In Armstrong & Associates' 2026 ranking, Kuehne+Nagel and DSV tied for first, followed by DHL, Sinotrans and Nippon Express [18]. Their 2025 revenue ran from $33.8 billion (Kuehne+Nagel) to $37.4 billion (DSV) [18]. DSV rose from 10th place in 2010 through acquisitions, most recently DB Schenker [18]. These figures were confirmed against the published ranking article on December 14, 2026.

**Why it matters.** Forwarders of this scale are the benchmark Maersk's L&S business is measured against, and in 2024 investment bank Bernstein called Maersk's integrator strategy flawed [7].

## 3. The Integrator Business Model

| Segment | What it does | Economics |
|---|---|---|
| **Ocean** | Container shipping network | Asset-heavy, highly cyclical, rate-driven |
| **Logistics & Services** | Landside (inland transport, depots, customs), Forwarding (air, LCL, project cargo), Solutions (supply-chain management, e-commerce, warehousing) [1, 6] | Thinner margins, rising from 4.9% in Q4 2025 to 5.8% in Q3 2026 [1, 3]; depends on customer relationships and systems |
| **Terminals** | Port terminals run by APM Terminals | Infrastructure-like; adjusted EBIT margin 32.5% in Q3 2026 [3] |

The promise is one provider, one data view and fewer hand-offs for the customer, and stickier relationships with less exposure to the freight cycle for Maersk [5].

## 4. Technology Concepts

| Concept | Meaning in this case |
|---|---|
| **Platform consolidation** | Replacing many legacy and acquired systems with one platform so services share data; Phase 1 of Maersk's transformation, complete by May 2025 [4] |
| **Master data** | Core reference data (customers, locations, products) that every system relies on; Jany, CFO at the time of the interview, called cleaning it foundational [4] |
| ***Happy flow* / *unhappy flow*** | Maersk's terms for the intended workflow versus users working around a system; Jany said 80–90% of users can end up in the unhappy flow [4] |
| **Human-in-the-loop AI** | AI drafts an output and a person approves it, as in Maersk's customer-service tool [4] |
| **Decision coordination** | Linking decisions across services so a ship delay can automatically inform warehouse and trucking plans; argued to be the next phase of integrated logistics [5] |
| **Landbridge** | Overland routes that replace a blocked sea leg; a 2026 growth driver for Maersk's Landside business [2] |
| **Port digital systems** | UNCTAD urged ports to invest in digital systems and cybersecurity as congestion grows [17] |

## 5. Glossary

| Term | Definition |
|---|---|
| **TEU / FFE** | Twenty-foot equivalent unit, the industry-standard measure of containers based on a 20-foot box [21, 22]; a forty-foot equivalent (FEU, which Maersk writes as FFE) is twice the length and capacity [21]. |
| **Freight rate** | The charge a shipping line makes for carrying freight from one place to another [21]. |
| **SCFI** | Shanghai Containerised Freight Index; the measure Maersk used for average spot freight rates, which rose 46% in Q3 2026 [3]. |
| **Utilisation** | Share of vessel or terminal capacity in use; Maersk's Ocean utilisation was 96% in Q1–Q3 2026 [12, 2, 3]. |
| **Orderbook** | Ships ordered but not yet delivered [16]. |
| **Bunker / BAF** | Bunker adjustment factor: a surcharge added to an ocean freight rate to cover changes in fuel (bunker) costs [22]. |
| **Ton-miles** | Cargo weight multiplied by distance; rises when ships take longer routes [17]. |
| **Freight forwarder** | Logistics firm such as Kuehne+Nagel, DSV or DHL, ranked by revenue, ocean TEU and air tonnage handled [18]. |
| **LCL** | Less than container load: a consignment too small to fill a container economically, so not shipped as a full container load [22]. |
| **Underlying EBIT** | The earnings measure Maersk uses for its full-year guidance [1, 3]. |
| **Free cash flow** | The cash measure in Maersk's guidance; guided at –$3.0bn or higher in February 2026 and above $3.0bn by November [1, 3]. |

[^1]: Only the opening of The Loadstar's article could be read. The fleet cap it reports (4.1–4.3 million TEU) does not match the 4.71 million TEU in the November 2026 ranking [16]; the difference is unreconciled (see Additional Sources, Section 3f).
