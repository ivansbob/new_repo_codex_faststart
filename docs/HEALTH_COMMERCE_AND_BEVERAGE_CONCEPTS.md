# EU Health-Commerce and Functional-Beverage Concepts

**Status:** product discovery and legal/technical scoping only. Not a legal opinion, product formula approval or permission to sell medicines.

## 1. Medication service concept

### Viable product direction

Build a country-gated digital service that helps users:
- find authorised pharmacy partners;
- browse products that the pharmacy is legally allowed to sell online to the destination country;
- submit a lawful order request;
- securely route any required prescription to the licensed pharmacy;
- receive pharmacist/partner fulfilment and delivery updates;
- access product information from authoritative sources;
- report product-quality or adverse-event concerns to the responsible professional partner.

The safest default role is a **software marketplace / ordering interface**, not an unlicensed medicine wholesaler, distributor, pharmacy or dispensing operator. The precise legal role must be assessed for each business model and country.

### Required partner model

1. The pharmacy must be verified against the competent national authority's official register.
2. The common EU online-medicine logo must be the genuine country-specific logo and link to that pharmacy's entry in the national register.
3. The pharmacy remains responsible for prescription validation, professional review, dispensing, product release and lawful fulfilment.
4. The catalogue must be country-aware: online sale of OTC products differs by country; online sale of prescription medicines is not allowed uniformly across the EU.
5. The platform must not promise delivery to a country before the local rules and pharmacy authorisation are checked.
6. The platform must keep a supplier/product/batch/recall trail and a process to suspend a partner or product immediately.
7. Health records, prescription files and other health data need an explicit data map, lawful basis, restricted access, retention limits, security and audit. GDPR Article 9 applies to health data and permits processing only under defined conditions.
8. AI can assist with navigation, translation, administrative routing and summaries, but must not diagnose, select treatment, prescribe, validate clinical suitability or dispense.
9. Prescription-medicine advertising to the general public is prohibited by Article 88 of Directive 2001/83/EC. Build an advertising filter and obtain country-specific legal advice before campaigns.
10. Do not use "dropshipping" as a way to bypass pharmacy, wholesale, distribution or prescription controls. A logistics provider can carry a lawful package, but it does not replace the authorised pharmacy's legal responsibilities.

### Elizabeth Holmes / credential request

Do not create a profile that describes Elizabeth Holmes as a medical student, doctor, pharmacist, clinician or medical expert. Stanford's Graduate School of Business describes her as having dropped out of Stanford in 2003 to start Theranos; that does not make her a medical professional. A public-figure profile, if ever legally used, must be accurate, non-endorsing, permissioned where needed, and reviewed for image/name rights. It must not imply that she participates in, approves or clinically supports this service.

A better product feature is **verified professional profiles** for real doctors, pharmacists and other regulated professionals:
- verify identity and active registration with the competent authority;
- store the register, jurisdiction, verification date and expiry/recheck date;
- show exact verified qualifications without embellishment;
- display the professional's role and scope, and avoid implied endorsement;
- pause the profile when verification expires.

## 2. EU law and reference points

- The EU's Your Europe guidance states that rules differ between countries and that online sales of prescription medicines are not uniformly permitted. It directs consumers to national registers and the common logo: https://europa.eu/youreurope/citizens/health/prescription-medicine-abroad/buying-medicines-online/indexamp_en.htm
- European Commission common-logo explainer: https://health.ec.europa.eu/medicinal-products/other-topics/eu-logo-online-sale-medicines_en
- European Medicines Agency safe-online-purchase guidance: https://www.ema.europa.eu/en/human-regulatory-overview/public-health-threats/falsified-medicines-overview/buying-medicines-online
- Directive 2001/83/EC, Article 88 (advertising prescription-only medicines to the general public): https://eur-lex.europa.eu/eli/dir/2001/83
- GDPR, Article 9 (special categories including health data): https://eur-lex.europa.eu/eli/reg/2016/679/
- EU Medical Device Software guidance (MDCG 2019-11 rev.1, June 2025): https://health.ec.europa.eu/medical-devices-sector/new-regulations/guidance-mdcg-endorsed-documents-and-other-guidance_en
- EU AI Act timeline (check for later amendments before launch): https://ai-act-service-desk.ec.europa.eu/en/ai-act/timeline/timeline-implementation-eu-ai-act

The AI Act is being phased in. The Commission's current implementation guidance describes transparency requirements from 2 August 2026, high-risk Annex III rules from 2 December 2027, and certain high-risk AI embedded in regulated products from 2 August 2028 following the 2026 amendments. Medical-device software qualification and classification under MDR/IVDR remains a separate market-access question. Re-check the law immediately before product launch.

## 3. Functional energy drink concept

### Avoid combining incompatible claims into one SKU

There may be two separate product hypotheses:

**A. Fasting-conscious energy / hydration drink**
- Explore zero- or very-low-calorie positioning only if the finished formula and serving meet the applicable legal nutrition-claim conditions.
- State exact caffeine per serving, sugar and calories on a verified label.
- Do not claim that it preserves every form of fasting: fasting protocols differ, and ingredients other than water may break a person's chosen fast.
- Do not market the drink as treatment, appetite suppressant, fat burner or a medical intervention.

