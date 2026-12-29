# INDEX — Registr všech artefaktů B2B-Knowledge-Base

**Verze:** 2.9 | **Datum:** 2026-12-27 | **Účel:** Fulltextový registr s metadaty pro rychlou orientaci LLM agenta i autora

---

## 00_STRATEGIE — Směřování, positioning, manifesty

### 00_manifesty — Autorovy manifesty a epistemické rámce

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| S01 | `Sousek_Manifest_kompresniho_realismu.json` | B2B/ + KB/ | manifest | Základní filozofický rámec autora | 8/10 |
| S02 | `Sousek_Manifest_kompresniho_realismu_B2B_Edition.json` | B2B/ | manifest | B2B adaptace manifestu | 8/10 |
| S03 | `Mikolov_Manifest.md` | B2B/ + KB/ | manifest | Komprese reality dle Mikolova | 7/10 |
| S04 | `Mikolov_Sousek_prunik.md` | B2B/ + KB/ | analýza | Průnik Mikolov vs. Sousek | 7/10 |
| S05 | `Operational Corpus_Systemic Competency Report.json` | B2B/ | report | Kompetenční profil autora | 6/10 |
| S06 | `Manifest_Od_black_box_k_transparentni_intelektualni_vyrobe.txt` | B2B/ | manifest | Vize transparentní znalostní výroby | 7/10 |
| S07 | `Epistemicky_kotvici_ramec_a_operacni_modus.md` | 05_EPISTEMIKA/02_agentni_pravidla/ | framework | Meta-handoff pro prevenci entropie | 9/10 |
| S08 | `GROUND_TRUTH_aktualni_stav_2026-08-06.md` | 00_STRATEGIE/00_manifesty/ | ground truth | Deterministický snapshot: profil, skills, Moodpasta kontext, portfolio, zadání (v2 — 06-25 archivováno) | 10/10 |

### 01_positioning — EROI plány, korekce vektorů

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| P01 | `Korekce_vektoru_rozvoje_OS.json` | 00_STRATEGIE/01_positioning/ | akční plán | Komprimovaný akční plán na 4 měsíce | 10/10 |
| P02 | `eroi_chronologicky_plan_s_metodikou.md` | 00_STRATEGIE/01_positioning/ | plán | EROI ranking + chronologický Gantt | 9/10 |
| P03 | `Strategicko-informacni_vzorec_interakce_s_realitou.docx` | B2B/ | strategie | Interakční vzorec (pouze lokálně) | 5/10 |
| P04 | `Systeq_basic_intel.md` | B2B/ | intel | Základní přehled o SYSTEQ | 6/10 |
| P05 | `SQL_ADOPCE_PLAN_2026-08-16.md` | 00_STRATEGIE/01_positioning/ | plán | Plán adopce SQL na míru — sekvence S1–S6, CZ zdroje, B.1/B.2 schváleno | 9/10 |
| P06 | `STRATEGIE_ADOPCE_IT_SWE_AI_ML_nastroju_2026-10-17.md` | 00_STRATEGIE/01_positioning/ | strategie | Adopce IT/SWE/AI/ML nástrojů na dev notebooku — dvě vrstvy, 6 domén, tiery T1–T4, sekvence F1–F4, R1/R2 mitigace | 9/10 |

### 02_karierni_targety — Follow leade, role fit

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| K01 | `agregovany_report.md` | B2B/linkedin_analyzy/ | report | Detailní analýza 14+ LinkedIn nabídek | 9/10 |
| K02 | `synteticky_report_analyza.md` | B2B/linkedin_analyzy/ | report | Syntéza tržních signálů | 9/10 |
| K05 | `waterjet_intelligence_layer_poc.md` | 00_STRATEGIE/02_karierni_targety/ | strategie | WIL — produktový PoC (BATNA, budoucí modul) | 7/10 |

> K03/K04 (VCF analýzy) přesunuty do 02_ANALYZY/03_kodove_analyzy; market_research → 06_konkurence_a_trh (Bod 3, 2026-08-15).

### 03_web_GT_pravidla — Web produktizace GT-pravidel

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| WGP01 | `Strategicke_Vyhodnoceni_Projektu_Web_pro_GT-Pravidla.md` | 00_STRATEGIE/03_web_GT_pravidla/ | strategie | Strategický fit a ROI webu GT-pravidel (P>0.95) | 8/10 |
| WGP02 | `Navrh_Technicke_Architektury_Web_pro_GT-Pravidla.md` | 00_STRATEGIE/03_web_GT_pravidla/ | návrh | Technická architektura webu GT-pravidel (SSG, MeiliSearch, FastAPI) | 8/10 |
| WGP03 | `Mechanizmy_Transformace_Dat_Markdown_na_Strukturovana_Data.md` | 00_STRATEGIE/03_web_GT_pravidla/ | návrh | MD → AST → JSON transformace pro indexaci GT-pravidel | 7/10 |

---

## 01_METODIKY — Opakovatelné postupy a metodické kostry

### 00_agentni_prace — Epistemická pravidla pro LLM agenty

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|

> A01-A03 přesunuty do 05_EPISTEMIKA (G01, G02, M01 — kanon lokace); A04 → MT04 (05_testing), A06 → KM08 (kalibrace), A05 archivován (X31).

### 05_testing — Testování, CI/CD

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| MT01 | `CI_GitHub_Actions_imerzni_edu_v1.md` | 01_METODIKY/05_testing/ | edu | Imerzní edukace GH Actions CI (přesunuto z 04_KB, F3) | 7/10 |
| MT02 | `contract_testing_ontologie_v1.md` | 01_METODIKY/05_testing/ | ontologie | Contract testing ontologie | 7/10 |
| MT03 | `TRIMMING_PLAN_04_KNOWLEDGE_BASE_2026-08-01.md` | 01_METODIKY/ | plán | F1-F5 sémantický trim 04_KB — 25 → 10 souborů, 14 archivováno (DONE) | 9/10 |
| MT04 | `CI_CD_INTEGRACE_PROTOKOL.md` | 01_METODIKY/05_testing/ | protokol | CI/CD integrační protokol (přesunuto z 00_agentni_prace, Q3) | 6/10 |
| MT05 | `Falsifikacni_test_single_game_discovery_v1.md` | 01_METODIKY/05_testing/ | metodika | Falsifikační test single-game discovery — K0-K3 šumový model, pattern lifecycle (přesunuto z 05_EPISTEMIKA, Q3) | 8/10 |

### 06_SWE_glossary — Živá učebnice SWE terminologie

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| SG01 | `SWE_GLOSSARY_zive_v1.md` | 01_METODIKY/06_SWE_glossary/ | edu | Živá učebnice SWE terminologie (concurrency, caching, tooling, testing, web scraping, matching, text, koncepty) | 9/10 |

