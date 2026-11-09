# Scopus literature update (2024–2026) for the 3D full-truckload + RTI paper

Searched on 2026-11-09 in Scopus (UPV institutional session), Advanced search, sorted by relevance.
Bibliographic data comes from the Scopus result lists and the publisher landing pages / DOI metadata (Crossref
records deposited by the publishers); abstracts were read on the publisher pages or in the downloaded PDFs.
The summaries and overlap notes are in Spanish (the user's request); the bibliographic data and BibTeX are in English.

## 1. Guzmán & Poler article (task 1)

Query `AUTHOR-NAME(Guzman E) AND AUTHOR-NAME(Poler R)` returns **13** documents. The only one on RTIs / reusable containers is:

> Guzmán, E., Andrés, B., Poler, R. (2026). Hybrid MILP-deep reinforcement learning approach for reusable container
> flows in the automotive industry. *International Journal of Production Economics*, 295, 109927.
> doi:10.1016/j.ijpe.2026.109927 (Open access)

The other 12 hits are about production planning, scheduling, matheuristics, soft robotics, etc.; none deals with RTIs or transport loading.

## 2. Queries and hit counts

| # | Topic | Scopus query | Hits |
|---|---|---|---|
| Q0 | Guzmán & Poler | `AUTHOR-NAME(Guzman E) AND AUTHOR-NAME(Poler R)` | 13 |
| Q1 | (a) RTIs / reusable packaging with planning models | `TITLE-ABS-KEY(("returnable transport item*" OR "returnable container*" OR "reusable container*" OR "returnable packag*" OR "reusable packag*" OR "reusable transport item*" OR "returnable asset*") AND (transport* OR inventory OR routing OR planning OR loading) AND (model* OR optimi*)) AND PUBYEAR > 2023` | 47 |
| Q2 | (b) procurement/inventory + loading | `TITLE-ABS-KEY((procurement OR "inbound logistics" OR "inventory routing" OR "lot sizing" OR replenishment OR "inbound transport*") AND ("container loading" OR "3D loading" OR "three-dimensional loading" OR "bin packing" OR "loading constraint*" OR "3D packing")) AND PUBYEAR > 2023` | 8 |
| Q3 | (c) B&P / CG with loading patterns / truck loads | `TITLE-ABS-KEY(("branch and price" OR "branch-and-price" OR "column generation" OR "Dantzig-Wolfe") AND ("loading pattern*" OR "truck load*" OR "truckload*" OR "container loading" OR "bin packing" OR "3D loading" OR "three-dimensional loading" OR "loading constraint*") AND (transport* OR shipment* OR truck* OR vehicle* OR inventory OR procurement)) AND PUBYEAR > 2023` | 20 |
| Q4 | (d) volumetric vs 3D capacity | `TITLE-ABS-KEY(("volumetric capacity" OR "volume capacity" OR "volume-based capacity" OR "volumetric constraint*" OR "one-dimensional capacity" OR "aggregate capacity") AND ("3D loading" OR "three-dimensional loading" OR "container loading" OR "loading constraint*" OR "3D packing" OR "bin packing") AND (transport* OR routing OR planning OR shipment*)) AND PUBYEAR > 2023` | 2 |
| Q5 | (b/d) 3D loading inside supply-chain / inventory planning | `TITLE-ABS-KEY(("3D loading" OR "three-dimensional loading" OR "container loading" OR "3L-CVRP" OR "3D bin packing" OR "three-dimensional bin packing") AND (inventory OR procurement OR "lot sizing" OR "supply chain" OR inbound OR "production planning")) AND PUBYEAR > 2023` | 23 |
| Q6 | (a+b) RTIs + truck loading / milk run / inbound | `TITLE-ABS-KEY((returnable OR reusable OR "circulating" OR "empty container*" OR "empty packaging") AND (container* OR packag* OR crate* OR pallet* OR rack* OR bin*) AND (truckload* OR "truck loading" OR "loading constraint*" OR "bin packing" OR "container loading" OR "vehicle loading" OR "milk run" OR "milk-run" OR "inbound logistics") AND (model* OR optimi* OR algorithm*)) AND PUBYEAR > 2023` | 8 |
| Q7 | (b) procurement transport + FTL/RTI | `TITLE-ABS-KEY(("procurement transport*" OR "inbound transport*" OR "inbound logistics" OR "transport requirement planning") AND ("full truckload" OR "full-truckload" OR FTL OR "truck loading" OR "loading constraint*" OR "returnable" OR "reusable") AND (MILP OR "mixed integer" OR optimi*)) AND PUBYEAR > 2023` | 1 |
| Q8 | Scopus check of RTI papers that Q1 missed (found in the parallel Zotero search) | `DOI(10.1016/j.ijpe.2026.110149) OR DOI(10.1016/j.ejor.2025.09.029) OR DOI(10.1016/j.tre.2025.104439) OR DOI(10.1109/TITS.2025.3617220) OR DOI(10.1016/j.ijpe.2025.109518)` | 5 (all indexed) |

Notes: Q4 confirms that almost nobody compares volumetric with 3D loading capacity explicitly (only 2 hits, neither
on procurement). The closest evidence for that comparison is Hokama et al. (2026) (see below). Q1 did not return
Schoepf 2026, Hu 2026, García-Arca 2026 or Chen 2025 (TITS) even though Scopus indexes them (Q8). Their indexed
keywords probably do not match the AND-blocks, so a broader RTI query would be worth running before submission.

## 3. Selected articles

Overlap flag: how close the paper is to ours (operational procurement transport plant–supplier, closed-loop RTIs,
3D full-truckload loading, branch and price over truck loads, volumetric vs 3D comparison).
PDF paths are relative to `/home/jj/Documents/Tesis/3DFulltruckRTI/`.

| # | Article | Overlap | PDF |
|---|---|---|---|
| 1 | Guzmán, Andrés, Poler (2026) IJPE 295:109927, doi:10.1016/j.ijpe.2026.109927 | **ALTA** | `papers/rti/Guzman2026.pdf` (already saved by the Zotero agent; not overwritten) |
| 2 | Boulaouinat, Hnaien, Sahin, André, Petitti (2026) IFIP AICT (APMS), pp. 89–103, doi:10.1007/978-3-032-38602-1_7 | **ALTA** | `papers/rti/Boulaouinat2026.pdf` (downloaded) |
| 3 | Zhang, K., Wang, Zhou (2026) Comput. Oper. Res. 188:107361, doi:10.1016/j.cor.2025.107361 | **ALTA** | `papers/branch_and_price/Zhang2026.pdf` (already saved by the Zotero agent) |
| 4 | Hokama, Ferreira, Munari, Morabito, Miyazawa (2026) Comput. Ind. Eng. 211:111606, doi:10.1016/j.cie.2025.111606 | **ALTA** | `papers/procurement_transport/Hokama2026.pdf` (downloaded) |
| 5 | Chen, D., Chu, Wang, Wu, Fang (2025) IEEE T-ITS 26(11):19562–19581, doi:10.1109/TITS.2025.3617220 | **ALTA** | `papers/rti/Chen2025.pdf` (already saved by the Zotero agent) |
| 6 | Hadj Salem, Lardeux, Schepler, Wauters (2026) ICORES 2026, pp. 87–98, doi:10.5220/0014314700004055 | MEDIA | **Not downloaded**: the SciTePress "Full Text" link is an ASP.NET postback and no file arrived after one click. The paper is CC BY-NC-ND, so it can be downloaded by hand from the SciTePress page |
| 7 | Zhang, W. (2026) Engineering Computations 43(9):4298–4331, doi:10.1108/EC-12-2024-1056 | MEDIA | **Not accessible**: Emerald sends the full-text link back to the abstract page (no UPV subscription) |
| 8 | Yavrucu, Soysal, Sel, Çimen, Hamzadayı (2025) Transportation Letters 17(3):470–490, doi:10.1080/19427867.2024.2360812 | MEDIA | `papers/rti/Yavrucu2025.pdf` (already saved by the Zotero agent) |
| 9 | Schoepf, Strauss, Fleischmann (2026) Transp. Res. E 205:104439, doi:10.1016/j.tre.2025.104439 | MEDIA | `papers/rti/Schoepf2026.pdf` (already saved by the Zotero agent) |
| 10 | Giménez-Palacios, Alonso Martínez, Álvarez-Valdés Olaguíbel, Parreño Torres (2026) Comput. Oper. Res. 194:107572, doi:10.1016/j.cor.2026.107572 | MEDIA | `papers/container_loading/GimenezPalacios2026.pdf` (downloaded) |
| 11 | Xu, B., Wu, Wang, Luo, Wang, Liu, Wang (2026) Expert Syst. Appl. 326:132596, doi:10.1016/j.eswa.2026.132596 | MEDIA | `papers/branch_and_price/Xu2026.pdf` (downloaded) |
| 12 | García-Arca, Vazquez-Noguerol, Ponte, Prado-Prado (2026) IJPE 301:110149, doi:10.1016/j.ijpe.2026.110149 | MEDIA | `papers/rti/GarciaArca2026.pdf` (already saved by the Zotero agent) |
| 13 | Hu, X., Dai, Yang, Ma (2026) EJOR 330(3):780–799, doi:10.1016/j.ejor.2025.09.029 | BAJA | `papers/rti/Hu2026.pdf` (already saved by the Zotero agent) |
| 14 | Galiullina, Mutlu, Van Woensel (2025) IJPE 281:109518, doi:10.1016/j.ijpe.2025.109518 | BAJA | `papers/rti/Galiullina2025.pdf` (downloaded) |
| 15 | Sarmadi, Amiri-Aref, Dong (2026) Ann. Oper. Res. (online 29 Jan 2026), doi:10.1007/s10479-026-07035-x | BAJA | `papers/rti/Sarmadi2026.pdf` (already saved by the Zotero agent) |
| 16 | Guo, M., Chan, Tang, Kong, Thadani (2026) EJOR 334(3):810–826, doi:10.1016/j.ejor.2026.02.022 | BAJA | `papers/rti/Guo2026.pdf` (already saved by the Zotero agent) |
| 17 | Kim, Schoenherr, Zanoni (2024) Appl. Math. Model. 134:392–416, doi:10.1016/j.apm.2024.05.038 | BAJA | `papers/rti/Kim2024.pdf` (already saved by the Zotero agent) |

### Resúmenes y solapamiento

1. **Guzmán, Andrés & Poler (2026)**, *Hybrid MILP-deep reinforcement learning approach for reusable container flows in the automotive industry*, IJPE.
   Gestión de RTIs (reusable transit packaging) en una cadena JIT de automoción, desde el punto de vista de un proveedor de segundo nivel de inyección de plástico. Un MILP operativo integra secuenciación de producción con cambios de molde, inventario de piezas y de contenedores (reutilizables y desechables), transbordos y una penalización por CO2. Un agente DRL fija el inventario inicial de contenedores vacíos de cada ciclo y alimenta al MILP.
   *Solapamiento ALTO:* mismo grupo de la UPV (Poler) y la misma pregunta de fondo (planificación operativa con RTIs en lazo cerrado, MILP, automoción). Pero no modela la carga del camión ni la capacidad 3D; su foco es producción + contenedores. Hay que citarlo y marcar la diferencia (transporte de aprovisionamiento con carga 3D frente a producción con DRL).

2. **Boulaouinat et al. (2026)**, *Empty Packaging Pooling in Logistics: A MILP Formulation and Matheuristic for Tariff-Based Transport Planning*, APMS / IFIP AICT.
   Caso real de Stellantis: asignación de embalaje retornable vacío de las plantas a los proveedores a través de una red con hubs, eligiendo entre camión completo directo (FTL) y grupaje (LTL con tarifas por tramos y mínimos/máximos de factura). MILP con linealización exacta de la tarifa LTL y una matheurística en dos fases que también sirve de arranque en caliente.
   *Solapamiento ALTO:* es el flujo inverso planta→proveedor de RTIs con decisión FTL, en automoción y a nivel operativo, igual que el nuestro. La capacidad del camión es tarifaria/agregada (sin carga 3D) y no integra el inventario de material comprado.

3. **Zhang, Wang & Zhou (2026)**, *A branch-price-and-cut algorithm for sustainable milk-run vehicle scheduling problem with cross-dimensional integration*, COR.
   Programación multiperiodo de vehículos milk-run que integra recogida/entrega bidireccional, dimensión temporal y horizontal, y además gestión y cantidades de RTIs, con demanda estocástica por escenarios. Lo resuelven con branch-price-and-cut, con estrategias de combinación y refinamiento de columnas, porque las restricciones de inventario acoplan las columnas.
   *Solapamiento ALTO:* RTIs + inventario multiperiodo + descomposición branch and price, con el mismo problema de columnas acopladas por el inventario que tenemos nosotros. Diferencias: aquí la columna es una ruta milk-run (no un patrón de carga 3D) y la capacidad es de cantidad/volumen.

4. **Hokama et al. (2026)**, *The inventory routing problem with two-dimensional loading constraints*, CAIE.
   Define el 2L-IRP: inventario + rutas + empaquetado 2D (pallets, bultos frágiles) a lo largo de un horizonte, con formulación ILP, desigualdades válidas y branch-and-cut con Programación por Restricciones para la factibilidad de carga (incluida la rotación). Ignorar el inventario sube el coste hasta un 70 %, e ignorar el empaquetado vuelve infactibles más del 83 % de las soluciones.
   *Solapamiento ALTO* en el mensaje: es la evidencia más cercana a nuestra comparación de capacidad volumétrica frente a 3D dentro de una planificación de inventario-transporte. Sin RTIs, carga 2D en vez de 3D, y branch-and-cut en vez de branch and price.

5. **Chen et al. (2025)**, *Integrated Production-Transportation Planning for Supply Chain With Perishable Food and Shared Returnable Transport Items*, IEEE T-ITS.
   Planificación integrada multiperiodo de producción, transporte e inventario en una cadena alimentaria de lazo cerrado con RTIs compartidos entre fabricantes. MILP resuelto con una heurística en dos fases (TPHA), comparada con CPLEX, evolución diferencial y generación de columnas.
   *Solapamiento ALTO:* MILP operativo que integra transporte, inventario y RTIs, comparado con el solver comercial y con generación de columnas, el mismo tipo de comparación que la nuestra. No tiene carga 3D, es del sector alimentario y considera RTIs compartidos.

6. **Hadj Salem et al. (2026)**, *Row and Column Generation Approaches for a Three-Stage Industrial Packing Problem for Truck-Transport Preparation*, ICORES.
   Problema de empaquetado en tres etapas para un gran distribuidor: cajas → pallets → pilas → camión, con restricciones prácticas y balance de carga. MILP con cotas superior e inferior y dos descomposiciones, una por generación de filas y otra por generación de columnas.
   *Solapamiento MEDIO:* generación de columnas sobre patrones de carga de camión con apilado, cercano a nuestro pricing 3D. Pero es un problema de carga aislado, sin horizonte de inventario ni RTIs.

7. **Zhang, W. (2026)**, *Route optimization of simultaneous delivery and pick-up in automotive inbound logistics under the milk-run mode in a dual-carbon background*, Engineering Computations.
   2E-VRPSPDTW en logística de entrada de automoción (proveedores–centros de distribución–OEM) en modo milk-run, con entrega y recogida simultáneas. El modelo multiobjetivo incluye restricciones de volumen diferenciadas para contenedores vacíos anidados y llenos, y se resuelve con un NSGA-II mejorado.
   *Solapamiento MEDIO:* trata el flujo de contenedores vacíos como variable de decisión en la logística de entrada y modela su volumen (anidamiento) con capacidad volumétrica. No hay carga 3D, la red es de milk-run y no FTL, y el método es metaheurístico.

8. **Yavrucu et al. (2025)**, *Modeling a closed-loop inventory routing problem for returnable transport items under horizontal logistics collaborations and dynamic demand structure*, Transportation Letters.
   IRP de lazo cerrado multiproveedor, multiproducto y multiperiodo con recogida y limpieza de RTIs y escenarios de colaboración horizontal. MILP más horizonte rodante y una heurística híbrida para instancias grandes.
   *Solapamiento MEDIO:* MILP operativo con inventario y flujos de RTIs (sigue a Soysal 2023, ya citado). Es routing y no FTL plant–supplier, y no tiene carga 3D.

9. **Schoepf, Strauss & Fleischmann (2026)**, *Benefits of vendor-managed inventory for the reverse logistics operations of returnable transport items*, TRE.
   Variante del production routing problem con logística inversa de RTIs bajo VMI. Programa estocástico en dos etapas, por la incertidumbre de los retornos, resuelto con SAA y cotas por relajación.
   *Solapamiento MEDIO:* planificación integrada de inventario y transporte de RTIs con retornos. Es estocástico, de routing y sin restricciones de carga.

10. **Giménez-Palacios et al. (2026)**, *Integrated optimization of pallet selection and truck loading with multiple pallet sizes under axle weight and stability constraints*, COR.
    Carga integrada de cajas en pallets de varios tamaños y de los pallets en un camión, maximizando el volumen cargado, con peso por eje, estabilidad y orientación fija. ILP probado con 300 instancias reales de una empresa europea de distribución alimentaria.
    *Solapamiento MEDIO:* carga realista de camión completo con unidades de manipulación estándar, lo que corresponde a nuestro subproblema de pricing. Es un problema de un solo camión, sin horizonte de aprovisionamiento ni RTIs. El grupo es de Valencia (UV/UCLM), y el bib ya cita trabajos previos de Alonso.

11. **Xu et al. (2026)**, *Branch-and-price algorithm augmented by deep learning for the truck-drone routing problem with 3D loading constraints*, ESWA.
    3L-CVRPD (VRP camión-dron con carga 3D) formulado como MILP. Branch and price con una GNN que guía el pricing (las restricciones 3D impiden reglas de dominancia eficientes) y un pricing exacto posterior para obtener cotas válidas.
    *Solapamiento MEDIO:* branch and price con factibilidad de carga 3D en las columnas, la misma dificultad que nuestro pricing. Pero es routing de última milla, sin inventario ni RTIs.

12. **García-Arca et al. (2026)**, *Integrating returnable and disposable packaging to balance efficiency, resilience, and sustainability in automotive supply chains*, IJPE.
    Estudio exploratorio en una gran planta de ensamblaje europea más un modelo de simulación de un sistema híbrido de embalaje retornable y no retornable (de contingencia cuando faltan RTIs). Analizan el dimensionado del parque de RTIs, los defectos, las disrupciones y la política de renovación.
    *Solapamiento MEDIO:* mismo contexto (automoción, RTIs en lazo cerrado, embalaje desechable alternativo) y buena referencia para motivar el problema. Es simulación y no tiene modelo de transporte ni de carga.

13. **Hu et al. (2026)**, *A stochastic location-inventory problem in multi-period closed-loop leased pallet pooling systems with palletized transport*, EJOR.
    Localización e inventario multiperiodo en sistemas de pooling de pallets alquilados con transporte paletizado, con demanda y retornos estocásticos. Programación estocástica en dos etapas con SAA y progressive hedging.
    *Solapamiento BAJO:* trata RTIs (pallets) en lazo cerrado, pero a nivel estratégico-táctico (localización), sin carga ni aprovisionamiento operativo.

14. **Galiullina, Mutlu & Van Woensel (2025)**, *Matching supply and demand in a repositioning problem: A case study in the horticultural industry*, IJPE.
    Pool de RTIs en horticultura: en vez de asignar cada usuario al depósito más cercano, se flexibiliza la asignación usuario–depósito para reducir los transbordos. MIP con una heurística fractional relax-and-fix; con datos reales ahorra un 14,2 %.
    *Solapamiento BAJO:* reposicionamiento de RTIs desde la perspectiva del operador del pool, sin carga ni aprovisionamiento.

15. **Sarmadi, Amiri-Aref & Dong (2026)**, *Multimodal distribution network design problem for returnable transport items with uncertainty*, Ann. Oper. Res.
    Diseño de red de distribución de RTIs (instalaciones intermedias, reposicionamiento, envío directo o indirecto, multimodalidad) con demanda y retornos inciertos. Programación estocástica en dos etapas y SAA robusto.
    *Solapamiento BAJO:* RTIs a nivel estratégico (diseño de red).

16. **Guo et al. (2026)**, *Purchase or accept sharing? Incentivising-sharing-enabled placement strategy on a reusable transport item rental platform*, EJOR.
    Plataforma B2B de alquiler de RTIs: estudio empírico de la disposición a compartir más un modelo biobjetivo para la compra de RTIs y los incentivos a compartir. Compartir reduce un 18,5 % los costes operativos.
    *Solapamiento BAJO:* continuación de Guo et al. 2024 (ya citado), centrada en incentivos y compra de RTIs, sin transporte ni carga.

17. **Kim, Schoenherr & Zanoni (2024)**, *A deposit-refund system for managing the economical circulation of returnable transport items*, AMM.
    Sistema de depósito-reembolso para la circulación de RTIs entre vendedor y minorista con demanda dependiente del precio. Maximización analítica del beneficio por actor y del sistema.
    *Solapamiento BAJO:* modelo económico de incentivos al retorno, sin planificación de transporte.

### Other candidates seen but not selected (for the record)

- Chen, Chu, Liu, Huang (2025) *A distribution-free-based approach for stochastic food closed-loop supply chain*, IJPR 63(7):2526–2555, doi:10.1080/00207543.2024.2406994. This is the RTI network-design paper already summarised in a comment in `sec_litreview.tex` but not in `references.bib`. Its PDF is in `papers/rti/Chen2025_b.pdf` (Zotero agent).
- Chen et al. (2026) *Sustainable food closed-loop supply chain resilience improvement problem*, Omega (RTI food CLSC, Q1).
- Clement & Spinler (2025) *Advancing sustainability in e-commerce packaging: A simulation-based study for managing returnable transport items*, TRE 193:103868 (simulation).
- Chi, He, Song (2025) *Solving capacitated vehicle routing problem with three-dimensional loading and relocation constraints*, COR 173:106864 (3L-CVRP).
- Wang et al. (2027) *Rural passenger-freight demand-responsive transit with reconfigurable vehicle capacity and 3D loading constraints*, TRE 218:105345 (only Q4 hit that touches capacity modelling vs 3D).
- Emre & Erol (2025) *A Column-Generation-Based Exact Algorithm to Solve the Full-Truckload Vehicle-Routing Problem*, Mathematics 13(5):876 (column generation for FTL routing, no loading).
- Moreno, Mula, Poler (2025) *A Conceptual Framework for Transport Requirement Planning*, LNDECT, pp. 610–616, doi:10.1007/978-3-031-82334-3_106 (the authors' own work; it appears in Q2/Q5 and is not in `references.bib`).

## 4. BibTeX

```bibtex
@article{Guzman2026HybridMILPDeep,
  title   = {Hybrid {MILP}-deep reinforcement learning approach for reusable container flows in the automotive industry},
  author  = {Guzm{\'a}n, Eduardo and Andr{\'e}s, Beatriz and Poler, Ra{\'u}l},
  journal = {International Journal of Production Economics},
  volume  = {295},
  pages   = {109927},
  year    = {2026},
  doi     = {10.1016/j.ijpe.2026.109927}
}

@inproceedings{Boulaouinat2026EmptyPackagingPooling,
  title     = {Empty Packaging Pooling in Logistics: A {MILP} Formulation and Matheuristic for Tariff-Based Transport Planning},
  author    = {Boulaouinat, Kaouther and Hnaien, Faicel and Sahin, Evren and Andr{\'e}, Joan and Petitti, Riccardo},
  booktitle = {Advances in Production Management Systems: Shaping the Future of Industry Through Sustainable, Data-Driven, and Human-Centric Production Systems},
  series    = {IFIP Advances in Information and Communication Technology},
  publisher = {Springer Nature Switzerland},
  pages     = {89--103},
  year      = {2026},
  isbn      = {9783032386014},
  doi       = {10.1007/978-3-032-38602-1_7},
  note      = {Published online 18 Sep 2026; Scopus lists the volume year as 2027}
}

@article{Zhang2026BranchPriceCutMilkRun,
  title   = {A branch-price-and-cut algorithm for sustainable milk-run vehicle scheduling problem with cross-dimensional integration},
  author  = {Zhang, Kaiyuan and Wang, Shijin and Zhou, Binghai},
  journal = {Computers \& Operations Research},
  volume  = {188},
  pages   = {107361},
  year    = {2026},
  doi     = {10.1016/j.cor.2025.107361}
}

@article{Hokama2026InventoryRouting2DLoading,
  title   = {The inventory routing problem with two-dimensional loading constraints},
  author  = {Hokama, Pedro H. B. and Ferreira, Kamyla and Munari, Pedro and Morabito, Reinaldo and Miyazawa, Flavio},
  journal = {Computers \& Industrial Engineering},
  volume  = {211},
  pages   = {111606},
  year    = {2026},
  doi     = {10.1016/j.cie.2025.111606}
}

@article{Chen2025IntegratedProductionTransportationRTI,
  title   = {Integrated Production-Transportation Planning for Supply Chain With Perishable Food and Shared Returnable Transport Items},
  author  = {Chen, Ding and Chu, Feng and Wang, Shijin and Wu, Peng and Fang, Yunfei},
  journal = {IEEE Transactions on Intelligent Transportation Systems},
  volume  = {26},
  number  = {11},
  pages   = {19562--19581},
  year    = {2025},
  doi     = {10.1109/TITS.2025.3617220}
}

@inproceedings{HadjSalem2026RowColumnGenerationPacking,
  title     = {Row and Column Generation Approaches for a Three-Stage Industrial Packing Problem for Truck-Transport Preparation},
  author    = {Hadj Salem, Khadija and Lardeux, Benoit and Schepler, Xavier and Wauters, Tony},
  booktitle = {Proceedings of the 15th International Conference on Operations Research and Enterprise Systems (ICORES)},
  volume    = {1},
  pages     = {87--98},
  publisher = {SCITEPRESS},
  year      = {2026},
  doi       = {10.5220/0014314700004055}
}

@article{Zhang2026RouteOptimizationInboundMilkRun,
  title   = {Route optimization of simultaneous delivery and pick-up in automotive inbound logistics under the milk-run mode in a dual-carbon background},
  author  = {Zhang, Weiwei},
  journal = {Engineering Computations},
  volume  = {43},
  number  = {9},
  pages   = {4298--4331},
  year    = {2026},
  doi     = {10.1108/EC-12-2024-1056}
}

@article{Yavrucu2025ModelingClosedLoopIRP,
  title   = {Modeling a closed-loop inventory routing problem for returnable transport items under horizontal logistics collaborations and dynamic demand structure},
  author  = {Yavrucu, Erencan and Soysal, Mehmet and Sel, {\c{C}}a{\u{g}}r{\i} and {\c{C}}imen, Mustafa and Hamzaday{\i}, Alper},
  journal = {Transportation Letters},
  volume  = {17},
  number  = {3},
  pages   = {470--490},
  year    = {2025},
  doi     = {10.1080/19427867.2024.2360812}
}

@article{Schoepf2026BenefitsVendorManagedRTI,
  title   = {Benefits of vendor-managed inventory for the reverse logistics operations of returnable transport items},
  author  = {Schoepf, Vivien and Strauss, Arne K. and Fleischmann, Moritz},
  journal = {Transportation Research Part E: Logistics and Transportation Review},
  volume  = {205},
  pages   = {104439},
  year    = {2026},
  doi     = {10.1016/j.tre.2025.104439}
}

@article{GimenezPalacios2026IntegratedPalletTruckLoading,
  title   = {Integrated optimization of pallet selection and truck loading with multiple pallet sizes under axle weight and stability constraints},
  author  = {Gim{\'e}nez-Palacios, Iv{\'a}n and Alonso Mart{\'i}nez, Mar{\'i}a Teresa and {\'A}lvarez-Vald{\'e}s Olagu{\'i}bel, Ram{\'o}n and Parre{\~n}o Torres, Francisco},
  journal = {Computers \& Operations Research},
  volume  = {194},
  pages   = {107572},
  year    = {2026},
  doi     = {10.1016/j.cor.2026.107572}
}

@article{Xu2026BranchPriceTruckDrone3D,
  title   = {Branch-and-price algorithm augmented by deep learning for the truck-drone routing problem with {3D} loading constraints},
  author  = {Xu, Binjie and Wu, Guohua and Wang, Yalin and Luo, Qizhang and Wang, Conghui and Liu, Chenliang and Wang, Xinwei},
  journal = {Expert Systems with Applications},
  volume  = {326},
  pages   = {132596},
  year    = {2026},
  doi     = {10.1016/j.eswa.2026.132596}
}

@article{GarciaArca2026IntegratingReturnableDisposable,
  title   = {Integrating returnable and disposable packaging to balance efficiency, resilience, and sustainability in automotive supply chains},
  author  = {Garc{\'i}a-Arca, Jes{\'u}s and Vazquez-Noguerol, Mar and Ponte, Borja and Prado-Prado, J. Carlos},
  journal = {International Journal of Production Economics},
  volume  = {301},
  pages   = {110149},
  year    = {2026},
  doi     = {10.1016/j.ijpe.2026.110149}
}

@article{Hu2026StochasticLocationInventoryPallet,
  title   = {A stochastic location-inventory problem in multi-period closed-loop leased pallet pooling systems with palletized transport},
  author  = {Hu, Xiangling and Dai, Ying and Yang, Fei and Ma, Zujun},
  journal = {European Journal of Operational Research},
  volume  = {330},
  number  = {3},
  pages   = {780--799},
  year    = {2026},
  doi     = {10.1016/j.ejor.2025.09.029}
}

@article{Galiullina2025MatchingSupplyDemand,
  title   = {Matching supply and demand in a repositioning problem: A case study in the horticultural industry},
  author  = {Galiullina, Albina and Mutlu, Nevin and Van Woensel, Tom},
  journal = {International Journal of Production Economics},
  volume  = {281},
  pages   = {109518},
  year    = {2025},
  doi     = {10.1016/j.ijpe.2025.109518}
}

@article{Sarmadi2026MultimodalDistributionRTI,
  title   = {Multimodal distribution network design problem for returnable transport items with uncertainty},
  author  = {Sarmadi, Kamran and Amiri-Aref, Mehdi and Dong, Jing-Xin},
  journal = {Annals of Operations Research},
  year    = {2026},
  doi     = {10.1007/s10479-026-07035-x},
  note    = {Published online 29 January 2026; volume/pages not yet assigned}
}

@article{Guo2026PurchaseAcceptSharing,
  title   = {Purchase or accept sharing? Incentivising-sharing-enabled placement strategy on a reusable transport item rental platform},
  author  = {Guo, Min and Chan, Hing Kai and Tang, Ou and Kong, Xiang T. R. and Thadani, Dimple R.},
  journal = {European Journal of Operational Research},
  volume  = {334},
  number  = {3},
  pages   = {810--826},
  year    = {2026},
  doi     = {10.1016/j.ejor.2026.02.022}
}

@article{Kim2024DepositRefundRTI,
  title   = {A deposit-refund system for managing the economical circulation of returnable transport items},
  author  = {Kim, Taebok and Schoenherr, Tobias and Zanoni, Simone},
  journal = {Applied Mathematical Modelling},
  volume  = {134},
  pages   = {392--416},
  year    = {2024},
  doi     = {10.1016/j.apm.2024.05.038}
}
```
