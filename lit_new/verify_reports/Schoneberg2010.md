# Schoneberg2010 (Schoneberg2010AnNetworks) - verification

## 1. Sentences
- L19 "\textcite{Schoneberg2010AnNetworks} examine the concept of delivery profiles, which define the delivery frequency at a fixed rate."
  VERIFIED (thin). Abstract: delivery profiles "provide a fixed delivery frequency for each supplier"; p.215 "define fixed delivery frequencies for each supplier". The sentence leaves out that they propose a MIP that selects one profile per supplier in an area-forwarding (pre leg / main leg / full load) inbound network under tariff rebate levels. That is optional: e.g. "...at a fixed rate, and select them per supplier with a \ac{MILP}". Not required.
- L21 "In all of them, transport capacity is a volume, a weight or a number of units": consistent with the paper (p.221: "weight, volume or load metres"). OK.

## 2. Table 1 row (L77)
| Cell | Current -> Proposed | Evidence |
|---|---|---|
| Supply chain | MS OK | Suppliers -> consolidation centre (cross-dock) -> one unloader (Sect. 2) |
| Level | T OK | Profile fixed by contract; horizon "about three month" (p.219); change frequency 3 months (p.230). (The model also assigns daily orders to vehicles, so T|O could be argued, but the decision it outputs is tactical.) |
| Multi-period | X OK | t in T working days; 15-80 periods (Table 1) |
| Mode | FTL\|LTL OK | Pre/main-leg rebate-level tariffs for "half-filled vehicles" plus "full load" flat fee per vehicle (p.217) |
| Transport capacity | V -> **V\|W** | Capacity is set implicitly by rebate levels on resources "such as weight, volume or load metres" (p.221). Main-leg levels are "around 100 kg per level", and full-load levels are "in terms of weight or in terms of volume" (p.229) |
| Transport cost | X OK | Vehicle base and rebate-level costs in obj. (1) |
| Inventory capacity | X -> **blank** | No storage-capacity constraint. Storage enters only as a cost ("Costs for used storage slots", C^Storage, p.222), computed in preprocessing (p.226). The consolidation centre does "no warehousing" (p.216) |
| RTIs | blank OK (borderline) | Models several load-carrier types (set LC, Q_{p,lc}, a_{t,lc,v}). Each part has one fixed carrier (p.217, p.224). Returnability, empties and foldability are never mentioned, so blank matches the Grunewald/Baller convention. Use M only if the authors' load carriers are treated as RTIs |
| RTI flow | blank OK | No return/empty flow |
| Inventory costs | X OK | C^Capital (bound capital) + C^Storage (p.222, p.226) |
| Safety stocks | blank OK | Mentioned only descriptively ("only safety stocks will be left", p.218), not modelled |
| Framework | MILP OK | "mixed integer programming model" (abstract), solved with CPLEX. A decomposition plus a primal start heuristic support it. MILP is enough |

Proposed row: `MS & T & {X} & FTL|LTL & V|W & X &  &  &  & X &  & MILP`

## 3. Omissions / contradictions
- No contradiction in the text. The key omitted feature for this paper: it explicitly models load carriers (number per vehicle from parts per carrier, carrier volume/weight resource use). The authors call this "not considered in the literature" (p.233), but it has no return flow and no 3D loading.