### 07_klient_screening_psychologie — Raná detekce rizikového klienta

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| KS01 | `KLIENT_SCREENING_A_PLATEBNI_PROTOKOL_v1.md` | 01_METODIKY/07_klient_screening_psychologie/ | metodika | Detekce prevention-focus klienta, frame ambiguity (komunální vs. směnný), nízké referenční ceny, deficitu reciprocity; platební protokol + screening checklist R1–R6 | 9/10 |

### 01_reverse_engineering — RE metodologie

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| R04 | `VCF_Reverse_Engineering_Inference_Workflow_2026.md` | 01_METODIKY/01_reverse_engineering/ | návrh | Kompletní návrh VcfWriter, .rd→.vcf mapping, LLM inference workflow, 1276 ř. | 10/10 |

> R01-R03 (RE_Methodology, RE_CASE_STUDY, GROUND_TRUTH_VCF_PARSER_ORIGIN) — kanon lokace je 04_KNOWLEDGE_BASE/01_reverse_engineering (RE01-RE03).

### 02_CV_a_profil — CV templaty, LinkedIn optimalizace

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| C02 | `01_one-pager_CZ_B2B.md` | 01_METODIKY/02_CV_a_profil/ | CV | Jednostránkové CV CZ B2B | 9/10 |
| C03 | `02_one-pager_CZ_HPP.md` | 01_METODIKY/02_CV_a_profil/ | CV | Jednostránkové CV CZ HPP | 9/10 |
| C04 | `03_one-pager_EN_B2B.md` | 01_METODIKY/02_CV_a_profil/ | CV | Jednostránkové CV EN B2B | 9/10 |
| C05 | `04_one-pager_EN_HPP.md` | 01_METODIKY/02_CV_a_profil/ | CV | Jednostránkové CV EN HPP | 9/10 |
| C06 | `05_full-CV_CZ_v2.md` | 01_METODIKY/02_CV_a_profil/ | CV | Plné CV CZ — v2 s portfolio daty 08/2026 | 9/10 |
| C07 | `06_full-CV_EN_v2.md` | 01_METODIKY/02_CV_a_profil/ | CV | Plné CV EN — v2 s portfolio daty 08/2026 | 9/10 |
| C08 | `07_design-implementation-guide.md` | 01_METODIKY/02_CV_a_profil/ | guide | Implementační guide pro CV design | 7/10 |
| C09 | `one_pager_CV_v2_CZ.md` | 01_METODIKY/02_CV_a_profil/ | CV | One-pager CZ v2 — portfolio data 08/2026 | 8/10 |
| C10 | `one_pager_CV_v2_EN.md` | 01_METODIKY/02_CV_a_profil/ | CV | One-pager EN v2 — portfolio data 08/2026 | 8/10 |

> C01 (CV_Ondrej_Sousek_redesign) archivován (X25 — superseded číslovanou sadou 01-07).

### 04_skill_acquisition — Learning path pro gapy

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| SKA01 | `ADOPCNI_METODOLOGIE_2026_v1.md` | 01_METODIKY/04_skill_acquisition/ | metodika | Optimální stack metod 60/20/10/10 (PBL, Feynman→Glossary, SRS, Concept Mapping) + aplikace na 6 gapů | 9/10 |
| SKA02 | `SKILL_GAPS_ROZBOR_Q3_2026_v2.md` | 01_METODIKY/04_skill_acquisition/ | analýza | 6 skill gapů Q3+ 2026 — TS/Next.js, PostgreSQL, DevOps, AZ-900, PLC, K8s (kanon řetězce) | 9/10 |

> SKA03 `SKILL_GAPS_ROZBOR_Q3_2026_v1.md` — superseded v2, archivováno v `_ARCHIVE/01_METODIKY/04_skill_acquisition/`. SKA04 `COMPRESSION_PATTERN_METHOD_v1.0.md` — přesunut do 05_EPISTEMIKA/00_kompresni_realismus (E17), 2026-08-15.

---

## 02_ANALYZY — Tržní analýzy, audity, reporty

