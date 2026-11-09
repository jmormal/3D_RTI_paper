# Zotero search results (3D-SCPTOP / RTI paper)

Fuente: copia de solo lectura de `~/Zotero/zotero.sqlite` (2026-11-09). 392 ítems activos (no papelera, sin adjuntos/notas). No se ha modificado Zotero, references.bib ni ningún .tex.

## Collection overview

| Collection | Parent | Items | Relevancia para este paper |
|---|---|---|---|
| Tesis | – | 234 | contenedor raíz de la tesis |
| RTIs | Tesis | 49 | **alta**: núcleo RTI (contiene Guzmán, Andrés & Poler 2026, Soysal 2016/2023, Glock & Kim, Iassinovskaia…) |
| AMLs | Tesis | 4 | baja (AMPL, Pyomo, JuMP, Clautiaux & Ljubić 2025) |
| Methodologies | Tesis | 1 | baja (Tranfield 2003, SLR) |
| LR | Tesis | 0 | – |
| LRInitial / LRAbstractAndTitle / LRFullPaper / savedrecs / Reviews / TopicButNotRelevant / Eliiminated (bajo LR/Old) | – | 318 / 172 / 176 / 268 / 5 / 13 / 115 | cribado de la revisión sistemática de RTI (State-of-the-art RTI); media |
| Final Scopus+WOS, abstractAndTitleScreening, abstractAndTitleStrict, FullTextInclusion, scopus, wos, merged, CouldBeInteresting (2026 SLR) | – | 211 / 211 / 145 / 96 / 150 / 322 / 9 / 1 | cribado 2026 de la revisión RTI/embalaje reutilizable; **media-alta** (FullTextInclusion = RTI con texto completo) |
| newlr (+ reviewed 6, reviewing 8, extra 6) | – | 227 | revisión RTI más reciente; media-alta |
| wos (36/40), savedrecs (1), scopus_export_Jun/Jul 2026 | – | 50 / 384 / 218 / 163 / 123 | exportaciones brutas de búsquedas |
| SND, CambridgeCore_Citation | – | 3 / 1 | baja (aproximaciones de distancia, Daganzo/Beardwood) |
| pdfs | – | 2 | Díaz-Madroñero 2017 (ya citado), Morashti 2022 |
| Untitled, test, LastLR, Snowball, snowball, excluded, reviews, SCOPUS, WOS, Old, Eliminated | – | 0 | vacías |

**Observación:** la biblioteca de Zotero está casi exclusivamente dedicada a RTI / embalaje reutilizable / economía circular. No hay colecciones ni ítems sobre carga de contenedores 3D, bin packing o transporte de aprovisionamiento más allá de lo ya citado (solo 6 de las 75 entradas de references.bib + method.bib están en Zotero). Las búsquedas por 'bin packing', 'container loading', '3D', 'branch and price', 'column generation', 'procurement', 'inbound' solo devuelven los ítems 2575, 2287 y Díaz-Madroñero 2017 (citado).

La bib de la revisión State-of-the-art RTI (12 entradas) solo aporta, fuera de lo ya citado, Mahmoudi & Parviziomran 2020 (incluido abajo), Becerra et al. 2021, Cantini et al. 2025 y Ronzoni et al. 2022 (estos tres de solapamiento bajo: inventario verde / perecederos / catering; no incluidos).

## Candidatos (no citados todavía)

Criterio de exclusión de 'ya citado': DOI o título normalizado presente en references.bib / method.bib. Solapamiento = grado en que el trabajo se acerca a la contribución del paper (MILP operativo proveedor-planta + carga 3D FTL + RTI en bucle cerrado + branch and price).