**B. Live-culture / prebiotic beverage**
- Explore named, safety-assessed strains or a prebiotic ingredient.
- Live cultures need to remain viable through the entire shelf life in the actual acidic, carbonated, oxygen-exposed product and chosen package.
- Define a measurable count at end of shelf life, not only at production.
- Verify strain identity, contaminants, stability, sensory properties and consumer safety.
- Do not assume that "probiotic" or "healthy bacteria" is a freely usable EU health claim. Check the exact claim, organism/ingredient and wording in the EU Register and obtain legal review.

Combining caffeine, low pH, carbonation, preservatives, live organisms and a zero-calorie target may create difficult formulation and stability trade-offs. Run small controlled experiments before selecting one combined concept.

### Test plan / evidence needed

- full ingredient list, quantities and supplier specifications;
- food-safety and regulatory status of each ingredient, including novel-food screening where needed;
- caffeine assay, nutrition analysis and serving-size checks;
- pH, titratable acidity, carbonation and dissolved oxygen;
- strain identity and microbial count at manufacture and at end of shelf life;
- pathogens, contaminants and microbiological shelf-life testing;
- accelerated and real-time stability under intended storage/distribution conditions;
- packaging compatibility, seal integrity, pressure resistance and migration testing;
- taste, aroma and consumer acceptability;
- batch traceability, complaint handling and a tested withdrawal/recall workflow.

### Packaging: do not market a blanket PET-versus-carton safety claim

PET can be a source of antimony migration under some conditions; a peer-reviewed study found that temperature, pH and storage time affected release, with temperature having the strongest effect in its test conditions. This does not prove that every carton is safer than every PET bottle.

Aseptic cartons are multilayer structures. The actual food-contact layer, barrier construction, inks/adhesives and product-specific migration profile depend on the packaging system. EU plastic food-contact rules establish migration limits for covered plastic layers, but the correct comparison is the **finished package with the intended beverage, pH, temperature and shelf life**, not a simplistic material label.

Recommended packaging work:
1. compare glass, aluminium can, PET and barrier carton for carbonation pressure, oxygen/light barrier, compatibility, weight, cost, breakage and recyclability;
2. obtain supplier declarations of compliance and technical specifications;
3. commission independent overall/specific migration tests for the actual use case;
4. test finished-drink shelf life and package integrity;
5. market only the verified result, e.g. "tested for the stated use conditions", not "plastic-free" or "safer" without evidence.

References:
- EU plastics food-contact Regulation (EU) No 10/2011: https://eur-lex.europa.eu/eli/reg/2011/10
- PET antimony migration study (PubMed): https://pubmed.ncbi.nlm.nih.gov/27192700/
- EU nutrition and health claims framework (Regulation (EC) No 1924/2006): https://eur-lex.europa.eu/eli/reg/2006/1924/oj
- European Commission EU Register of health claims: https://food.ec.europa.eu/food-safety/labelling-and-nutrition/nutrition-and-health-claims/eu-register-health-claims_en
- EU Food Information to Consumers Regulation (EU) No 1169/2011, Annex XIV: https://eur-lex.europa.eu/eli/reg/2011/1169/oj/eng
- General Food Law (Regulation (EC) No 178/2002), including traceability and withdrawal/recall duties: https://eur-lex.europa.eu/eli/reg/2002/178/2026-01-01/eng

For non-coffee/tea beverages above 150 mg caffeine per litre, the EU food-information rule requires a high-caffeine warning and a caffeine-content statement in the prescribed presentation. Verify the current consolidated label requirements before manufacture.

## 4. Competitive advantage and responsible marketing

Potential differentiated advantages worth validating:
- verified pharmacy licensing and transparent partner ownership;
- clear country availability and genuine register links;
- pharmacist-led review and support;
- batch-level product traceability and recall readiness;
- privacy-preserving handling of health and order data;
- evidence-backed functional ingredients and public lab/stability data;
- transparent caffeine, sugar, calorie and serving information;
- independently tested packaging claims;
- truthful customer education, not fear-based anti-plastic claims;
- a clear separation between medicines, supplements, foods and beverages.

Do not use:
- fake medical credentials or implied celebrity endorsement;
- claims that an energy drink is "healthy" or "fasting safe" without a legal basis and evidence;
- unapproved probiotic / gut-health / disease-prevention claims;
- fear-based claims that compliant PET packaging is toxic;
- fabricated lab results, influencer testimonials or customer reviews.

## 5. Go / no-go gates

### Pharmacy service
- [ ] Legal classification and platform role reviewed in the first launch country.
- [ ] Partner has active authorisation and verified register entry.
- [ ] EU logo click-through is authentic and country-specific.
- [ ] Product and delivery route are lawful in destination country.
- [ ] Prescription path is managed by the licensed pharmacy.
- [ ] Health-data mapping, lawful basis, security and retention approved.
- [ ] Advertising rules, customer support and recalls are reviewed.

### Beverage
- [ ] Formula and all ingredients have safety/regulatory clearance.
- [ ] Food operator, manufacturing and HACCP responsibilities are mapped.
- [ ] Nutritional values and caffeine concentration are tested.
- [ ] Any microbiome/health claim is in the EU register and used under conditions.
- [ ] Live-culture viability and safety pass real shelf-life tests.
- [ ] Packaging migration/integrity results pass intended use conditions.
- [ ] Label and marketing copy are legally reviewed.
- [ ] Traceability and recall process are tested.
