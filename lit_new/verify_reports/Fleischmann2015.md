# Fleischmann2015 (Fleischmann2015TransportDistribution) - verification

Textbook chapter (Ch. 12, pp. 225-248). No table row, as expected. It has no model, constraints or experiments; Sect. 12.2 gives only generic EOQ-type formulas.

## 1. Sentences

**sec_litreview.tex l.13**: "distinguish between two main types of transportation ... ``procurement transport'', which involves moving materials from suppliers to manufacturing sites, and the ``distribution of goods''."
- **PARTLY.** The content is correct. p.226: "The following transport processes occur in a supply chain:" (1) "procurement of materials and their transportation from external suppliers ... to a production site"; (2) "distribution of products from a factory to the customers".
- The problem is the quotation marks. Neither "procurement transport" nor "distribution of goods" appears anywhere in the chapter (I checked with grep), so they should not be shown as quotes.
- Minimal fix, option 1: drop the quote marks (procurement transport ... and the distribution of goods).
- Minimal fix, option 2: keep the marks and change goods -> products (``distribution of products''). Then also change ``procurement transport'' -> ``procurement''.
- Optional: "an own remote factory" also counts as a source on p.226. "suppliers to manufacturing sites" is a fair condensation.

**sec_intro.tex l.9**: "As mentioned in \autocite{...}, the responsibility for transport planning usually lies with the supplier."
- **VERIFIED.** p.226: "Transport planning is usually the responsibility of the supplier."
- Style point only: "As mentioned in \autocite{}" renders as "As mentioned in (Fleischmann et al., 2015)". \textcite would read better. This is optional.

**sec_intro.tex l.10** (no citation right now): "However, on some SCs the manufacturer makes transport decisions of its supplies in, for example, the automotive industry."
- **VERIFIED by this source.** p.226: "important exceptions, where the manufacturer has the power to control the transports from his suppliers, e.g. in the automotive industry".
- You could add the same \autocite here, or leave it as it is, since it continues the cited sentence.

## 2. Table rows
None. Textbook chapter, not in table:ComProTra or table:ComCP. OK.

## 3. Omissions / contradictions
Nothing in the review contradicts the chapter. Some content in it is useful for this paper and is not cited:
- p.228: "Returned empties cause a non-negligible overhead and costs". It also says empties' return "should be consolidated and integrated into the flow of products". This directly supports the RTI motivation.
- p.230: shipment consolidation "to FTLs" is a short-term (daily, 1-few days horizon) task for the supply of materials.
- Loading plans appear only as documents to generate (p.232). The chapter does not model 3D loading.