| # | Autores | Año | Título | Revista | DOI | PDF | Solapamiento | Clave BibTeX |
|---|---|---|---|---|---|---|---|---|
| 1 | Guzmán, E.; Andrés, B.; Poler, R. | 2026 | Hybrid MILP-deep reinforcement learning approach for reusable container flows in the automotive industry | International Journal of Production Economics | 10.1016/j.ijpe.2026.109927 | `papers/rti/Guzman2026.pdf` | **ALTO-MEDIO** | `Guzman2026HybridMILPDRL` |
| 2 | Zhang, K.; Wang, S.; Zhou, B. | 2026 | A branch-price-and-cut algorithm for sustainable milk-run vehicle scheduling problem with cross-dimensional integration | Computers and Operations Research | 10.1016/j.cor.2025.107361 | `papers/branch_and_price/Zhang2026.pdf` | **ALTO** | `Zhang2026BranchPriceCutMilkRun` |
| 3 | Chen, D.; Chu, F.; Wang, S.; Wu, P.; Fang, Y. | 2025 | Integrated Production-Transportation Planning for Supply Chain With Perishable Food and Shared Returnable Transport Items | IEEE Transactions on Intelligent Transportation Systems | 10.1109/TITS.2025.3617220 | `papers/rti/Chen2025.pdf` | **ALTO-MEDIO** | `Chen2025IntegratedProductionTransportationRTI` |
| 4 | Chen, D.; Chu, F.; Liu, M.; Huang, Y. | 2025 | A distribution-free-based approach for stochastic food closed-loop supply chain | International Journal of Production Research | 10.1080/00207543.2024.2406994 | `papers/rti/Chen2025_b.pdf` | **MEDIO** | `Chen2025DistributionFreeFoodCLSC` |
| 5 | Schoepf, V; Strauss, AK; Fleischmann, M | 2026 | Benefits of vendor-managed inventory for the reverse logistics operations of returnable transport items | TRANSPORTATION RESEARCH PART E-LOGISTICS AND TRANSPORTATION REVIEW | 10.1016/j.tre.2025.104439 | `papers/rti/Schoepf2026.pdf` | **MEDIO** | `Schoepf2026VMIReverseLogisticsRTI` |
| 6 | García-Arca, J; Vazquez-Noguerol, M; Ponte, B; Prado-Prado, JC | 2026 | Integrating returnable and disposable packaging to balance efficiency, resilience, and sustainability in automotive supply chains | INTERNATIONAL JOURNAL OF PRODUCTION ECONOMICS | 10.1016/j.ijpe.2026.110149 | `papers/rti/GarciaArca2026.pdf` | **MEDIO** | `GarciaArca2026ReturnableDisposableAutomotive` |
| 7 | Lakhmi, N.; Sahin, E.; Dallery, Y. | 2022 | Modelling the Returnable Transport Items (RTI) Short-Term Planning Problem | Sustainability (Switzerland) | 10.3390/su142416796 | `papers/rti/Lakhmi2022.pdf` | **MEDIO** | `Lakhmi2022RTIShortTermPlanning` |
| 8 | Yavrucu, E.; Soysal, M.; Sel, Ç.; Çimen, M.; Hamzadayı, A. | 2025 | Modeling a closed-loop inventory routing problem for returnable transport items under horizontal logistics collaborations and dynamic demand structure | Transportation Letters | 10.1080/19427867.2024.2360812 | `papers/rti/Yavrucu2025.pdf` | **MEDIO** | `Yavrucu2025ClosedLoopIRPRTICollaboration` |
| 9 | Londoño, J.C.; Bastidas, J.J.B.; Miranda González, P.; Escobar, J.W. | 2023 | Inventory routing problem with backhaul considering returnable transport items collection | International Journal of Industrial Engineering Computations | 10.5267/j.ijiec.2023.6.001 | `papers/rti/Londono2023.pdf` | **MEDIO** | `Londono2023IRPBackhaulRTI` |
| 10 | Achamrah, F.E.; Riane, F.; Sahin, E.; Limbourg, S. | 2022 | An Artificial-Immune-System-Based Algorithm Enhanced with Deep Reinforcement Learning for Solving Returnable Transport Item Problems | Sustainability (Switzerland) | 10.3390/su14105805 | `papers/rti/Achamrah2022.pdf` | **MEDIO** | `Achamrah2022ImmuneDRLRTI` |
| 11 | Iassinovskaia, G.; Limbourg, S.; Riane, F. | 2017 | The inventory-routing problem of returnable transport items with time windows and simultaneous pickup and delivery in closed-loop supply chains | International Journal of Production Economics | 10.1016/j.ijpe.2016.06.024 | `papers/rti/Iassinovskaia2017.pdf` | **MEDIO** | `Iassinovskaia2017IRPRTITimeWindows` |
| 12 | Soysal, M. | 2016 | Closed-loop Inventory Routing Problem for returnable transport items | Transportation Research Part D: Transport and Environment | 10.1016/j.trd.2016.07.001 | `papers/rti/Soysal2016.pdf` | **MEDIO** | `Soysal2016ClosedLoopIRPRTI` |
| 13 | Zhang, Qinhong; Segerstedt, Anders; Tsao, Yu-Chung; Liu, Biyu | 2015 | Returnable packaging management in automotive parts logistics: Dedicated mode and shared mode | International Journal of Production Economics | 10.1016/j.ijpe.2015.07.002 | `papers/rti/Zhang2015.pdf` | **MEDIO** | `Zhang2015ReturnablePackagingAutomotive` |
| 14 | Park, S.; Kim, D.S. | 2015 | Container fleet-sizing for part transportation and storage in a two-level supply chain | Journal of the Operational Research Society | 10.1057/jors.2014.111 | `papers/rti/Park2015.pdf` | **MEDIO-BAJO** | `Park2015ContainerFleetSizing` |
| 15 | Hu, XL; Dai, Y; Yang, F; Ma, ZJ | 2026 | A stochastic location-inventory problem in multi-period closed-loop leased pallet pooling systems with palletized transport | EUROPEAN JOURNAL OF OPERATIONAL RESEARCH | 10.1016/j.ejor.2025.09.029 | `papers/rti/Hu2026.pdf` | **BAJO** | `Hu2026LeasedPalletPooling` |
| 16 | Sarmadi, K; Amiri-Aref, M; Dong, JX | 2026 | Multimodal distribution network design problem for returnable transport items with uncertainty | ANNALS OF OPERATIONS RESEARCH | 10.1007/s10479-026-07035-x | `papers/rti/Sarmadi2026.pdf` | **BAJO** | `Sarmadi2026MultimodalRTINetworkDesign` |
| 17 | Guo, M.; Chan, H.K.; Tang, O.; Kong, X.T.R.; Thadani, D.R. | 2026 | Purchase or accept sharing? Incentivising-sharing-enabled placement strategy on a reusable transport item rental platform | European Journal of Operational Research | 10.1016/j.ejor.2026.02.022 | `papers/rti/Guo2026.pdf` | **BAJO** | `Guo2026PurchaseAcceptSharingRTI` |
| 18 | Guo, M.; Kong, X.T.R.; Chan, H.K.; Thadani, D.R. | 2023 | Integrated inventory control and scheduling decision framework for packaging and products on a reusable transport item sharing platform | International Journal of Production Research | 10.1080/00207543.2023.2187243 | `papers/rti/Guo2023.pdf` | **BAJO** | `Guo2023InventorySchedulingRTISharing` |
| 19 | Kim, T.; Schoenherr, T.; Zanoni, S. | 2024 | A deposit-refund system for managing the economical circulation of returnable transport items | Applied Mathematical Modelling | 10.1016/j.apm.2024.05.038 | `papers/rti/Kim2024.pdf` | **BAJO** | `Kim2024DepositRefundRTI` |
| 20 | Mahmoudi, Monirehalsadat; Parviziomran, Irandokht | 2020 | Reusable packaging in supply chains: A review of environmental and economic impacts, logistics system designs, and operations management | International Journal of Production Economics | 10.1016/j.ijpe.2020.107730 | `papers/rti/Mahmoudi2020.pdf` | **BAJO** | `Mahmoudi2020ReusablePackagingReview` |
| 21 | Li, RY; He, M; He, HY; Deng, QY | 2022 | Heuristic column generation for designing an express circular packaging distribution network | OPERATIONAL RESEARCH | 10.1007/s12351-020-00570-w | `papers/branch_and_price/Li2022.pdf` | **BAJO** | `Li2022HeuristicCGCircularPackaging` |
| 22 | Clautiaux, François; Ljubić, Ivana | 2025 | Last fifty years of integer linear programming: A focus on recent practical advances | European Journal of Operational Research | 10.1016/j.ejor.2024.11.018 | `papers/branch_and_price/Clautiaux2025.pdf` | **BAJO** | `Clautiaux2025LastFiftyYearsILP` |

