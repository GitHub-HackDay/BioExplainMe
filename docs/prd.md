# BioExplainer – Product Requirements Document

### Overview

BioExplainer is an AI-powered educational agent that bridges the communication gap between pharmaceutical R&D teams and biomolecular engineering experts. It translates unstructured business or research needs into structured, evidence-backed molecular strategies, helping non-experts understand what is possible with modern structural biology.

### Problem

- Pharma teams include biologists, chemists, clinicians, and data scientists who often **don’t share a common language**.
- Customers evaluating biomolecular technologies (like protein design or CRISPR editing) **lack awareness of modern capabilities**.
- Biomolecular service providers spend time re-educating clients instead of solving the problem.
- This leads to **slow project scoping**, redundant discussions, and missed opportunities.

### Goals

- Provide an **interactive, explainable assistant** that maps user intents (e.g. “make enzyme smaller”) to concrete structural biology strategies.
- **Educate** users through clear explanations and linked literature.
- Reduce **communication overhead** between biotech customers and engineering teams.

### Users

- **Primary:** Pharma scientists and tech scouts exploring protein/gene editing options.
- **Secondary:** Business development or pre-sales staff in biomolecular engineering firms who use the agent to qualify leads.

### Key Use Cases

1. **Idea Translation:**  
   Input: “We need a smaller CRISPR enzyme that still binds DNA.”  
   Output: Explains dCas9 truncations and Cas12a alternatives, with citations and trade-offs.
2. **Strategy Comparison:**  
   Input: “How can we improve stability at 37°C?”  
   Output: Lists known thermostabilizing mutations, experimental methods, and confidence scores.
3. **Internal Alignment:**  
   Teams use the agent to understand technical options before meeting experts.
4. **Education Mode:**  
   Explains concepts like domain deletion, thermostability, or active-site design with interactive visuals.

### Features

- **Natural Language Interface:** Built with NLWeb for conversational tool invocation.
- **Evidence-Backed Summaries:** Uses PaperQA or FutureHouse to ground responses in real literature.
- **Structure Visualization:** 3Dmol.js renders RCSB PDB models interactively.
- **Property Comparison:** Displays key deltas (mass, charge, stability, binding).
- **Educational Glossary:** Explains technical terms dynamically.

### Data Sources

| Source                            | API             | Best Use                          | NLWeb Potential |
| --------------------------------- | --------------- | --------------------------------- | --------------- |
| **RCSB PDB**                      | ✅ REST/GraphQL | Structural data, domains          | ✅ Excellent    |
| **UniProt**                       | ✅ REST         | Functional annotation, sequences  | ✅              |
| **PaperQA / FutureHouse**         | ✅              | Literature and evidence retrieval | ✅              |
| **BioMni (Stanford)**             | Partial         | Broad biomedical integration      | ✅ Moderate     |
| **PubChem / ChEMBL**              | ✅              | Compounds and analogs             | ✅              |
| **ProTherm / Mutation Databases** | Limited         | Stability/mutation data           | ⚠️ Limited      |

**Hackathon focus:** Start with RCSB PDB + PaperQA + UniProt for coverage and credibility.

### Technical Architecture

- **Frontend:** NLWeb + Tailwind UI + 3Dmol.js viewer
- **LLM Layer:** Phi-4 mini for reasoning, function calling
- **Knowledge Layer:** RDKit microservice for property computations
- **Retrieval Layer:** PaperQA API for grounded citations
- **Storage:** Cached responses and structure metadata in IndexedDB/local JSON

### MVP Scope

- Handle 3–5 common question types (size, stability, specificity).
- Integrate RCSB PDB + PaperQA APIs.
- Support text + visualization output with property deltas.
- Include one “Explain This Concept” educational path per query.

### Success Metrics

- ≥80% users report improved understanding of molecular options.
- ≥50% reduction in clarification cycles between client and expert.
- Engagement: ≥3 interactions per session, ≥60% return rate.

### Risks

- Accuracy / hallucination — mitigated with literature grounding.
- API access or licensing — prefer open data sources.
- Overcomplex UX — focus on clarity and education first.

### Outcome

A functional prototype that demonstrates how an AI agent can **translate pharmaceutical intent into molecular strategy** — showing how NLWeb + Phi-4 can make structural biology accessible, credible, and fast to learn.
