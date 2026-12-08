# Jamaica in the AI Race
### A build plan: compute, sites and solar-first power
**Kurtz Robinson · 17 November 2026 · All figures in US dollars**

> Live Web Edition: [ps-1876.github.io/jamaica-ai/build-plan/](https://ps-1876.github.io/jamaica-ai/build-plan/) · All Links: [ps-1876.github.io/links/](https://ps-1876.github.io/links/)

---

## 1. The bottom line

Two days ago the Prime Minister announced an MOU with unnamed investors to explore AI infrastructure in Jamaica, with no megawatts, money or terms attached. [1, 2] This report fills in what a serious version of that plan would look like.

- **Do not try to win on size.** Trinidad has signed MOUs for up to 800 MW of AI data centres on power that costs about a fifth of Jamaica's, and Guyana has a 100 MW MOU. [3, 4, 5] Jamaica's advantages are its people, its distance from Miami, and a services industry that already sells to American companies. Build compute sized to those.
- **Build in three steps.** A 2 MW National AI Core (about 720 top-end GPUs, roughly $160 million) by 2028. A 20 MW privately financed commercial campus (about 7,200 GPUs, roughly $1.6 billion) by 2030. Growth toward 60 MW only against signed customer contracts.
- **Power decides everything.** On grid power at 23.7 cents per kWh, the 20 MW campus would pay about $54 million a year for electricity. With its own solar, batteries and gas backup it pays about $36 million, and households never compete with it for supply.
- **Solar can carry about 92% of the energy.** For the 20 MW campus that takes 130 MW of panels, 416 MWh of batteries and 30 MW of gas engines as full backup, on about 640 acres. It costs about 16 cents per kWh: one cent more than running on gas alone and a third less than the grid.
- **Put the Core at** **Caymanas** **and the campus on the Clarendon plains** near Old Harbour, with a small backup node in Montego Bay.
- **The JPS** **licence** **that expires on 8 July 2027 is the biggest lever Jamaica holds.** If the new licence does not let a campus generate, move and sell its own power, nothing else in this plan works.
- **The jobs are not in the building.** A data centre employs dozens of people. The payoff is defending and upgrading a services sector that has lost about a third of its jobs in two years, and growing firms that sell AI services abroad. [6]

## 2. Where Jamaica stands

The starting position is weaker on policy and power than the announcement suggests, and stronger on timing: three decisions that shape the outcome all fall due in the next eight months.

| **Area** | **Position today** |
| --- | --- |
| **AI policy** | Task force formed August 2023; recommendations delivered September 2024; UNESCO readiness assessment finished April 2026. The national policy is still a draft, with public consultation only now starting. [7, 8] |
| **The MOU** | Cabinet approved an MOU with a group of overseas investors to explore AI infrastructure. No investors, capacity, cost or public obligations have been disclosed. [2, 9] |
| **Services jobs** | Outsourcing employment fell from about 60,000 to about 40,000 in two years on the industry's count; a government report puts it at about 50,000 in March 2026, down from 62,000. Sector spending in the economy dropped from about $1 billion to $780 million. [6, 10] |
| **The grid** | 1,040.8 MW installed against a 697 MW peak. About 70% of electricity comes from LNG and 20% from oil. Renewables were 188 MW and about 10% of generation at the end of 2024, against a target of 50% by 2030. [11, 12, 13] |
| **Power price** | Businesses pay about 23.7 cents per kWh and households 28.9 cents. Trinidad pays 5.7 cents. About 28% of the electricity Jamaica generates is lost before it is billed. [14, 5, 15] |
| **JPS** **licence** | Expires 8 July 2027. Government has said it will not renew on current terms; Cabinet approved draft terms for a new licence in March 2026, and wheeling regulations have been gazetted. [16, 17, 18] |
| **New renewables** | A tender for 300 MW of renewables with 150 MW of storage was due in August 2026 and has slipped to the fourth quarter. [19] |
| **Hurricane Melissa** | The October 2025 storm caused $12.2 billion in damage and losses, 56.7% of 2024 GDP, and destroyed the island's largest solar farm at Paradise Park in Westmoreland. [20, 21] |
| **Connectivity** | Six subsea cables land in Jamaica; most link nearby islands and several are near the end of their lives. A letter of intent signed in February 2026 would add a spur of up to 20 Tbps from the new TAM-1 cable by the third quarter of 2027. [22, 23] |
| **Neighbours** | The Dominican Republic signed NVIDIA and Google deals in a package above $600 million; Trinidad signed MOUs worth up to $5 billion; Guyana has a 100 MW MOU. [24, 3, 4] |
| **Talent** | The Amber National AI Lab at UTech took 150 people in its first cohort, and UWI launched a $5 million AI institute in May 2026. [25, 24] |

## 3. What to build, and how much equipment

The unit of AI compute is the rack. NVIDIA's current top-end rack holds 72 GPUs, draws roughly 190 to 230 kW and is liquid-cooled; Bernstein prices it at about $9.1 million. [26, 27] One megawatt of computing load is therefore five racks and 360 GPUs. A building designed for racks this dense costs $15 to $20 million per megawatt before any chips go in. [28] I use the top of that range to cover Category 5 construction.

Cooling and power conversion add to the computing load. In Jamaica's heat, with closed-loop liquid cooling and dry coolers that do not draw on the public water supply, I assume the facility uses 1.3 MW for every 1 MW of computing.

|   | **Tier 1** **National AI Core** | **Tier 2** **Commercial campus** | **Tier 3** **Regional hub** |
| --- | --- | --- | --- |
| **Target date** | 2028 | 2030 | After 2030, if contracted |
| **Computing load** | 2 MW | 20 MW | 60 MW |
| **GPU racks** | 10 | 100 | 300 |
| **GPUs** | 720 | 7,200 | 21,600 |
| **Facility** **load** **with cooling** | 2.6 MW | 26 MW | 78 MW |
| **Share of national peak demand** | 0.4% | 3.7% | 11.2% |
| **Energy used per year** | 23 GWh | 228 GWh | 683 GWh |
| **Solar farm** | 13 MW | 130 MW | 390 MW |
| **Battery storage** | 42 MWh | 416 MWh | 1,248 MWh |
| **Gas backup engines** | 3 MW | 30 MW | 90 MW |
| **Land for solar** | 64 acres | 640 acres | 1,930 acres |
| **Total capital cost** | $0.16 billion | $1.6 billion | $4.8 billion |

![How big each build is next to Jamaica's grid](./images/figure-1-grid-comparison.png)
**Figure 1. Tier 3 alone would draw more than a tenth of national peak demand and use 1.4 times the energy that every renewable plant in Jamaica produced in 2024. Sources: JPS Annual Report 2025; Canada Trade Commissioner Service; author's sizing.**

### What each tier is for

**Tier 1, the National AI Core,** gives government, UWI, UTech, the Amber lab and local start-ups compute inside Jamaica, under Jamaican law. Its work is tax and customs analytics, health and court records, and speech and language models trained on Jamaican English and Patois. If money is tight it can run on current-generation hardware at $30 to $40 million per megawatt all-in, which brings compute and building down to $60 to $80 million. [29] It should sit beside Digicel's Tier III facility at Caymanas, which already operates there. [30]

**Tier 2, the commercial campus,** sells AI inference to overseas customers. It should not break ground until an anchor tenant has signed a take-or-pay contract for at least half the capacity.

**Tier 3** is an option, not a plan. It becomes real only if Tier 2 fills.

What Jamaica should not chase is a gigawatt-class training campus. Bernstein puts a 1 GW site at about $47 billion, more than twice Jamaica's GDP, and it would need more power than the whole island uses at peak. [27]

## 4. Powering it: solar first, built for reality

### Rule one: keep it off the public grid

The national renewables tender is already late and exists to bring household bills down. A 60 MW campus fed from the grid would absorb the equivalent of that whole tender. AI power has to be additional capacity, paid for by the investors, with the grid connection used for selling surplus and for emergencies.

### Rule two: solar supplies the energy, batteries cover the night, gas is the insurance

I modelled a facility hour by hour through a year, using the 23.5% capacity factor in Wigton's winning Clarendon bid and costs from recent Jamaican projects. [31, 32, 33] Solar panels alone, however many, stall at about 45% of the energy because the sun is down for half the day. Batteries are what move the number.

![More panels alone stall near 45%; batteries are what push solar past 90%](./images/figure-2-solar-battery-share.png)
**Figure 2. Share of a constant, round-the-clock load met by solar and stored solar. Author's hourly model.**

| **Design** | **Solar size** | **Battery** | **From solar** | **From gas** | **Cost per kWh** |
| --- | --- | --- | --- | --- | --- |
| Lean | 3 × load | 6 hours | 59% | 41% | 13.7 cents |
| Balanced | 4 × load | 10 hours | 75% | 25% | 14.5 cents |
| **Solar-first** | 5 × load | 16 hours | 92% | 8% | 15.8 cents |
| Gas only | none | none | 0% | 100% | 14.7 cents |
| Grid, business tariff |   |   | about 10% renewable |   | 23.7 cents |

**My recommendation is Solar-first.** Moving from 59% to 92% solar costs about two cents per kWh. In return the campus stops caring what LNG costs: JPS's fuel charge moved from J$33.0 to J$26.9 per kWh between March and April 2026 alone. [34] It also gets a product that sells, which is AI compute that runs 92% on solar. In the model the gas engines do not start at all on 232 days of the year, and run for more than half the day on only 16.

![Where the power comes from over an average day (Solar-first design)](./images/figure-3-average-day-dispatch.png)
**Figure 3. Average day for the Solar-first design. The battery is charged from surplus solar between about 08:00 and 16:00. Author's hourly model.**

About a sixth of the solar output goes unused in this design because the battery is full. Selling that surplus to JPS at the 2024 auction price would cut the campus's cost to about 14.5 cents and give the grid cheap daytime energy. That is the bargain to strike in the new licence.

Two things move these numbers. If batteries fall from $200 to $150 per kWh installed, Solar-first drops to 14.6 cents, level with gas. If LNG is cheap, gas-only falls to about 11.7 cents and the solar premium widens to roughly four cents.

![What a kilowatt-hour costs: the grid versus a self-powered campus](./images/figure-4-kwh-cost-comparison.png)
**Figure 4. Solar-only contracts are cheap but deliver daytime energy only; the campus figures are for firm, round-the-clock supply. Sources:* *GlobalPetrolPrices**; Jamaica Gleaner; GPE; Jamaica Observer; author's model.**

### Rule three: build the solar farm to survive a Category 5

Melissa's winds of about 185 mph wrecked Paradise Park. In Montego Bay, where winds reached the same speed, rooftop systems on racking rated for 145 to 150 mph came through undamaged. [21, 35] Engineering decides the outcome, and so does not putting everything in one place. The design rules I would set:

- Fixed, low-tilt racking with through-bolted modules, engineered for at least 180 mph. No trackers.
- Split the solar across at least two parishes so one storm track cannot take all of it.
- Gas engines sized at 115% of the full load. If the solar farm is destroyed, the campus loses money on fuel but stays up.
- Spare modules and inverters stored on the island, and parametric insurance that pays on wind speed.

### Other energy ideas, in order of realism

| **Idea** | **Verdict** | **Why** |
| --- | --- | --- |
| **Wind** | Use it | Jamaica has about 102 MW of wind, and two of Wigton's three phases came through Melissa without damage. Wind often blows at night, so a 20 to 30 MW wind contract would shrink the battery the campus needs. [36, 21] |
| **Clarendon gas plant expansion** | Use it | Excelerate's 150 MW combined heat and power plant at Jamalco has room to double. That is firm backup for a Clarendon campus with no new gas infrastructure. [37, 38] |
| **Selling surplus and wheeling** | Use it | Regulations for wheeling are gazetted. Surplus sales turn wasted midday solar into revenue and into cheaper grid power. [18] |
| **Seawater cooling** | Study it | Deep cold water lies close to the north coast. Worth a feasibility study for the Montego Bay node; not a reason to choose a site. |
| **Green hydrogen** | Not yet | HDF Energy has land for a 160 MW solar, hydrogen and battery project. Storing power as hydrogen loses most of it on the round trip. Let someone else prove it first. [39] |
| **Nuclear** | Not in this plan | The Prime Minister says a decade; the professor leading the planning says adoption could be two decades away. Nothing here should wait for it. [5, 40] |

## 5. Where to put it

The mistake to avoid is treating this as one site. The racks need gas, land, transmission and fibre. The people need universities and offices. Those are different places, and they should be.

| **Location** | **For** | **Against** | **Role** |
| --- | --- | --- | --- |
| **Caymanas****, St Catherine** | Digicel's Tier III data centre already runs here. A 700-acre special economic zone broke ground in July 2025. Zone status halves corporate tax to 12.5% and removes duty and GCT on imported equipment. Close to Kingston, UWI and UTech. [30, 41, 42] | No room for a large solar farm. Low-lying land near the Rio Cobre. Kingston sits in the island's most earthquake-prone zone. | Tier 1 |
| **Clarendon plains: Old Harbour to** **Monymusk** | Old Harbour LNG terminal and JPS's 190 MW gas plant. The 150 MW Clarendon plant nearby. Wigton's 49.83 MW solar farm is planned for the Old Harbour to Monymusk line. Flat former cane land. Highway 2000 to Kingston. [37, 31] | Hot lowland. The coast is exposed to storm surge, so the campus belongs inland. Needs new fibre routes to two cable landing stations. | Tier 2 and 3 |
| **Manchester plateau** | Mandeville is more than 2,000 feet up, so the air is cooler. Wigton's wind farm is here. Mined-out bauxite land is available. [43, 44] | Water has to be pumped uphill at high cost. Farthest from the cables. Mined-out land is earmarked for farming. | Solar and wind supply |
| **Montego Bay and Trelawny** | 145 MW Bogue gas plant and LNG terminal. More than a million square feet of outsourcing space is on the market island-wide. SunTerra's 50 MW solar farm is being developed in Trelawny. [37, 45, 31] | Melissa hit the west hardest. | Backup node; AI services offices |

**My pick:** the Core at Caymanas, because the facility, the tax regime and the talent are already there. The commercial campus goes inland on the Clarendon plains, within reach of the Old Harbour gas system and beside the land the solar farm needs. Half of the solar should sit in a second parish, with Manchester or Trelawny the obvious candidates.

## 6. Connectivity and chips

**Cables.** The TAM-1 final agreement was expected this year, and I found no announcement that it has been signed. Sign it. A campus selling to US customers needs two separate fibre routes to two separate landing stations, and the investor should be required to fund the second.

**Chips.** This week the US Commerce Department issued a rule requiring export licences for AI chips sent to data centres that supply large amounts of computing to companies headquartered in China and other arms-embargoed countries, and adding licence requirements for Singapore, Malaysia, Thailand, Indonesia and Brazil. [46] Jamaica is not on that list. That is an opening to sell Jamaica as a clean, US-aligned place to run American chips close to the American market.

It also forces a choice. Huawei Cloud's AI service went live in Jamaica in May 2026. [47] A campus running US chips cannot take Chinese-headquartered tenants or owners without licences it is unlikely to get. Government should say plainly that the campus runs on the US stack, and ask NVIDIA for the kind of government-level partnership the Dominican Republic already has. [24]

## 7. What it costs and who pays

| **$ million** | **Chips and racks** | **Building** | **Solar** | **Batteries** | **Gas** | **Total** |
| --- | --- | --- | --- | --- | --- | --- |
| **Tier 1, 2 MW** | 91 | 40 | 17 | 8 | 3 | 159 |
| **Tier 2, 20 MW** | 909 | 400 | 169 | 83 | 33 | 1,594 |
| **Tier 3, 60 MW** | 2,727 | 1,200 | 507 | 250 | 99 | 4,783 |

Chips are 57% of the bill and the whole energy system is 18%. Tier 2 equals about 7% of Jamaica's GDP and Tier 3 about 22%, which is why neither can be a public project.

**Public money** belongs in Tier 1 and in the enablers: land, fibre, and transmission tie-ins. **Private money** builds Tiers 2 and 3, in exchange for three conditions: a tenth of capacity reserved at cost for Jamaican institutions, a training levy on revenue, and surplus solar sold to the grid at a fixed price.

One number should discipline every decision. Each GPU, with its share of cooling, draws about 3.6 kW. Powering it costs 86 cents an hour on the grid and 57 cents on campus power. Paying off the hardware and building over five years costs about $4.15 per GPU-hour if the racks are always busy and $5.93 if they are busy 70% of the time. Cheap power saves the Tier 2 campus about $18 million a year, but an idle rack loses far more than expensive electricity does. Signed customers matter more than anything in the energy plan.

## 8. Benefits and impacts

### Short term: the build years, 2027 to 2029

| **Benefits** | **Impacts and costs** |
| --- | --- |
| **Construction work.** SunTerra expects up to 600 construction jobs on its 50 MW solar farm. The Tier 2 solar field is 2.6 times that size, before counting the data halls. [48] | **Few permanent jobs.** The same SunTerra farm expects up to 15 permanent roles. A 20 MW data hall employs dozens of people, not thousands. [48] |
| **Compute at home.** Government and universities stop renting capacity abroad, and sensitive data stays under Jamaican law. | **Most of the money leaves.** Chips are 57% of the cost and are bought overseas. Local spending is construction, land and services. |
| **Foreign investment.** Tier 2 is a $1.6 billion commitment, about 7% of GDP, arriving while the economy is still recovering. | **Competition with reconstruction.** Contractor shortages are already delaying Melissa repairs. A large build bids for the same crews. [49] |
| **A better grid.** The island gets its first large battery fleet and cheap surplus solar at midday. | **Thin tax take.** Zone status halves corporate tax and removes duty and GCT on equipment, so direct revenue is small. [42] |
| **A skills pipeline starts.** Engineers train on real infrastructure instead of on cloud credits. | **Land.** About 640 acres for Tier 2 solar, on plains and mined-out land that farmers also want. [44] |
| **Fuel independence for the campus.** Its costs stop moving with the price of LNG. | **No rescue for call** **centres****.** The sector keeps shrinking in these years whatever is built. |

### Long term: 2030 to 2040

| **Benefits** | **Impacts and risks** |
| --- | --- |
| **Services exports move up the value chain.** The industry's own president says the model must shift from headcount to value per worker. Local compute and trained engineers are what make that possible. [50] | **Hardware ages fast.** Rack power went from about 40 kW to more than 200 kW in three generations, with 600 kW racks due in 2027. A hall built for today's racks can be obsolete in five years, so the investor should carry that risk, not the state. [26] |
| **A template for firm solar.** Up to 390 MW of solar and 1.2 GWh of batteries get built with private money, and the design can be copied by hotels, water pumping and bauxite. | **Dependence.** On one chip supplier, on US export policy, and on an anchor tenant that can leave when its contract ends. |
| **Resilient public systems.** Melissa cut power to 70% of the island. Government services hosted at the Core would stay up. [35] | **Storm exposure.** A direct hit on the campus parish remains possible, and insurance will be expensive. |
| **A regional role.** Smaller CARICOM states need compute and cannot build it. Jamaica can sell it to them. [9] | **Uneven gains.** Benefits concentrate in the Kingston corridor and among the skilled. Displaced call-centre workers gain only if the training levy is real. |
| **Lower fuel imports.** Every unit of solar the campus sells to the grid displaces imported LNG or oil. | **Gas and batteries.** The 8% gas share still emits, and batteries need replacing and recycling after about 15 years. |
| **A base of firms.** Start-ups that build on the Core can export software and services, which scale without megawatts. | **Losing the bet.** If Trinidad, Guyana or the Dominican Republic capture regional demand, Tier 2 sits half-empty. The defence is to build only against signed contracts. |

## 9. The politics, plainly

- **Publish the MOU.** It was announced at a party conference with no investors, capacity or terms. An AI campus is a twenty-year commitment of land and power. Terms that cannot be shown to the public are bad terms.
- **Stop studying.** The task force is three years old and the country still has no enacted policy, while the services sector lost a third of its jobs. Pass the policy after this consultation and move to the decisions below, which matter more than the document.
- **Use the 8 July 2027 deadline.** The new electricity licence must let large users generate their own power, move it between sites and sell the surplus on published terms. JPS will resist, because losing its best customers raises costs for everyone left. The answer is a fair wheeling charge, not a veto.
- **Do not let AI jump the queue.** If the investors' campus is fed from the 300 MW national tender, households wait longer for cheaper power so that GPUs can run. Write additionality into the licence.
- **Choose the US chip stack and say so.** Trying to keep Huawei and NVIDIA both happy will cost Jamaica the licences that the campus depends on.
- **Go to CARICOM as a seller.** Regional ministers have endorsed a shared AI framework and a regional digital infrastructure plan. [9] Jamaica should offer capacity to smaller states instead of watching each one sign its own MOU.
- **Tie the** **programme** **to recovery.** Thousands of families were still displaced a year after Melissa, and western schools are asking for solar. [9, 51] Order the campus's panels and batteries together with hardened microgrids for hospitals and schools in the west, so the AI programme visibly pays into the rebuild.
- **Do not promise jobs from the building.** Promise them from what the building makes possible, and fund the retraining that connects the two.

## 10. Roadmap

| **When** | **What happens** |
| --- | --- |
| **Now to mid-2027** | Publish the MOU and name the investors. Adopt the AI policy. Write self-generation, wheeling, surplus sales and additionality into the new electricity licence. Sign the TAM-1 agreement. Fix the Tier 1 site at Caymanas. Open talks with NVIDIA on a chip allocation. Start a year of measured solar data on the Clarendon sites. |
| **Mid-2027 to 2028** | Build Tier 1: 10 racks, 13 MW of solar, 42 MWh of batteries, 3 MW of gas. Open it to government, UWI, UTech, the Amber lab and start-ups. Assemble land and permits in Clarendon. Sign the Tier 2 anchor tenant. |
| **2028 to 2030** | Build Tier 2 in two 10 MW halls. Install 130 MW of solar across two parishes, 416 MWh of batteries and 30 MW of gas. Add a wind contract. Open the Montego Bay backup node. Begin selling surplus solar to the grid. |
| **After 2030** | Expand toward 60 MW only against signed contracts. Add firm power through the Clarendon plant expansion and more wind. Revisit nuclear only once a reactor of that class is running commercially somewhere else. |

## 11. Method and assumptions

Capital costs are planning-grade, good to within about 25%. The energy model is mine and has not been checked against measured site data.

- **Racks:** 200 kW each, 72 GPUs, $9.09 million. Building: $20 million per MW of computing load. Facility overhead: 1.3.
- **Solar:** 23.5% capacity factor, from Wigton's Clarendon award of 49.83 MW producing 102,509 MWh a year. $1.30 million per MW, which is SunTerra's $56 million for 50 MW plus 15% for storm hardening. Two hectares per MW.
- **Batteries:** $200 per kWh installed, which is Ember's $125 global benchmark plus an island premium. 88% round-trip efficiency.
- **Gas:** engines at $1.1 million per MW, sized at 115% of load, with fuel and running costs of 13 cents per kWh.
- **Finance:** 8% cost of capital; lives of 25 years for solar, 15 for batteries and 20 for gas.
- **Weather:** a synthetic year with wet-season cloud and six three-day overcast spells, scaled to the capacity factor above. A bankable design needs measured irradiance.
- **Derived figures:** national generation of about 4,800 GWh is inferred from renewables supplying 481 GWh at 10%. GDP of about $21.6 billion is inferred from Melissa's $12.2 billion being 56.7% of 2024 GDP.

## Sources

1. [Jamaica Observer, 15 Nov 2026: Gov't approves MOU for creation of AI infrastructure](https://www.jamaicaobserver.com/2026/11/15/govt-approves-mou-creation-ai-infrastructure-jamaica-says-holness/)
2. [Jamaica Gleaner, 15 Nov 2026: Jamaica to explore establishment of AI infrastructure](https://jamaica-gleaner.com/article/news/20261115/jlp-conference-jamaica-explore-establishment-ai-infrastructure-mou-signed)
3. [Caribbean AI Association: Trinidad's $5 billion AI bet](https://caribbeanaiassociation.com/blog/trinidad-ai-infrastructure-governance-2026)
4. [Caribbean AI Association: The 2026 Caribbean AI report card](https://caribbeanaiassociation.com/blog/caribbean-ai-report-card-2026)
5. [Jamaica Gleaner, 14 Jun 2026: Nuclear energy within a decade (includes regional price comparison)](https://jamaica-gleaner.com/article/news/20260614/nuclear-energy-within-decade-holness-says-renegotiated-jps-licence-alone-wont)
6. [Jamaica Gleaner, 17 Jul 2026: 20,000 outsourcing jobs lost, but AI not to blame, say experts](https://jamaica-gleaner.com/article/business/20260717/20000-outsourcing-jobs-lost-ai-not-blame-say-experts)
7. [Outsource Accelerator, 10 Jun 2026: Jamaica's AI task force is three years old, still no enacted plan](https://news.outsourceaccelerator.com/jamaicas-ai-task-force-no-plan/)
8. [Jamaica Gleaner, 18 Oct 2026: AI creating workforce and 'businesses of one'](https://jamaica-gleaner.com/article/business/20261018/ai-creating-workforce-and-businesses-one)
9. [Leo Gilling, 17 Nov 2026: Jamaica's AI Ambition: Where Is the Caribbean Partnership?](https://leogilling.substack.com/p/jamaicas-ai-ambition-where-is-the)
10. [Jamaica Observer, 24 Jul 2026: BPO's US$220-m slide](https://www.jamaicaobserver.com/2026/07/24/bpos-us220-m-slide/)
11. [JPS Annual Report 2025](https://cdn.jamstockex.com/pd/2026/05/JPS-ar-2025-WEB-2.pdf)
12. [Jamaica Observer, 25 Mar 2026: JPS advises customers of higher fuel charges](https://www.jamaicaobserver.com/2026/03/25/jps-advises-customers-higher-fuel-charges-oil-prices-spike-due-middle-east-war/)
13. [Government of Canada Trade Commissioner Service: Energy market in Jamaica](https://www.tradecommissioner.gc.ca/en/market-industry-info/search-country-region/country/canada-jamaica-export/energy-market.html)
14. [GlobalPetrolPrices: Jamaica electricity prices](https://www.globalpetrolprices.com/Jamaica/)
15. [Jamaica Observer, 2 Jul 2025: System shock](https://www.jamaicaobserver.com/2025/07/02/system-shock)
16. [Office of the Prime Minister: Government serves formal notice to JPS](https://opm.gov.jm/?p=19167)
17. [Jamaica Gleaner, 4 Mar 2026: Cabinet approves draft terms for modernised electricity licence](https://jamaica-gleaner.com/article/news/20260304/cabinet-approves-draft-terms-modernised-electricity-licence)
18. [Jamaica Information Service, 6 May 2026: Final preparations under way to implement power wheeling](https://jis.gov.jm/final-preparations-under-way-to-implement-power-wheeling/)
19. [Jamaica Gleaner, 7 Oct 2026: Jamaica to launch 300MW renewable-energy auction before year end](https://jamaica-gleaner.com/article/business/20261007/jamaica-launch-300mw-renewable-energy-auction-year-end)
20. [Jamaica Observer, 4 Mar 2026: Melissa cost climbs to $1.95T, equivalent to 56.7 per cent of GDP](https://www.jamaicaobserver.com/2026/03/04/melissa-cost-climbs-1-95t-equivalent-56-7-per-cent-gdp)
21. [Jamaica Observer, 18 Nov 2025: Hurricane Melissa impacts renewable energy players](https://www.jamaicaobserver.com/2025/11/18/hurricane-melissa-impacts-renewable-energy-players/)
22. [IDCNova, 5 Feb 2026: Jamaica pursues strategic link to TAM-1 subsea cable](https://www.idcnova.com/html/1/59/153/5141.html)
23. [New Energy Events: Jamaica moves to join TAM-1 subsea cable network](https://newenergyevents.com/jamaica-moves-to-join-tam-1-subsea-cable-network-to-strengthen-digital-infrastructure/)
24. [Carver Water Technologies: The Caribbean's data center opportunity](https://carverwatertech.com/post/the-caribbeans-data-center-opportunity)
25. [Jamaica Observer, 5 Aug 2026: Amber AI Lab to build Jamaica's first cultural AI model](https://www.jamaicaobserver.com/2026/08/05/amber-ai-lab-build-jamaicas-first-cultural-ai-model/)
26. [ModulEdge: What the Nvidia Vera Rubin era means for data center providers](https://www.moduledge.com/blog/nvidia-vera-rubin)
27. [Futu News on Bernstein research: Breaking down NVIDIA's Vera Rubin rack](https://q.futunn.com/feed/116719391540004?futusource=news_topic_page&lang=en-us)
28. [Inside Deep Tech: The State of Data Centers 2026](https://www.insidedeeptech.com/the-state-of-data-centers-2026/)
29. [Gain: AI data center cost per MW, budgeting a 2026 GPU buildout](https://gainam.com/insights/ai-data-center-cost-per-mw)
30. [Data Center Map: Digicel Caymanas Data Centre](https://www.datacentermap.com/jamaica/kingstonjm/digicel-caymanas-data-centre/)
31. [Generation Procurement Entity: 100 MW Request for Proposals, Report of Award (Nov 2024)](https://gpe.gov.jm/wp-content/uploads/2024/11/100-MW-Request-for-Proposals-Report-of-Award.pdf)
32. [Our Today, 5 Mar 2026: Jamaica to issue renewable energy, storage call this month](https://our.today/jamaica-to-issue-renewable-energy-storage-call-this-month/)
33. [Ember: How cheap is battery storage?](https://ember-energy.org/latest-insights/how-cheap-is-battery-storage/)
34. [JPS: business billing, monthly fuel rate history](https://www.jpsco.com/jps-business/payment-billing)
35. [Microgrid Knowledge: Solar-plus-storage a 'game changer' for Jamaica residents during Hurricane Melissa](https://www.microgridknowledge.com/microgrids/remote/article/55327961/solar-plus-storage-a-game-changer-for-jamaica-residents-during-hurricane-melissa-sparked-outages)
36. [Jamaica Observer, 29 Jul 2026: Jamaica needs a true energy partnership, Part 1](https://www.jamaicaobserver.com/2026/07/29/jamaica-needs-true-energy-partnership-part-1/)
37. [Offshore Energy: US LNG player brings Jamaican assets into its fold](https://www.offshore-energy.biz/?p=768947)
38. [LNG Industry: Excelerate Energy acquires Jamaica downstream LNG from New Fortress Energy](https://www.lngindustry.com/liquid-natural-gas/28032025/excelerate-energy-acquires-jamaica-downstream-lng-from-new-fortress-energy)
39. [Jamaica Gleaner, 22 Jul 2026: French energy firm secures Jamaica land for solar and hydrogen project](https://jamaica-gleaner.com/article/business/20260722/french-energy-firm-secures-jamaica-land-utility-scale-solar-and-hydrogen)
40. [Jamaica Gleaner, 1 Feb 2026: Jamaica's nuclear prototypes within six years amid wider two-decade time horizon](https://jamaica-gleaner.com/article/business/20260201/jamaicas-nuclear-prototypes-within-six-years-amid-wider-two-decade-time)
41. [Office of the Prime Minister: PM breaks ground for Caymanas Special Economic Zone](https://opm.gov.jm/?p=19334)
42. [Ministry of Industry, Investment and Commerce: JSEZA takes potential investors on site tours](https://www.miic.gov.jm/?p=5617)
43. [Jamaica Observer, 6 Dec 2022: Solar power to remedy Mandeville water issues](https://www.jamaicaobserver.com/2022/12/06/solar-power-to-remedy-mandeville-water-issues-says-samuda/)
44. [Jamaica Information Service: Minister says mined-out lands will be returned to production](https://jis.gov.jm/minister-says-mined-lands-will-returned-production/)
45. [Jamaica Gleaner, 1 Nov 2026: BPO workers and founders must pivot as sector contracts, says BOJ governor](https://jamaica-gleaner.com/article/business/20261101/bpo-workers-and-founders-must-pivot-sector-contracts-says-boj-governor)
46. [Quartz, 16 Nov 2026: U.S. is closing AI chip cloud loophole with five-country licence rule](https://qz.com/us-ai-chip-reexport-licenses-five-countries-111626)
47. [StarApple AI: AI infrastructure has arrived in the Caribbean](https://starappleai.org/blog-caribbean-ai-infrastructure-skills-gap-2026.html)
48. [Jamaica Observer, 7 Dec 2025: New solar park coming, will be largest](https://www.jamaicaobserver.com/value-added-section/2025/12/07/new-solar-park-coming-will-largest)
49. [Caribbean National Weekly: One year after Melissa, Jamaica still struggles to rebuild](https://www.caribbeannationalweekly.com/posts/one-year-after-melissa-jamaica-still-struggles-to-rebuild)
50. [Jamaica Observer, 13 Oct 2026: BPO leaders bullish despite decline in employment numbers](https://www.jamaicaobserver.com/2026/10/13/bpo-leaders-bullish-despite-decline-employment-numbers/)
51. [Jamaica Gleaner, 28 Sep 2026: Western schools looking towards solar installations post-Melissa](https://jamaica-gleaner.com/article/news/20260928/powering-again-western-schools-looking-towards-solar-installations-post)