## Notas de relevancia (en español)

1. **Guzmán et al. (2026)** — solapamiento **ALTO-MEDIO**. Guzmán, Andrés y Poler (grupo CIGIP-UPV) modelan con un MILP operativo la planificación de producción (secuenciación con cambios de molde), inventario de piezas y de contenedores retornables/desechables y transbordos para un proveedor de segundo nivel en la cadena JIT de automoción; un agente DRL fija el inventario inicial de RTI vacíos en cada ciclo. Solapa en el contexto (automoción, proveedor-planta, RTI en bucle cerrado, MILP operativo), pero no modela carga 3D ni camiones completos ni usa branch and price; es la referencia propia del grupo a citar en la subsección de RTI.
2. **Zhang et al. (2026)** — solapamiento **ALTO**. Problema de programación de vehículos milk-run multiperiodo con gestión de RTI y decisiones de cantidades, estocástico por escenarios, resuelto con branch-price-and-cut (pseudo-dominancia, combinación y refinamiento de columnas). Es el trabajo más cercano en método: descomposición con columnas de transporte y RTI; difiere en que usa milk-run/rutas en lugar de FTL directo y no tiene restricciones de carga 3D. Conviene citarlo tanto en RTI como al justificar el branch and price.
3. **Chen et al. (2025)** — solapamiento **ALTO-MEDIO**. Planificación integrada producción-transporte-inventario multiperiodo en una cadena alimentaria en bucle cerrado con RTI compartidos entre fabricantes; MILP más heurística de dos fases. Muy parecido en la integración de decisiones de transporte, inventario y RTI a nivel operativo/táctico, pero la capacidad del vehículo es agregada (sin 3D) y no hay descomposición exacta.
4. **Chen et al. (2025)** — solapamiento **MEDIO**. Diseño de una cadena alimentaria en bucle cerrado con RTI, perecibilidad, localización de instalaciones y demanda incierta: modelo de programación con restricciones probabilísticas linealizado por método distribution-free y SAA, resuelto con una relajación lagrangiana mejorada. IMPORTANTE: coincide exactamente con el párrafo sin cita comentado en sec_litreview.tex (subsección RTI); es la referencia que falta para restaurarlo. Solapamiento medio: nivel estratégico (diseño de red), no operativo ni con carga 3D.
5. **Schoepf et al. (2026)** — solapamiento **MEDIO**. Variante del production routing problem con logística inversa de RTI; estudia los beneficios de VMI frente a no-VMI con un programa estocástico en dos etapas resuelto con SAA y cotas por relajación. Relevante para la discusión de estrategias de gestión de RTI (quién controla los vacíos); no incluye carga 3D. (Existe también la versión preprint SSRN 2024, ítem duplicado en Zotero, doi 10.2139/ssrn.4938959.)
6. **García-Arca et al. (2026)** — solapamiento **MEDIO**. Simulación, basada en un caso real de una gran planta de ensamblaje de automoción europea, de un sistema híbrido de embalaje retornable con embalaje desechable como contingencia cuando faltan RTI. Útil para motivar el contexto proveedor-planta en automoción y la falta de vacíos; enfoque de simulación, no de optimización ni de carga.
7. **Lakhmi et al. (2022)** — solapamiento **MEDIO**. Planificación a corto plazo de flujos inversos de RTI vacíos (rutas de camión de cliente a proveedor con frecuencias) con flota heterogénea de RTI de automoción, comparando RTI en pool y dedicados. Muy próximo en el contexto (camiones completos, automoción, retorno de vacíos), pero solo trata el flujo inverso y sin carga 3D.
8. **Yavrucu et al. (2025)** — solapamiento **MEDIO**. Inventory routing en bucle cerrado con múltiples proveedores, productos y periodos, recogida y limpieza de RTI y colaboración logística horizontal; MILP con horizonte rodante y heurística híbrida. Continuación de la línea de Soysal (ya citado); útil para la tabla comparativa de RTI. Sin carga 3D.
9. **Londoño et al. (2023)** — solapamiento **MEDIO**. Inventory routing con entregas y recogida de RTI como clientes de backhaul en una cadena en bucle cerrado a corto plazo; concluye que la relación entre costes de inventario de producto y de RTI determina el rendimiento. Integración inventario-transporte-RTI similar, con rutas y capacidad agregada.
10. **Achamrah et al. (2022)** — solapamiento **MEDIO**. IRP determinista multi-proveedor/multi-cliente con recogida y entrega de varios tipos de RTI y 'virtual pooling' de vacíos entre proveedores; algoritmo inmune artificial con DRL. Relevante por la multiplicidad de tipos de RTI y la disponibilidad de vacíos en el proveedor.
11. **Iassinovskaia et al. (2017)** — solapamiento **MEDIO**. IRP con ventanas temporales y recogida y entrega simultánea de RTI cargados y vacíos en un bucle cerrado, con capacidades de almacenamiento de vacíos y llenos en cada socio. Referencia clásica del modelado de inventario de RTI llenos/vacíos con camión compartido.
12. **Soysal et al. (2016)** — solapamiento **MEDIO**. Closed-loop inventory routing para RTI bajo VMI, incluyendo flujos inversos y costes dependientes de la carga. Precedente directo de SOYSAL2023101504 (ya citado); útil para completar la genealogía de modelos de RTI en la tabla.
13. **Zhang et al. (2015)** — solapamiento **MEDIO**. Gestión de embalaje retornable en logística de piezas de automoción comparando modo dedicado y modo compartido (sin resumen en Zotero). Relevante para el contexto proveedor-planta en automoción y las estrategias de gestión de RTI.
14. **Park et al. (2015)** — solapamiento **MEDIO-BAJO**. Dimensionamiento analítico de la flota de contenedores reutilizables entre una planta de componentes y varias plantas de ensamblaje, sin paradas de producción por falta de contenedores. Útil para justificar el inventario de RTI y su ocupación de espacio; modelo analítico, no MILP.
15. **Hu et al. (2026)** — solapamiento **BAJO**. Problema estocástico de localización-inventario multiperiodo en sistemas de pooling de palets alquilados con transporte paletizado (SAA + progressive hedging). Nivel estratégico; útil solo como referencia reciente (EJOR 2026) sobre palets retornables.
16. **Sarmadi et al. (2026)** — solapamiento **BAJO**. Diseño estocástico de red de distribución multimodal de RTI para un proveedor de servicios de RTI (localización, reposicionamiento, envío directo/indirecto), resuelto con SAA robusto. Estratégico; referencia reciente de RTI.
17. **Guo et al. (2026)** — solapamiento **BAJO**. Marco de 'behavioural OR' para la ubicación de RTI y los incentivos financieros en una plataforma B2B de alquiler de RTI, con modelo biobjetivo. Continúa la línea de GUO2024104339 (ya citado); bajo solapamiento.
18. **Guo et al. (2023)** — solapamiento **BAJO**. Marco de machine learning y simulación-optimización para control de inventario y programación en una plataforma de compartición de RTI con centro de gestión de contenedores en dos niveles. Precursor de GUO2024104339 (ya citado).
19. **Kim et al. (2024)** — solapamiento **BAJO**. Sistema de depósito-reembolso para la circulación de RTI que maximiza el beneficio de vendedor, minorista y sistema. Enfoque analítico-económico; útil solo para el contexto de pérdidas/retornos de RTI.
20. **Mahmoudi et al. (2020)** — solapamiento **BAJO**. Revisión del embalaje reutilizable (secundario y terciario) en cadenas de suministro: impactos ambientales y económicos, diseño de sistemas logísticos y gestión de operaciones. Referencia de contexto para la introducción de la subsección RTI.
21. **Li et al. (2022)** — solapamiento **BAJO**. Red de distribución de embalaje circular de mensajería (flujos directo e inverso) optimizada con una heurística basada en relajación lagrangiana y generación de columnas. Ejemplo de generación de columnas aplicado a embalaje reutilizable; nivel de diseño de red.
22. **Clautiaux et al. (2025)** — solapamiento **BAJO**. Revisión de los avances prácticos de la programación lineal entera en los últimos cincuenta años (incluye descomposición y generación de columnas). Referencia metodológica general para la sección de método.