### 00_linkedin — LinkedIn analýzy

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| L01 | `synteticky_report_2026-07-17.md` | 02_ANALYZY/00_linkedin/ | report | Syntéza 24 nabídek — precision, SNR, CV gapy | 10/10 |
| L02 | `agregovany_report.md` | 02_ANALYZY/00_linkedin/ | report | Detail jednotlivých nabídek s EROI hodnocením | 10/10 |
| L03 | `metadata_stacku.json` | 02_ANALYZY/00_linkedin/ | data | Strojově čitelná agregace tech stacku | 9/10 |
| **L05** | **`linkedin_mcp_pipeline_architektura_v1.md`** | **02_ANALYZY/00_linkedin/** | **architektura** | **MCP pipeline pro automatizaci analýzy LinkedIn nabídek — 2 varianty, EROI engine, napojení na existující artefakty** | **9/10** |
| L07 | `linkedin_mcp_roadmap_v2.md` | 02_ANALYZY/00_linkedin/ | roadmapa | V2 multi-user architektura, kalibrační plán | 8/10 |
| L08 | `synteticky_report_2026-07-17.md` | 02_ANALYZY/00_linkedin/ | report | Kanonická generace syntetického reportu (v4+) | 9/10 |
| L09 | `synthetic_report_2026-07-17.json` | 02_ANALYZY/00_linkedin/ | data | Strojová verze kanonického snapshotu | 8/10 |

### 01_portfolio_audit — GitHub audit

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| PA01 | `portfolio_audit_a_match_v2.md` | 02_ANALYZY/01_portfolio_audit/ | audit | GitHub audit + skill match matice (v2; v1 archivováno) | 9/10 |
| PA04 | `R&D_evoluce_portfolia_03_2026-07_2026_v2.md` | 02_ANALYZY/01_portfolio_audit/ | report | Komplexní R&D evoluce — 6 fází, 14 rep, ~600 commitů (v2; v1 archivováno) | 10/10 |
| PA05 | `github_portfolio_analysis_v2.md` | 02_ANALYZY/01_portfolio_audit/ | audit | Hloubková analýza GitHub portfolia (v2; v1 archivováno) | 9/10 |
| PA06 | `github_portfolio_digital_twin.json` | 02_ANALYZY/01_portfolio_audit/ | data | Digitální dvojče portfolia — strojově čitelný snapshot | 8/10 |
| PA07 | `SYSTEQ_performance_analyza_v1.md` | 02_ANALYZY/01_portfolio_audit/ | analýza | SYSTEQ performance analýza (přesunuto z 01_positioning, Q3) | 8/10 |
| PA08 | `roadmap_github_v2.md` | 02_ANALYZY/01_portfolio_audit/ | plán | GitHub roadmap v2 (přesunuto z 00_STRATEGIE, Q3) | 8/10 |

> PA01/PA04/PA05 v1 generace archivovány v `02_ANALYZY/01_portfolio_audit/_ARCHIVE/` (superseded v2).

### 06_konkurence_a_trh — Tržní srovnání

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| KT06 | `market_research_stack_conversion.md` | 02_ANALYZY/06_konkurence_a_trh/ | analýza | Konvertovatelnost stacku na české výrobní SME (VCF parser, KB, Streamlit, GCP) | 8/10 |
| KT07 | `KANNABIS_CULTIVATION_TOOLS_EVALUATION_2026-09-07.md` | 02_ANALYZE/06_konkurence_a_trh/ | report | Qualifikovaná evaluace 12 cannabis cultivation tools vs TEMP_KULTURA_DB — 6-os porovnání, EROI zhodnocení, doporučení | 9/10 |
| KT08 | `OUTPOST_HARDWARE_CONVERGENCE_ANALYSIS_2026-09-07.md` | 02_ANALYZE/06_konkurence_a_trh/ | analyza | Fyzicky dostupný HW inventory + konvergence Outpost IoT Hub → TEMP_KULTURA_DB crop science engine ($0 new HW) | 10/10 |

> Přesunuto z 00_STRATEGIE/02_karierni_targety (Bod 3, 2026-08-15). KT07: 2026-09-07 cannabis tools market research. KT08: 2026-09-07 hardware convergence analysis — ESP32/ESP8266 sensor network → crop science pipeline.

### 07_CV_automatizace — CV automatizace (YOLO11, small models)

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| CVA01 | `CV_YOLO11_ADOPTION_ASSESSMENT_v1.md` | 02_ANALYZY/07_CV_automatizace/ | analýza | YOLO11 adopční assessment pro CV automatizaci | 8/10 |
| CVA02 | `SMALL_MODELS_CV_ASPIRACNI_PROJEKTY_v1.md` | 02_ANALYZY/07_CV_automatizace/ | plán | Aspirační projekty small models CV | 7/10 |

### 04_chess — Chess analýzy, lichess-analyzer pipeline

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| CH02 | `chess_mcp_strategy_v1.md` | 02_ANALYZY/02_chess/ | strategie | Strategic plan lichess-analyzer — 17 tools, FSRS SRS engine Phase 5 | 9/10 |
| CH03 | `ANALYZA_OPONENTA_anonymni_101_her_2026-08-02.md` | 02_ANALYZY/02_chess/ | analýza | Opponent pool 101 her — anonymní | 8/10 |
| CH04 | `COMPARISON_CpEDieiZ_before_after_D2D3D4_2026-08-03.md` | 02_ANALYZY/02_chess/ | analýza | Srovnání před/po pipeline opravách | 7/10 |
| CH05 | `DEEP_DIVE_lichess_Qh4_halucinace_2026-08-03.md` | 02_ANALYZY/02_chess/ | analýza | Deep dive Qh4 halucinace | 7/10 |
| CH06 | `DEGRADACE_HALLUCINACE_lichess_2026-08-03.md` | 02_ANALYZY/02_chess/ | analýza | Degradace/halucinace lichess analýzy | 8/10 |
| CH07 | `HALUCINACE_BASE_MODEL_lichess_single_game_2026-08-03.md` | 02_ANALYZY/02_chess/ | analýza | Halucinace base modelu single game | 7/10 |
| CH08 | `OPRAVA_ANALYZE_POSITION_multipv_2026-08-03.md` | 02_ANALYZY/02_chess/ | report | Oprava analyze_position multipv | 8/10 |
| CH09 | `PLAN_OPRAVY_pipeline_determinismus_2026-08-03.md` | 02_ANALYZY/02_chess/ | plán | Plán oprav determinismu pipeline | 8/10 |
| CH10 | `RETENEZEC_PRICIN_pipeline_nedeterminismus_2026-08-03.md` | 02_ANALYZY/02_chess/ | analýza | Retenční analýza příčin nedeterminismu | 8/10 |
| CH11 | `SUMMARY_D2_D3_D4_opravy_2026-08-03.md` | 02_ANALYZY/02_chess/ | report | Souhrn D2-D4 oprav | 7/10 |
| CH12 | `SUMMARY_oprava_pipeline_iterace_2026-08-03.md` | 02_ANALYZY/02_chess/ | report | Souhrn pipeline iterace | 7/10 |

> CH01 `player_pattern_library_v1.json` — kanon v 04_KNOWLEDGE_BASE/02_chess/.

### 03_kodove_analyzy — Architektonické analýzy a audity kódu

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| KA01 | `SYSTEQ_VCF_STACK_ANATOMY_V2.md` | 02_ANALYZY/03_kodove_analyzy/ | analýza | V2 nezávislá de novo oponentura VCF stacku — 18 issues, cílená architektura, 3-fázový refaktoring, upsell tabulka (V1 archivována) | 10/10 |
| KA02 | `vcf_optimizer_analytic_engine.md` | 02_ANALYZY/03_kodove_analyzy/ | strategie | Vector 1 — pre-production analytický engine (material yield, time/cost, defect prediction) (441 ř.) | 10/10 |
| KA03 | `vcf_compiler_architektura_deepdive.md` | 02_ANALYZY/03_kodove_analyzy/ | analýza | Vector 2 — byte-level writer architektura, dependencies, ACI kalibrace, EROI (473 ř.) | 10/10 |
| KA04 | `VCF_compiler_dopad_analyza_v2.md` | 02_ANALYZY/03_kodove_analyzy/ | analýza | Dopad VCF kompilátoru na B2B vyjednávání — cenová politika, exkluzivita, pozice | 8/10 |

### 04_workspace_audit — Meta analýzy workspace

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| WA01 | `SEMANTICKA_ANALYZA_METADOKUMENTACE_2026-08-01.md` | 02_ANALYZY/04_workspace_audit/ | analýza | Sémantická analýza metadokumentace | 9/10 |
| WA02 | `KORELACE_STRUKTURY_KB_2026-08-15.md` | 02_ANALYZY/04_workspace_audit/ | analýza | Korelace struktury KB s obsahem — duplicity registrace, kolize čísel, rozptýlenost témat | 9/10 |
| WA03 | `DE_NOVO_SEMANTICKY_AUDIT_STRUKTURY_KB_2026-08-15.md` | 02_ANALYZY/04_workspace_audit/ | analýza | De novo audit struktury — mis-files ×14, kolize ×4, skill acquisition řetězec, návrh přesunů | 9/10 |
| WA04 | `SQL_KANDIDATI_IMERZE_2026-08-15.md` | 02_ANALYZY/04_workspace_audit/ | analýza | Cross-repo audit SQL kandidátů pro imerzní adopci — 4 silní + 4 střední, posloupnost scrapers→linkedin→lichess | 8/10 |
| WA05 | `NASTROJOVY_AUDIT_dev_notebook_2026-10-22.md` | 02_ANALYZY/04_workspace_audit/ | audit | Nástrojový audit notebooku — delta vs P06 (T1 PIN hotovo), headless osa GUI aplikací, mezery P1/P2 | 8/10 |

### 05_mcp_jobs — MCP-Jobs analýzy a audity

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| MJ01 | `srovnani_architektur_mcp_vs_scrapers_2026-07-31.md` | 02_ANALYZY/05_mcp_jobs/ | report | Architektonické srovnání MCP-Jobs vs legacy scrapers — výkon, průniky, doporučení | 9/10 |
| MJ02 | `DE_NOVO_AUDIT_public_ready_2026-08-01.md` | 02_ANALYZY/05_mcp_jobs/ | audit | Kanonický de novo audit MCP-Jobs — syntéza celého auditního řetězce | 10/10 |
| MJ03 | `PHASE09_HOTFIX_MCP-jobs_2026-08-01.md` | 02_ANALYZY/05_mcp_jobs/ | report | Phase 09 hotfix — F1-F4 + F7/F8/F9/F18, 125/125 testů | 9/10 |

### 08_incident_analyzy — Analýzy kritických incidentů agentních LLM

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| IN01 | `INCIDENT_ANALYZA_02_AGENTNI_DESTRUKCE_METEO_2026-08-25.md` | 02_ANALYZY/08_incident_analyzy/ | postmortem | Incident #2 — neautorizovaná destrukce Meteo_scraper_SQL/docs (longitudinální data), kauzální řetězec L1-L6, gap analýza mitigací z incidentu #1, návrh P84-P89 | 10/10 |

---

## 03_PROVOZ — Provozní dokumenty, emaily, kontrakty

### 00_komunikace — Emaily, call transkripty

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| M01 | `Emaily_ondra_moodpasta.txt` | B2B/ | emaily | E-mailová komunikace Moodpasta | 6/10 |
| M02 | `call_transkript_sousek_sehnal_moodpasta.txt` | B2B/Technicke_zadani_moodpasta/ | transkript | Call s klientem | 7/10 |
| M03 | `call_transkript_sousek_sehnal_moodpasta.json` | B2B/Technicke_zadani_moodpasta/ | transkript | Strukturovaný přepis hovoru | 7/10 |
| M04 | `summary.txt` | B2B/Technicke_zadani_moodpasta/ | summary | Shrnutí jednání | 6/10 |
| M05 | `appendix_moodpasta.md` | KB (tento repo) | analýza | Analýza emailové komunikace, delta oproti technickému zadání, aktualizované verdikty, akční checklist | 9/10 |

### 01_projekty — Technická zadání, PoC dokumentace

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| T01 | `Technicke_zadani_Parser_Ondra_Sousek.docx.pdf` | B2B/Technicke_zadani_moodpasta/ | zadání | Technické zadání parseru (pouze lokálně) | 7/10 |
| T02 | `technicke_zadani_Moodpasta.md` | KB (tento repo) | GT zadání | RAG-ready přepis PDF + sémantická normalizace z 3 preview (GPT, Grok, DS4) + cenové varianty | 10/10 |
| T03 | `GROUND_TRUTH_SYSTEQ_MOODPASTA_2026-06-23.md` | B2B/Technicke_zadani_moodpasta/ | ground truth | Ground truth pro Moodpasta projekt | 8/10 |
| T04 | `README.md` | B2B/Technicke_zadani_moodpasta/ | readme | README technického zadání | 6/10 |
| T05 | `.ai_state.json` | B2B/Technicke_zadani_moodpasta/ | stav | AI stav projektu | 5/10 |
| T06 | `preview_ds4.json` | B2B/Technicke_zadani_moodpasta/ | preview | DeepSeek V4 preview | 5/10 |
| T07 | `preview_gpt.txt` | B2B/Technicke_zadani_moodpasta/ | preview | GPT preview — sémantická normalizace | 5/10 |
| T08 | `preview_grok.txt` | B2B/Technicke_zadani_moodpasta/ | preview | Grok preview — cenový odhad | 5/10 |
| T09 | `oponentura_moodpasta_2026-06-25.docx` | B2B/Technicke_zadani_moodpasta/ | oponentura | Oponentský posudek — komplexní revize (pouze lokálně) | 7/10 |
| T10 | `executive_summary_moodpasta.md` | KB (tento repo) | executive summary | 1-stránkový přehled pro Františka — stav, nabídka, timeline, exkluzivita, next steps | 9/10 |

### 02_business — B2B hodnota, cenotvorba, NDA

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| B01 | `VCF_Parser_SYSTEQ_bussiness_value.json` | B2B/ | hodnota | Business value VCF parseru | 8/10 |
| B02 | `VCF_Parser_SYSTEQ_handoff.json` | B2B/ | handoff | Handoff pro VCF parser | 7/10 |
| B03 | `VCF_Parser_SYSTEQ_narrative.md` | B2B/ | narrative | Příběh VCF parseru pro klienty | 8/10 |
| B04 | `CEO_CTO_HOWTO_v1.3.pdf` | B2B/ | guide | Jak komunikovat s CEO/CTO (pouze lokálně) | 6/10 |
| B05 | `cenova_metodika_moodpasta.md` | KB (tento repo) | metodika | Cenová metodika + inference náročnosti + strategie pro první B2B zakázku | 10/10 |

---

## 04_KNOWLEDGE_BASE — Doménová znalost

> **Stav k 2026-08-01 (trimming F1-F3):** 25 → 10 souborů v modulu, 14 archivováno (viz _ARCHIVE X07-X20), 2 přesunuty mimo modul (CI → 01_METODIKY/05_testing, metodika Mikolov → 05_EPISTEMIKA/00_kompresni_realismus). Implementace dle TRIMMING_PLAN_04_KNOWLEDGE_BASE_2026-08-01.md (01_METODIKY/).

### 00_CNC_CAM — CNC zpracování, CAM software

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| NC01 | `KNOWLEDGE_CORPUS_VCUTWORKS_LIGHTBURN.md` | KB/technologie_plotr_moodpasta/ | corpus | GT binárního formátu (offset mapy, 74B segmenty, paleta) | 9/10 |
| NC02 | `ONTOLOGIE_PET_FELT_RAG_v4.0.md` | merge (F2, 2026-08-01) | ontologie | Kanonický registr PET felt domény — materiál, f-kódy, V-cut, RULE_*, dílna (supersedes 3 soubory) | 9/10 |
| NC03 | `DEFECT_CATALOG_V1.md` | KB/technologie_plotr_moodpasta/ | katalog | Katalog defektů + paleta overlay V1-V13 (komprimováno F3: §9-10 odstraněny) | 7/10 |
| NC04 | `High-SNR_knowhow_ML_methodology.json` | KB/technologie_plotr_moodpasta/ | metodika | Deterministická pravidla DET_* — fyzikální constrainty | 8/10 |

### 01_MCP — MCP servery, postmortem

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| MCP01 | `MCP_GROUND_TRUTH_postmortem_agregovany_v2.md\ | tento repo | postmortem | Jediný zdroj pravdy postmortemů (GT-001..152 + GT-GCP-001..005, 155 záznamů, 127 pravidel P1–P130+P-GCP-01..05); superseded 4 pitevní knihy + 2 strategie + v1 (dedup, komprese −35 %) | 9/10 |
| MCP02 | `Hluboky_ponor_do_rezerv_Frontiery_vyvoje_MCP_serveru_v1.md` | tento repo | akční plán | Komprimovaný 3-týdenní plán rezerv MCP vývoje (F3; plná verze v git historii) | 5/10 |
| MCP03 | `GT_RETRIEVAL_DB_UPDATE_PRINCIPLES.md` | 04_KNOWLEDGE_BASE/01_MCP/ | metodika | Invarianty INV-1..INV-10, epistemický rámec F1–F7, workflow W1–W8, screening a harvest prompt pro aktualizaci GT retrieval DB (nástroje `gt_update_guide` + `gt_epistemic_rules` v mcp-retrieval) | 9/10 |

### 01_reverse_engineering — RE case studies, binární formáty

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| RE01 | `RE_CASE_STUDY_VCUTWORKS_LIGHTBURN_v2.md` | 04_KNOWLEDGE_BASE/01_reverse_engineering/ | case study | 29denní empirická kronika RE | 10/10 |
| RE02 | `RE_Methodology.md` | 04_KNOWLEDGE_BASE/01_reverse_engineering/ | metodika | Obecná RE metodologie | 8/10 |
| RE03 | `GROUND_TRUTH_VCF_PARSER_ORIGIN_V1.0.json` | 04_KNOWLEDGE_BASE/01_reverse_engineering/ | ground truth | Ontologický GT vzniku parseru — replikace 4× (deklarace níže) | 8/10 |

### 02_chess — Pattern library

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| CH01 | `player_pattern_library_v1.json` | 04_KNOWLEDGE_BASE/02_chess/ | kánon | 17 patternů pro lichess-analyzer (chess_pattern_v5 import) | 8/10 |

### 03_CV_AUTOMATION — YOLO11, garden monitor

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| CA01 | `YOLO11_GARDEN_MONITOR_GLOSSARY_KONCEPT_v1.md` | 04_KNOWLEDGE_BASE/03_CV_AUTOMATION/ | glossary | Koncept garden monitor glossary (YOLO11) | 7/10 |

### 04_ELEKTRO — Off-grid elektro, kvalifikace, GT instalace

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| EL01 | `KVALIFIKACE_ELEKTRO_AGREGACE_2026-09-04.md` | 04_KNOWLEDGE_BASE/04_ELEKTRO/ | kvalifikace | Agregace elektro kvalifikace — co lze inferovat vs. co chybi (vyhl. 50 gap) | 9/10 |
| EL02 | `OUTPOST_ELEKTRO_GT_stav_2026-09-23.md` | 04_KNOWLEDGE_BASE/04_ELEKTRO/ | ground truth | GT Outpost elektro pred revizi + inventura + fotoproanalyza + provizorni AC + G14/G15 + spatial §1.1 uzavreni U1-U9, 9,31 m² + §2.3 FAULT 02 tahak (v1.9) | 10/10 |
| EL03 | `OUTPOST_ELEKTRO_INFRASTRUKTURA.md` | 04_KNOWLEDGE_BASE/04_ELEKTRO/ | ground-truth (zivy kanon) | Zivy kanon EL layeru objektu — topologie, registr EL-DEV-01..07, zdravi menice POW-HVM FAULT 02, monitoring T01-T07, rizika do zimy; neni datovaný snapshot (P4 neplati) | 10/10 |

### Replikace (cross-repo, deliberate — žádná akce)

| Soubor | Výskyty | Status |
|--------|---------|--------|
| `GROUND_TRUTH_VCF_PARSER_ORIGIN_V1.0.json` (MD5 5252AF…) | 4×: KB + vcf_integrace + vcf_parser_b2b + web_integrace_systeq/docs | Runtime závislosti rep — deliberate replikace |
| `VCF_Reverse_Engineering_Inference_Workflow_2026.md` (MD5 DC5F06…) | 2×: KB/01_METODIKY + Vcf-compiler/docs | Repo zrcadlí kanon |

---

## 05_EPISTEMIKA — Kognitivní rámce, modely reality

### 00_kompresni_realismus — Mikolov, ontologie, manifesty

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| E01 | `Sousek_Manifest_kompresniho_realismu.json` | KB/ + B2B/ | manifest | Hlavní manifest kompresního realismu | 9/10 |
| E02 | `Sousek_Manifest_kompresniho_realismu_v1.1.json` | 05_EPISTEMIKA/00_kompresni_realismus/ | manifest | Aktualizovaná verze manifestu | 9/10 |
| E03 | `Mikolov_Manifest.md` | KB/ | manifest | Tomas Mikolov — komprese reality | 8/10 |
| E04 | `Mikolov_Sousek_prunik.md` | KB/ | analýza | Průnik myšlení Mikolov × Sousek | 8/10 |
| E05 | `ontologie_kompresnich_modelu_reality.md` | KB/ | ontologie | Ontologie modelů reality | 8/10 |
| E06 | `ontologie_kompresnich_modelu_reality_appendix.md` | 05_EPISTEMIKA/00_kompresni_realismus/ | appendix | Dodatek k ontologii | 7/10 |
| E07 | `Od_Kompresniho_Realismu_k_Biologicke_Neuro-Architekture.md` | 05_EPISTEMIKA/00_kompresni_realismus/ | esej | Přechod KR k neuro-architektuře | 7/10 |
| E08 | `Kognitivní neuro-architektura_ Mozek jako geometrický procesor.txt` | KB/ | esej | Mozek jako geometrický procesor | 8/10 |
| E09 | `Brain as a Geometric Processor - Appendix v1.1 (Thermodynamic Upgrade).md` | 05_EPISTEMIKA/00_kompresni_realismus/ | appendix | Termodynamický upgrade GP | 7/10 |
| E10 | `brain_geometric_processor_summary_v2.1.md` | 05_EPISTEMIKA/00_kompresni_realismus/ | summary | Shrnutí GP teorie | 8/10 |
| E11 | `emergentni_prostor_esej.json` | 05_EPISTEMIKA/00_kompresni_realismus/ | esej | Emergentní prostor | 6/10 |
| E12 | `Tomas_Mikolov_High-SNR_knowhow_komprese_reality.md` | 05_EPISTEMIKA/00_kompresni_realismus/ | esej | High-SNR know-how komprese | 8/10 |
| E13 | `Kognitivni_neuro-architektura_Mozek_jako_geometricky_procesor.md` | 05_EPISTEMIKA/00_kompresni_realismus/ | esej | Mozek jako geometrický procesor | 8/10 |
| E14 | `Kompresni_modelovani_v_praxi_synteza_v1.md` | 05_EPISTEMIKA/00_kompresni_realismus/ | syntéza | Kompresní modelování v praxi | 7/10 |
| E15 | `metodika_pro_vyvoj_nastroju_prumyslove_automatizace.json` | 05_EPISTEMIKA/00_kompresni_realismus/ | metodika | Metodika vývoje nástrojů průmyslové automatizace | 8/10 |
| E17 | `COMPRESSION_PATTERN_METHOD_v1.0.md` | 05_EPISTEMIKA/00_kompresni_realismus/ | metodika | CPM — operační implementace KR: tvorba + kalibrace patternů (LLM + deterministická pipeline) | 8/10 |

> E16 `Falsifikacni_test_single_game_discovery_v1.md` přesunut do 01_METODIKY/05_testing (MT05), 2026-08-15.

### 01_kalibracni_matice — LLM routing, model analysis

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| KM01 | `kalibracni_matice.json` | 05_EPISTEMIKA/01_kalibracni_matice/ | kalibrace | Hlavní kalibrační matice v3.0 | 9/10 |
| KM02 | `LLM_routing.txt` | KB/ | routing | LLM routing podle domény | 8/10 |
| KM03 | `LLM free models.txt` | KB/ | seznam | Seznam free LLM modelů | 6/10 |
| KM04 | `OpenRouter_Model_Analysis_v2.md` | KB/ | analýza | Analýza OpenRouter modelů v2 | 7/10 |
| KM05 | `OpenRouter_Model_Analysis_v3.md` | 05_EPISTEMIKA/01_kalibracni_matice/ | analýza | Analýza OpenRouter modelů v3 | 7/10 |
| KM06 | `LLM_free_models.md` | 05_EPISTEMIKA/01_kalibracni_matice/ | seznam | Seznam free LLM modelů (repo kopie) | 6/10 |
| KM07 | `LLM_routing.md` | 05_EPISTEMIKA/01_kalibracni_matice/ | routing | LLM routing podle domény (repo kopie) | 8/10 |
| KM08 | `Free_LLM_openrouter.txt` | 05_EPISTEMIKA/01_kalibracni_matice/ | katalog | Free LLM modely na OpenRouter (přesunuto z 00_agentni_prace, Q3) | 6/10 |
| KM09 | `BENCHMARK_FREE_TIER_LLM_2026-10-17.md` | 05_EPISTEMIKA/01_kalibracni_matice/ | analýza | Benchmark 4 free-tier modelů (deepseek/glm/mimo/longcat) na T1–T4; routing doporučení | 9/10 |

### 02_agentni_pravidla — Bezpečnostní protokoly, guardrails

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| G01 | `EPISTEMICKE-PRAVIDLA-AGENTNI-PRACE.md` | KB/ | protokol | Hlavní bezpečnostní protokol | 10/10 |
| G02 | `HANDOFF_COMPACT.md` | KB/ | handoff | Handoff pro agentní synchronizaci | 9/10 |
| G03 | `AGENTS.md` (tento repo) | — | protokol | Pravidla pro agentní přístup k této KB | 10/10 |

### 03_kognitivni_ontologie_nastroju — hranice nástrojové gramotnosti

| # | Soubor | Zdroj | Typ | Účel | EROI |
|---|--------|-------|-----|------|------|
| E18 | `IT_gramotnost_hranice_SQL_databazi_2026-08-15.md` | 05_EPISTEMIKA/03_kognitivni_ontologie_nastroju/ | esej | Hranice IT gramotnosti vs SQL/DB — dvě vrstvy (query vs ops), ontologický šok, transfer | 8/10 |
| E19 | `POSTGRESQL_ontologie_epistemika_2026-08-18.md` | 05_EPISTEMIKA/03_kognitivni_ontologie_nastroju/ | esej | Fundamentální ontologie + epistemické pasti PostgreSQL (NULL, MVCC, EXPLAIN ANALYZE, unknown unknowns) | 8/10 |

---

## _ARCHIVE — Low-SNR / superseded artefakty

| # | Soubor | Původní umístění | Důvod archívace |
|---|--------|-----------------|-----------------|
| X01 | `one_pager_CV_v1.0.md` | B2B/CV/ | Superseded redesigem CV |
| X02 | `reame.md_git_analyza.txt` | B2B/ | Raw data, ne strukturovaný artefakt |
| X03 | `AMORALNI_ANALYZA_MOODPASTA.md` | B2B/ | Single-use, limited future value |
| X04 | `chronicles_json_dev_sprint_2025_2026_v1.1.json` | B2B/ | Dev sprint chronicle — historický záznam |
| X05 | `KRONIKA PROFESNÍHO VÝVOJE AUTORA.txt` | B2B/ | Osobní kronika, nízká provozní hodnota |
| X06 | `SYSTEQ_VCF_STACK_ANATOMY_V1.md` | 02_ANALYZY/03_kodove_analyzy/ | Superseded V2 — V2 obsahuje všech 11 V1 issue + 7 nových nálezů |
| X07 | `Dokumentace_Zpracovani_PET_Feltu_v1.0.2.docx` | 04_KNOWLEDGE_BASE/00_CNC_CAM/ | Binární duplikát MD verze (546 KB), non-RAG (F1) |
| X08 | `Dokumentace_Zpracovani_PET_Feltu_v1.0.2.md` | 04_KNOWLEDGE_BASE/00_CNC_CAM/ | Merged do ONTOLOGIE_PET_FELT_RAG_v4.0 (F2) |
| X09 | `Znalostní báze a produkční ontologie_ CNC zpracování PET feltu (v3.2).md` | 04_KNOWLEDGE_BASE/00_CNC_CAM/ | Merged do ONTOLOGIE v4.0 — konfliktní registr barev nahrazen f-kódy (F2) |
| X10 | `KB_moduly_RAG_v1.0.md` | 04_KNOWLEDGE_BASE/00_CNC_CAM/ | Merged do ONTOLOGIE v4.0 (F2) |
| X11 | `DXF_PREDICTIVE_PARSER_METHODOLOGY.md` | 04_KNOWLEDGE_BASE/00_CNC_CAM/ | BLUEPRINT plán, části implementovány (F1) |
| X12 | `SEVERITY_OVERLAY_WARNINGS_DESIGN.md` | 04_KNOWLEDGE_BASE/00_CNC_CAM/ | PoC superseded paletou V1-V13 v DEFECT_CATALOG (F1) |
| X13 | `technicky_stav_vyvoje_operacni_jadro.md` | 04_KNOWLEDGE_BASE/00_CNC_CAM/ | Transient snapshot 19.6.2026 (F1) |
| X14 | `sdilena_pitevni_kniha_mcp.md` | 04_KNOWLEDGE_BASE/01_MCP/ | Superseded GT (F1) |
| X15 | `linkedin_mcp_pitevni_kniha_v1.md` | 04_KNOWLEDGE_BASE/01_MCP/ | Superseded GT (F1) |
| X16 | `mcp_jobs_pitevni_kniha_v1.md` | 04_KNOWLEDGE_BASE/01_MCP/ | Superseded GT (F1) |
| X17 | `MCP_komplexni_analyza_a_strategie_v1.md` | 04_KNOWLEDGE_BASE/01_MCP/ | Superseded GT (F1) |
| X18 | `MCP_practical_workflow_guide_v1.md` | 04_KNOWLEDGE_BASE/01_MCP/ | Zastaralé tool názvy (F1) |
| X19 | `player_patterns_Systeq_2026-07-18.json` | 04_KNOWLEDGE_BASE/02_chess/ | Ephemeral výstup match_patterns (F1) |
| X20 | `player_patterns_Systeq_2026-07-19.json` | 04_KNOWLEDGE_BASE/02_chess/ | Ephemeral výstup match_patterns (F1) |
| X21 | `OpenRouter_Model_Analysis_v2.md` | 05_EPISTEMIKA/01_kalibracni_matice/ | Superseded v3 (F2) |
| X22 | `Sousek_Manifest_kompresniho_realismu_KB.json` | 05_EPISTEMIKA/00_kompresni_realismus/ | Superseded v1.1 Hardened B2B (F2) |
| X23 | `ontologie_kompresnich_modelu_reality.md` | 05_EPISTEMIKA/00_kompresni_realismus/ | Superseded appendix — final RAG verze (F2) |
| X24 | `synteticky_report_analyza.md` (B2B originál) | B2B/linkedin_analyzy/ | B2B originál zůstává; repo generace = `synteticky_report_2026-07-17.md` (L01) |
| X25 | CV ×4: `CV_Ondrej_Sousek_B2B_onepager(.en).md`, `CV_Ondrej_Sousek_redesign.md`, `Sousek_CV_portfolio_cs.md` | 01_METODIKY/02_CV_a_profil/ | Superseded číslovanou sadou 01-07 (F2) |
| X26 | Chess ×4: `chess_diagnosis_07-18/07-19`, `chess_self_analysis_baseline_04`, `aspirational_patterns_from_47games` | 02_ANALYZY/02_chess/ | Transient dev artefakty; kanon = player_pattern_library_v1 (F3) |
| X27 | MCP-Jobs řetězec ×7: CROSS_AUDIT_HANDOFF, CROSS_AUDIT_v1, FIX_BALIK, dif_analyza, evaluace, semanticka_analyza, srovnani_er | 02_ANALYZY/05_mcp_jobs/ | Per-iterace; kanon = DE_NOVO + srovnani_architektur + PHASE09 (F3) |
| X28 | `FIX_REPORT_batch_pipeline_timeout.md`, `linkedin_mcp_deep_dive_dev_notes.md` | 02_ANALYZY/00_linkedin/ | Dev notes, work-process (F3) |
| X29 | Workspace audit ×3: META_ANALYZA_dev_workflow, free_tier_llm_katalog, optimalizace_high_eroi_plan | 02_ANALYZY/04_workspace_audit/ | Work-process (F3) |
| X30 | `2026-07-20_semanticka_analyza_artefakty_v1-vs-mcp.md` | 05_EPISTEMIKA/ | Meta analýza artefaktů (F3) |
| X31 | `GitHub_portfolio_dev_workflow.json` | 01_METODIKY/00_agentni_prace/ | Dev workflow (F3) |
| X32 | Synteticky snapshoty ×6: synteticky/synthetic_report 07-09/15/16 (md+json) | 02_ANALYZY/00_linkedin/ | Starší generace; kanon = 07-17 (F4) |
| X33 | `05_full-CV_CZ.md` (předchozí generace) | 01_METODIKY/02_CV_a_profil/ | Superseded v2 s portfolio daty 08/2026 (P4) |
| X34 | `06_full-CV_EN.md` (předchozí generace) | 01_METODIKY/02_CV_a_profil/ | Superseded v2 s portfolio daty 08/2026 (P4) |

---

## Nově vytvořené artefakty (iterační syntézou po init migraci)

Artefakty, které **nevznikly migrací z B2B/KB zdrojů**, ale byly vytvořeny iterační syntetickou prací nad již existujícím repozitářem.

| # | Soubor | Lokace | Typ | Vznik | EROI |
|---|--------|--------|-----|-------|------|
| N01 | `GROUND_TRUTH_aktualni_stav_2026-06-25.md` | `00_STRATEGIE/00_manifesty/_ARCHIVE/` | ground truth | 25. 6. 2026 | — |
| N02 | `VCF_Reverse_Engineering_Inference_Workflow_2026.md` | `01_METODIKY/01_reverse_engineering/` | návrh | 26. 6. 2026 | 10/10 |
| N04 | `SYSTEQ_VCF_STACK_ANATOMY_V2.md` | `02_ANALYZY/03_kodove_analyzy/` | analýza | 25. 6. 2026 | 10/10 |
| N05 | `appendix_moodpasta.md` | `03_PROVOZ/00_komunikace/` | analýza | 25. 6. 2026 | 9/10 |
| N07 | `technicke_zadani_Moodpasta.md` | `03_PROVOZ/01_projekty/` | GT zadání | 24. 6. 2026 | 10/10 |
| N08 | `cenova_metodika_moodpasta.md` | `03_PROVOZ/02_business/` | metodika | 25. 6. 2026 | 10/10 |
| N09 | `SYSTEQ_VCF_STACK_ANATOMY_V1.md` | `_ARCHIVE/` | archive | 25. 6. 2026 | — |
| **N10** | **`R&D_evoluce_portfolia_03_2026-07_2026_v2.md`** | **`02_ANALYZY/01_portfolio_audit/`** | **report** | **3. 7. 2026 (v2 15. 8.)** | **10/10** |
| **N11** | **`vcf_optimizer_analytic_engine.md`** | **`02_ANALYZY/03_kodove_analyzy/`** | **strategie** | **3. 7. 2026** | **10/10** |
| **N12** | **`vcf_compiler_architektura_deepdive.md`** | **`02_ANALYZY/03_kodove_analyzy/`** | **analýza** | **3. 7. 2026** | **10/10** |
| **N13** | **`linkedin_mcp_pipeline_architektura_v1.md`** | **`02_ANALYZY/00_linkedin/`** | **architektura** | **5. 7. 2026** | **9/10** |
| **N14** | **`github_portfolio_analysis_v2.md`** | **`02_ANALYZY/01_portfolio_audit/`** | **audit** | **7. 7. 2026 (v2 15. 8.)** | **9/10** |
| **N20** | **`linkedin_mcp_roadmap_v2.md`** | **`02_ANALYZY/00_linkedin/`** | **roadmapa** | **8. 7. 2026** | **8/10** |
| **N21** | **`ARCHITEKTURA_KB_2026-08-01.md`** | **`_ARCHIVE/01_METODIKY/00_procesy/`** | **governance** | **1. 8. 2026** | **10/10 (archivováno 15. 8. — redundantní, nahrazena de novo auditem)** |
| **N22** | **`SEMANTICKA_ANALYZA_METADOKUMENTACE_2026-08-01.md`** | **`02_ANALYZY/04_workspace_audit/`** | **analýza** | **1. 8. 2026** | **9/10** |
| **N23** | **`KORELACE_STRUKTURY_KB_2026-08-15.md`** | **`02_ANALYZY/04_workspace_audit/`** | **analýza** | **15. 8. 2026** | **9/10** |
| **N24** | **`ADOPCNI_METODOLOGIE_2026_v1.md`** | **`01_METODIKY/04_skill_acquisition/`** | **metodika** | **15. 8. 2026** | **9/10** |
| **N25** | **`SKILL_GAPS_ROZBOR_Q3_2026_v2.md`** | **`01_METODIKY/04_skill_acquisition/`** | **analýza** | **15. 8. 2026** | **9/10** |
| **N26** | Chess analýzy ×11 (lichess-analyzer pipeline) | `02_ANALYZY/02_chess/` | analýza | 2.–3. 8. 2026 | 7-9/10 |
| **N27** | CV automatizace ×2 (YOLO11, small models) | `02_ANALYZY/07_CV_automatizace/` | analýza | 8/2026 | 7-8/10 |
| **N28** | **`SQL_KANDIDATI_IMERZE_2026-08-15.md`** | **`02_ANALYZY/04_workspace_audit/`** | **analýza** | **15. 8. 2026** | **8/10** |
| **N29** | **`NASTROJOVY_AUDIT_dev_notebook_2026-10-22.md`** | **`02_ANALYZY/04_workspace_audit/`** | **audit** | **22. 10. 2026** | **8/10** |

> N01 superseded S08 (GROUND_TRUTH_aktualni_stav_2026-08-06.md — kanon). N10/N14 → v2 generace (v1 v _ARCHIVE).

**Celkem v tabulce:** 24 aktivních artefaktů (+ 7 archivovaných: N03, N06, N15-N19) | vytvořeno 24. 6.–22. 10. 2026

---

## Rychlé vyhledávání podle tagů

| Tag | Kde hledat |
|-----|------------|
| `eroi`, `priorita`, `plan` | `00_STRATEGIE/01_positioning/` |
| `linkedin`, `trh`, `analyza`, `mcp_pipeline` | `02_ANALYZY/00_linkedin/` |
| `manifest`, `komprese`, `realismus` | `05_EPISTEMIKA/00_kompresni_realismus/` + `00_STRATEGIE/00_manifesty/` |
| `cv`, `profil` | `01_METODIKY/02_CV_a_profil/` |
| `cnc`, `cam`, `plotr`, `pet_felt` | `04_KNOWLEDGE_BASE/00_CNC_CAM/` |
| `reverse_engineering`, `re`, `vcf` | `04_KNOWLEDGE_BASE/01_reverse_engineering/` + `01_METODIKY/01_reverse_engineering/` |
| `llm`, `model`, `routing`, `openrouter` | `05_EPISTEMIKA/01_kalibracni_matice/` |
| `agent`, `bezpecnost`, `guardrail` | `05_EPISTEMIKA/02_agentni_pravidla/` + `01_METODIKY/00_agentni_prace/` |
| `moodpasta`, `klient` | `03_PROVOZ/00_komunikace/` + `03_PROVOZ/01_projekty/` |
| `b2b`, `hodnota`, `cenotvorba` | `03_PROVOZ/02_business/` |
| `audit`, `github`, `portfolio` | `02_ANALYZY/01_portfolio_audit/` |
| `analyza`, `kod`, `architektura`, `vcf` | `02_ANALYZY/03_kodove_analyzy/` |
| `mcp_jobs`, `pipeline`, `cross_audit`, `handoff` | `02_ANALYZY/05_mcp_jobs/` |
| `skill`, `gap`, `konkurence`, `trh`, `acquisition` | `01_METODIKY/04_skill_acquisition/` + `02_ANALYZY/06_konkurence_a_trh/` |
| `gt_pravidla`, `web`, `produkt`, `epistemika` | `00_STRATEGIE/03_web_GT_pravidla/` |
| `chess`, `lichess`, `stockfish`, `pattern`, `fsrs`, `srs` | `02_ANALYZY/02_chess/` + `04_KNOWLEDGE_BASE/02_chess/` |
| `cv_automation`, `yolo11`, `small_models` | `02_ANALYZY/07_CV_automatizace/` |
| `workspace`, `meta`, `struktura`, `korelace` | `02_ANALYZY/04_workspace_audit/` |
| `sql`, `databaze`, `gramotnost`, `ontologie` | `05_EPISTEMIKA/03_kognitivni_ontologie_nastroju/` |
| `elektro`, `offgrid`, `FVE`, `LFP`, `jistenie`, `outpost_revize` | `04_KNOWLEDGE_BASE/04_ELEKTRO/` |
| `sql`, `imerze`, `adopce`, `kandidati` | `02_ANALYZY/04_workspace_audit/` |

---

## Statistiky

| Metrika | Hodnota |
|---------|---------|
| Trackovaných souborů (repo, po trimu F1-F5 + rozšíření 08/2026 + 04_ELEKTRO 09/2026 + EL03 09/2026 + KS01 10/2026) | 95 |
| Duplicitní páry | 0 |
| Souborů v _ARCHIVE (tracked) | 7 |
| Celkem zmapovaných artefaktů (celý workspace) | ~110 |
| RAG-ready (tracked textové) | ~70 |
| Nové artefakty řádků | ~8 000 |

---

*Poslední aktualizace: 2026-10-19 (v2.5 — registrace KS01 KLIENT_SCREENING_A_PLATEBNI_PROTOKOL_v1 v 01_METODIKY/07_klient_screening_psychologie; P5 OK)*