## Otros ítems vistos y descartados (solapamiento bajo o fuera de alcance)

Glock & Kim 2014 (Logistics Research) y 2016 (IJPE), Liu et al. 2020 (IJPE, pooling de RTI), Kumar & Kumar 2023 (IJLSM, sin PDF), Chen et al. 2026 (Omega, resiliencia CLSC alimentaria con RTI), Cárdenas-Ibáñez et al. 2026 y Lozano-Oviedo et al. 2026 (embalaje primario retornable, EPR), Bortolini 2018, Accorsi 2022/2025, Ronzoni 2022, Clement 2025, Pålsson 2016, Coelho 2020, Bradley 2023: tratan RTI/embalaje reutilizable a nivel estratégico, ambiental o de embalaje primario/e-commerce. Pueden usarse como contexto si se amplía la subsección RTI.

## BibTeX

```bibtex
@article{Guzman2026HybridMILPDRL,
  author  = {Guzmán, E. and Andrés, B. and Poler, R.},
  title   = {Hybrid MILP-deep reinforcement learning approach for reusable container flows in the automotive industry},
  journal = {International Journal of Production Economics},
  year    = {2026},
  volume  = {295},
  doi     = {10.1016/j.ijpe.2026.109927}
}

@article{Zhang2026BranchPriceCutMilkRun,
  author  = {Zhang, K. and Wang, S. and Zhou, B.},
  title   = {A branch-price-and-cut algorithm for sustainable milk-run vehicle scheduling problem with cross-dimensional integration},
  journal = {Computers and Operations Research},
  year    = {2026},
  volume  = {188},
  doi     = {10.1016/j.cor.2025.107361}
}

@article{Chen2025IntegratedProductionTransportationRTI,
  author  = {Chen, D. and Chu, F. and Wang, S. and Wu, P. and Fang, Y.},
  title   = {Integrated Production-Transportation Planning for Supply Chain With Perishable Food and Shared Returnable Transport Items},
  journal = {IEEE Transactions on Intelligent Transportation Systems},
  year    = {2025},
  volume  = {26},
  number  = {11},
  pages   = {19562--19581},
  doi     = {10.1109/TITS.2025.3617220}
}

@article{Chen2025DistributionFreeFoodCLSC,
  author  = {Chen, D. and Chu, F. and Liu, M. and Huang, Y.},
  title   = {A distribution-free-based approach for stochastic food closed-loop supply chain},
  journal = {International Journal of Production Research},
  year    = {2025},
  volume  = {63},
  number  = {7},
  pages   = {2526--2555},
  doi     = {10.1080/00207543.2024.2406994}
}

@article{Schoepf2026VMIReverseLogisticsRTI,
  author  = {Schoepf, V and Strauss, AK and Fleischmann, M},
  title   = {Benefits of vendor-managed inventory for the reverse logistics operations of returnable transport items},
  journal = {TRANSPORTATION RESEARCH PART E-LOGISTICS AND TRANSPORTATION REVIEW},
  year    = {2026},
  volume  = {205},
  doi     = {10.1016/j.tre.2025.104439}
}

@article{GarciaArca2026ReturnableDisposableAutomotive,
  author  = {García-Arca, J and Vazquez-Noguerol, M and Ponte, B and Prado-Prado, JC},
  title   = {Integrating returnable and disposable packaging to balance efficiency, resilience, and sustainability in automotive supply chains},
  journal = {INTERNATIONAL JOURNAL OF PRODUCTION ECONOMICS},
  year    = {2026},
  volume  = {301},
  doi     = {10.1016/j.ijpe.2026.110149}
}

@article{Lakhmi2022RTIShortTermPlanning,
  author  = {Lakhmi, N. and Sahin, E. and Dallery, Y.},
  title   = {Modelling the Returnable Transport Items (RTI) Short-Term Planning Problem},
  journal = {Sustainability (Switzerland)},
  year    = {2022},
  volume  = {14},
  number  = {24},
  doi     = {10.3390/su142416796}
}

@article{Yavrucu2025ClosedLoopIRPRTICollaboration,
  author  = {Yavrucu, E. and Soysal, M. and Sel, Ç. and Çimen, M. and Hamzadayı, A.},
  title   = {Modeling a closed-loop inventory routing problem for returnable transport items under horizontal logistics collaborations and dynamic demand structure},
  journal = {Transportation Letters},
  year    = {2025},
  volume  = {17},
  number  = {3},
  pages   = {470--490},
  doi     = {10.1080/19427867.2024.2360812}
}

@article{Londono2023IRPBackhaulRTI,
  author  = {Londoño, J.C. and Bastidas, J.J.B. and Miranda González, P. and Escobar, J.W.},
  title   = {Inventory routing problem with backhaul considering returnable transport items collection},
  journal = {International Journal of Industrial Engineering Computations},
  year    = {2023},
  volume  = {14},
  number  = {4},
  pages   = {837--862},
  doi     = {10.5267/j.ijiec.2023.6.001}
}

@article{Achamrah2022ImmuneDRLRTI,
  author  = {Achamrah, F.E. and Riane, F. and Sahin, E. and Limbourg, S.},
  title   = {An Artificial-Immune-System-Based Algorithm Enhanced with Deep Reinforcement Learning for Solving Returnable Transport Item Problems},
  journal = {Sustainability (Switzerland)},
  year    = {2022},
  volume  = {14},
  number  = {10},
  doi     = {10.3390/su14105805}
}

@article{Iassinovskaia2017IRPRTITimeWindows,
  author  = {Iassinovskaia, G. and Limbourg, S. and Riane, F.},
  title   = {The inventory-routing problem of returnable transport items with time windows and simultaneous pickup and delivery in closed-loop supply chains},
  journal = {International Journal of Production Economics},
  year    = {2017},
  volume  = {183},
  pages   = {570--582},
  doi     = {10.1016/j.ijpe.2016.06.024}
}

@article{Soysal2016ClosedLoopIRPRTI,
  author  = {Soysal, M.},
  title   = {Closed-loop Inventory Routing Problem for returnable transport items},
  journal = {Transportation Research Part D: Transport and Environment},
  year    = {2016},
  volume  = {48},
  pages   = {31--45},
  doi     = {10.1016/j.trd.2016.07.001}
}

@article{Zhang2015ReturnablePackagingAutomotive,
  author  = {Zhang, Qinhong and Segerstedt, Anders and Tsao, Yu-Chung and Liu, Biyu},
  title   = {Returnable packaging management in automotive parts logistics: Dedicated mode and shared mode},
  journal = {International Journal of Production Economics},
  year    = {2015},
  volume  = {168},
  pages   = {234--244},
  doi     = {10.1016/j.ijpe.2015.07.002}
}

@article{Park2015ContainerFleetSizing,
  author  = {Park, S. and Kim, D.S.},
  title   = {Container fleet-sizing for part transportation and storage in a two-level supply chain},
  journal = {Journal of the Operational Research Society},
  year    = {2015},
  volume  = {66},
  number  = {9},
  pages   = {1442--1453},
  doi     = {10.1057/jors.2014.111}
}

@article{Hu2026LeasedPalletPooling,
  author  = {Hu, XL and Dai, Y and Yang, F and Ma, ZJ},
  title   = {A stochastic location-inventory problem in multi-period closed-loop leased pallet pooling systems with palletized transport},
  journal = {EUROPEAN JOURNAL OF OPERATIONAL RESEARCH},
  year    = {2026},
  volume  = {330},
  number  = {3},
  pages   = {780--799},
  doi     = {10.1016/j.ejor.2025.09.029}
}

@article{Sarmadi2026MultimodalRTINetworkDesign,
  author  = {Sarmadi, K and Amiri-Aref, M and Dong, JX},
  title   = {Multimodal distribution network design problem for returnable transport items with uncertainty},
  journal = {ANNALS OF OPERATIONS RESEARCH},
  year    = {2026},
  doi     = {10.1007/s10479-026-07035-x}
}

@article{Guo2026PurchaseAcceptSharingRTI,
  author  = {Guo, M. and Chan, H.K. and Tang, O. and Kong, X.T.R. and Thadani, D.R.},
  title   = {Purchase or accept sharing? Incentivising-sharing-enabled placement strategy on a reusable transport item rental platform},
  journal = {European Journal of Operational Research},
  year    = {2026},
  volume  = {334},
  number  = {3},
  pages   = {810--826},
  doi     = {10.1016/j.ejor.2026.02.022}
}

@article{Guo2023InventorySchedulingRTISharing,
  author  = {Guo, M. and Kong, X.T.R. and Chan, H.K. and Thadani, D.R.},
  title   = {Integrated inventory control and scheduling decision framework for packaging and products on a reusable transport item sharing platform},
  journal = {International Journal of Production Research},
  year    = {2023},
  volume  = {61},
  number  = {13},
  pages   = {4575--4591},
  doi     = {10.1080/00207543.2023.2187243}
}

@article{Kim2024DepositRefundRTI,
  author  = {Kim, T. and Schoenherr, T. and Zanoni, S.},
  title   = {A deposit-refund system for managing the economical circulation of returnable transport items},
  journal = {Applied Mathematical Modelling},
  year    = {2024},
  volume  = {134},
  pages   = {392--416},
  doi     = {10.1016/j.apm.2024.05.038}
}

@article{Mahmoudi2020ReusablePackagingReview,
  author  = {Mahmoudi, Monirehalsadat and Parviziomran, Irandokht},
  title   = {Reusable packaging in supply chains: A review of environmental and economic impacts, logistics system designs, and operations management},
  journal = {International Journal of Production Economics},
  year    = {2020},
  volume  = {228},
  pages   = {107730},
  doi     = {10.1016/j.ijpe.2020.107730}
}

@article{Li2022HeuristicCGCircularPackaging,
  author  = {Li, RY and He, M and He, HY and Deng, QY},
  title   = {Heuristic column generation for designing an express circular packaging distribution network},
  journal = {OPERATIONAL RESEARCH},
  year    = {2022},
  volume  = {22},
  number  = {2},
  pages   = {1103--1126},
  doi     = {10.1007/s12351-020-00570-w}
}

@article{Clautiaux2025LastFiftyYearsILP,
  author  = {Clautiaux, François and Ljubić, Ivana},
  title   = {Last fifty years of integer linear programming: A focus on recent practical advances},
  journal = {European Journal of Operational Research},
  year    = {2025},
  volume  = {324},
  number  = {3},
  pages   = {707--731},
  doi     = {10.1016/j.ejor.2024.11.018}
}
```
