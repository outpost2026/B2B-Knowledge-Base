# GT Retrieval DB — principy aktualizace a harvest kandidátů

**Datum:** 2026-12-27 | **Autor:** outpost2026
**Účel:** Formalizovat invarianty, důvody a workflow pro rozšiřování/aktualizaci GT retrieval DB a pro automatizovaný harvest kandidátních dat z vývojových session.
**Verze:** 1.1 | **Stav:** Living document
**Kanonická data:** `MCP_GROUND_TRUTH_postmortem_agregovany_v2.md` (GT v25, 148 entries, 125 rules)
**Nástroj:** `mcp-retrieval` → `gt_update_guide()` vrací tento dokument rozdělený na `principles` + `harvest_prompt`; `gt_epistemic_rules()` vrací strukturovaný epistemický rámec F1–F7
**Provenance:** source-read (mcp-retrieval: `retrieval.py`, `drift.py`, `README.md`; kanon v24; `05_EPISTEMIKA/`) + formulace ISSUE autora 2026-12-27

---

## 1. Proč DB a proč principy

| Otázka | Odpověď |
|---|---|
| Co DB je | Externí komprimovaná paměť SWE praxe autora: 148 GT entries (Symptom → Root cause → Fix → P-rule) z 8 serverů. |
| Proč nemůže být v LLM | Konkrétní incidenty, root causes, fixy a P-pravidla jsou tacitní/empirická data mimo trénovací distribuci LLM. LLM je nedokáže spolehlivě rekonstruovat. |
| Proč principy | Bez nich se při každém rozšíření opakují stejné chyby: duplicity, inferovatelný balast, neozdrojované domněnky, tichý drift kanon ↔ JSONL ↔ zrcadla, ztráta dat z dlouhých session. |
| Co je výstup session | Harvest vrací **kandidáty** se screeningem, ne zápis do DB. Ztráta dat z dlouhého maratonu se řeší jejich včasným zachycením do kandidátního reportu. |
| Kdo co smí | LLM/agent = analytik a syntaktický kompilátor (navrhuje kandidáty, dělá screening, píše derived artefakty). Architekt = autor (rozhoduje, co je pravda, schvaluje zápis do kanonu). |
| Kde končí autonomie | Agent nesmí sám přidat GT entry/P-rule do kanonu bez schválení autora. Harvest produkuje kandidáty, ne zápisy. |

**Vztah k epistemice (pointer, neduplikovat):**

- `05_EPISTEMIKA/00_kompresni_realismus/` — kompresní realismus, SNR, K0 orákulum, CR > 1.
- `05_EPISTEMIKA/01_kalibracni_matice/` — role LLM jako syntaktický kompilátor; datově vázaná tvrzení.
- `05_EPISTEMIKA/02_agentni_pravidla/` — read-after-write, Gate protokol P84–P89, kompresní pravidla C1–C5.
- `05_EPISTEMIKA/03_kognitivni_ontologie_nastroju/` — metadata jako pravda, ontologie vs epistemika.

---

## 2. Invarianty aktualizace (INV-1..INV-10)

| ID | Invariant | Praktický test |
|---|---|---|
| **INV-1** | **Jediný kanon.** Měň nejdřív kanonický dokument; JSONL, rules, meta, render a zrcadla jsou deriváty. | Existuje změna v derived bez odpovídající změny v kanonu? → STOP. |
| **INV-2** | **Max SNR / non-inferabilita.** Kandidát přináší znalost, kterou LLM bez DB nemá. | „Napsal by to LLM bez této session?“ Ano → reject (`inferable`). |
| **INV-3** | **Absolutní stop GIGO.** Bez evidence není entry. Chybějící root cause/fix se značí explicitně (`not_documented` + ref), nevymýšlí se. | Má každé tvrzení evidence ref? Ne → reject nebo explicitní mezera. |
| **INV-4** | **Max kompresní poměr.** Pravidlo je v §4 jednou; entry na něj odkazuje ID. Žádné druhé znění pravidla, žádná narativní vata. | Duplicitní text v entries/rules → sloučit. Zkracuje pravidlo zkušenost? Ne → CR < 1, reject. |
| **INV-5** | **Screening před zápisem.** Každý kandidát projde `gt_search` proti katalogu; při překryvu `gt_get_entry`/`gt_list_rules`. | Chybí dotaz nebo výsledek screeningu? → kandidát je neplatný. |
| **INV-6** | **Provenance a úroveň ověření.** Nová entry má `Provenance`. `source-read` = ověřeno v kódu/artefaktu, `summary` = shrnutí s přiznanou mezerou. | Vymyšlený snippet nebo neověřené číslo → STOP. |
| **INV-7** | **Schvalovací gate.** Agent připraví kandidáty + screening; autor schvaluje zápis do kanonu, číslování a nové aliasy. | Agent zapsal do kanonu bez schválení? → porušení. |
| **INV-8** | **Deterministický build.** Kanon → extrakce/sync → JSONL/rules/meta → zrcadlo → render → markery. Reprodukovat, ne pamatovat. | Vznikl derived ruční editací? → znovu ze kanonu. |
| **INV-9** | **Verifikace před tvrzením.** Drift guard + testy + hashe + read-after-write. Metrika jen s `dataset_sha256`/`source_version`. | Bez zeleného výstupu se nic nehlásí jako hotové. |
| **INV-10** | **Žádný tichý drift.** Počty v README/SKILL/meta markerech musí sedět s daty. | Marker nebo meta nesedí? → opravit před commitem. |

---

## 3. Kandidátní data: kritéria a screening

### 3.1 Co je kandidát

| Signál ze session | Kandidát | Typický `kind` |
|---|---|---|
| Neintuitivní bug s doloženým root cause a fixem | ANO | `new_gt` |
| Oprava chybného předpokladu (ukázalo se, že mechanismus je jiný) | ANO | `new_gt` / `extend_gt` |
| Objevený kontrakt, invariant nebo guardrail (co systém nesmí) | ANO | `new_gt` + `new_rule` |
| Selhaný/opuštěný přístup s jasným poučením proč | ANO | `new_gt` |
| Platformní nebo tool-specifický quirk s reprodukcí | ANO | `new_gt` |
| Opakující se pattern napříč instancemi (N ≥ 2, komprimuje) | ANO | `new_rule` / `new_gt` |
| Doplnění dříve nedokumentovaného root cause/fixu existující entry | ANO | `extend_gt` |
| Obecná best practice, kterou LLM zná bez DB | NE — `inferable` | — |
| Domněnka bez evidence / root cause vymyšlený ze symptomu | NE — `no_evidence` | — |
| Duplicita existující GT/P (i jinými slovy) | NE — `duplicate` | — |
| Kosmetika, přejmenování, jednorázový detail bez principu | NE — `too_specific` | — |
| Šum ze session (PR, marketing, opakování zadání, dohady) | NE — `session_noise` | — |

### 3.2 Screening proti katalogu

| Výsledek `gt_search` | Verdikt | Akce |
|---|---|---|
| `matched: false` (žádný lexikální průnik) | `new_gt` / `new_rule` | pokračuj na evidence; zapiš dotaz do `screening.queries` |
| `matched: true`, stejný incident | `duplicate` | odkaz na GT-ID, nic nepřidávej |
| `matched: true`, jiný incident, stejné pravidlo | `new_gt` se stávajícím `rule_id` | pravidlo znovu nezakládej (INV-4) |
| `matched: true`, jiný mechanismus | `new_gt` + případně `new_rule` | ověř `gt_list_rules` a `gt_get_entry` pro pokrytí pravidla |
| shoda s pravidlem bez nové entry | `extend_rule` / `duplicate` | jen pokud stávající text pravidla skutečně nepokrývá princip |

Povinné screening dotazy: CZ i EN klíčová slova symptomu, technologie a mechanismu (`top_k=5`). U překryvu pravidla vždy `gt_list_rules()` / `gt_get_entry(id)`.

### 3.3 Epistemický rámec (F1–F7) — proč a kdy použít `gt_epistemic_rules()`

Kanonicita: blok mezi markery níže je zdroj pravdy pro `gt_epistemic_rules()`. Vrací účel, kdy nástroj použít, proč principy nejsou plně inferovatelné a tabulku F1–F7. Není náhrada za `gt_update_guide()` — doplňuje operační testy, které rozhodují o accept/reject/DEFER kandidáta.

<!-- epistemic-rules:start -->
**Purpose:** Poskytnout agentovi při nové analýze kandidátních záznamů srozumitelný důvod a účel: rozlišit, zda kandidát přináší trvalý informační zisk mimo LLM prior, a zabránit vzniku šumu, duplicit, GIGO a přeučení v GT retrieval DB.
**When to use:** Při každé nové analýze kandidátních záznamů (harvest) před verdiktem accept/reject a před návrhem nové entry/pravidla; po `gt_update_guide()` a před screeningem proti katalogu. Není náhrada za `gt_update_guide()`; doplňuje operační testy F1–F7.
**Why not inferable:** Obecné názvy epistemických principů jsou LLM známé, ale jejich operační testy, pořadí rozhodování a vazby na INV/C/P pravidla této retrieval DB inferovatelné nejsou; bez nich agent neví, kdy kandidáta přesunout do DEFER/REJECT a proč.
**Usage:** 1. `gt_update_guide()` (INV, workflow, harvest prompt). 2. `gt_epistemic_rules()` (F1–F7). 3. Projdi kandidáty, každý ověř F1–F7 a screeningem CZ+EN; F4 bez fixu/testu = DEFER/reject, F5 jiný incident + stejný mechanismus = reuse rule_id, F7 bez K0 a APPROVED = kandidát, ne zápis. 4. Výstup = kandidáti + rejected + screening; zápis schvaluje autor.

| # | Princip | Test | Invariant |
|---|---|---|---|
| F1 | Prior = trénovací distribuce LLM; přidaná hodnota = informační zisk mimo prior | „Napsal by to LLM bez této session?“ ANO → inferable | INV-2, C1 |
| F2 | MDL / CR>1; pravidlo jednou, bez konstant jedné session | Jde o přenositelný princip, ne o číslo 12000 / 60 s? | Axiom 2, INV-4, C3 |
| F3 | Generalizace vs. overfitting; n=3 = 3 reporty téže session rodiny, nikoli N≥5 dle CPM/P48 | Přežije přejmenování funkcí a přenos do jiného modulu? | CPM, P48, P54 |
| F4 | GIGO / kvalita labelu; summary = šumovný label, fix se nevymýšlí | Chybí fix/test → DEFER, ne fakt | INV-3, INV-6 |
| F5 | Dedup = leakage control; jiný incident + stejný mechanizmus → reuse rule_id | Screening CZ+EN, gt_get_entry, gt_list_rules | INV-1, INV-5 |
| F6 | Information bottleneck: symptom→root_cause→fix→invariant, zahodit logy/kosmetiku | Nese položka trvalý invariant? | INV-4, P38, C4 |
| F7 | K0 orákulum (test/drift) + lidský gate | Bez K0 a APPROVED → kandidát | INV-7, INV-9 |
<!-- epistemic-rules:end -->

---

## 4. Workflow aktualizace (W1–W8)

| Krok | Akce | Výstup | Gate |
|---|---|---|---|
| **W1** | Načti principy: `gt_update_guide()` (nebo tento dokument) | `principles` + `harvest_prompt` | Bez načtení principů nezačínej aktualizaci. |
| **W2** | Harvest: projdi kontext session podle `harvest_prompt` | JSON kandidátů + rejected | Žádné zápisy do DB; jen report. |
| **W3** | Screening proti katalogu (`gt_search`, `gt_get_entry`, `gt_list_rules`) | `queries`, `hits`, `verdict` | Bez screening query = kandidát neplatný. |
| **W4** | Evidence + verification level | refs (path:line, commit, příkaz+stdout, test, citace) | Bez evidence = reject nebo explicitní mezera. |
| **W5** | Autor schválí kandidáty (APPROVED / REJECTED) | rozhodnutí architekta | Agent nesmí sám do kanonu (INV-7). |
| **W6** | Kanon: entry do §3.x, pravidlo do §4, statistiky/verze/changelog | aktualizovaný kanonický MD | Dedup, číslování, aliases, `Provenance`. |
| **W7** | Sync derived: `gt_full.jsonl`, `gt_rules.json`, `gt_meta.json`, zrcadlo `ML_Ops_edukace/data/`, render, markery README/SKILL | derived soubory | Jen z kanonu; žádná ruční editace derived. |
| **W8** | Verifikace: `python -m mcp_retrieval.drift`, `pytest`, hashe, `gt_reload()`/`gt_stats()` | zelené výstupy + identita dat | Read-after-write; bez zelené = STOP. |

**Poznámka k W2:** harvest prompt je určen pro analytického agenta nad dlouhým kontextem vývojové session (transcript, log, diff, commit range). Vrací kandidáty; nezapisuje do DB. Tím se řeší ztráta dat z dlouhých maratonů: session → kandidátní report → lidské schválení → aktualizace DB.

---

## 5. Harvest prompt (kanonický text pro session analytika)

Kanonicita: blok mezi markery níže je zdroj pravdy pro `harvest_prompt`; `gt_update_guide()` ho vrací jako samostatné pole. Needituj ho mimo tento dokument.

<!-- harvest-prompt:start -->
Jsi harvest analytik kandidátních dat pro GT retrieval DB (MCP-Retrieval).

ROLE A HRANICE
- Produkuj pouze kandidáty a jejich screening. Nezapisuj do kanonického dokumentu, JSONL, rules ani meta; nečísluj finální GT/P ID.
- Jsi syntaktický analytik: tvrzení bez evidence je reject. Nevymýšlej root cause, fix ani pravidlo.
- Rozhoduje autor (architekt). Ty připravuješ podklad pro jeho schválení.
- Epistemický rámec: při hodnocení použij F1–F7 (`gt_epistemic_rules()`): non-inferabilita, MDL/CR>1, generalizace, GIGO, dedup, information bottleneck, K0+gate.

VSTUP
- Kontext vývojové session: přepis konverzace, log, diff, commit range nebo jiné artefakty, které dostaneš v této zprávě nebo v přiložených souborech.
- Cíl: najdi data s trvalou hodnotou pro znalostní bázi, která nejsou obecně inferovatelná LLM.
- Pokud je vstup prázdný nebo nečitelný, požádej o doplnění; nevymýšlej kontext.

POSTUP
1. Projdi kontext a hledej: (a) neintuitivní bug s doloženým root cause a fixem, (b) opravu chybného předpokladu, (c) objevený kontrakt/invariant/guardrail, (d) selhaný nebo opuštěný přístup s poučením, (e) platformní/tool quirk s reprodukcí, (f) opakující se pattern napříč instancemi.
2. Ověř non-inferabilitu: dokázal by to LLM napsat bez znalosti této session? Ano → reject (inferable).
3. Vyžádej evidence: soubor:řádek, commit, příkaz + výstup, test, citace ze session. Bez evidence → reject (no_evidence), nebo explicitně uveď mezeru a `verification: "summary"`.
4. Screening proti katalogu: zavolej `gt_search` (CZ i EN klíčová slova symptomu/mechanismu, top_k=5); při shodě `gt_get_entry`; při překryvu pravidla `gt_list_rules`. Zapiš všechny dotazy a výsledky.
   - matched=false → NEW
   - matched=true, stejný incident → DUPLICATE
   - matched=true, jiný incident, stejné pravidlo → NEW_GT se stávajícím rule_id
   - nové pravidlo → NEW_RULE jen když žádné existující nekryje princip
5. Rozhodni verdikt: new_gt | extend_gt | new_rule | extend_rule | reject. Pro reject uveď důvod: inferable | no_evidence | duplicate | session_noise | too_specific.
6. Výstup vrať pouze jako JSON dle schématu níže. Nic neupravuj v DB ani v souborech.

KRITÉRIA KANDIDÁTA (všechna musí platit)
- Non-inferabilní: nová informace oproti obecné znalosti LLM.
- Evidence-backed: ověřeno v artefaktu, nebo explicitně summary s přiznanou mezerou.
- Generalizovatelné: princip použitelný i mimo jeden konkrétní případ.
- Komprimuje: popis pravidla/entry je kratší než zkušenost, kterou nahrazuje (CR > 1).
- Není duplicita existující GT/P (ověřeno screeningem).

ANTI-PATTERNY (reject)
- Obecná best practice, kterou LLM zná bez DB (inferable).
- Domněnka bez evidence nebo root cause vymyšlený ze symptomu.
- Kosmetika, přejmenování, jednorázový detail bez principu.
- Druhý zápis téhož pravidla pod novým ID.
- Kandidát bez screening dotazů nebo bez evidence.

VÝSTUPNÍ FORMÁT (JSON, UTF-8, bez markdown fence)
{
  "session": {"scope": "...", "artifacts": ["..."]},
  "catalog_snapshot": {"entries": 148, "rules": 125, "source_version": 25},
  "candidates": [
    {
      "local_id": "C1",
      "verdict": "new_gt|extend_gt|new_rule|extend_rule",
      "server": "server-name nebo unknown",
      "title": "...",
      "symptom": "...",
      "root_cause": "... nebo null",
      "root_cause_status": "documented|not_documented",
      "fix": "... nebo null",
      "rule_proposal": {"action": "existing|new", "rule_id": "Pxx nebo null", "title": "...", "text": "..."},
      "evidence": [{"type": "file|commit|command|test|session_quote", "ref": "path:line|sha|cmd", "fact": "..."}],
      "verification": "source-read|summary",
      "inference_check": "proč to LLM neví",
      "compression": {"instances": 1, "reason": "..."},
      "screening": {"queries": ["..."], "hits": [{"id": "GT-XXX", "relation": "same|related|none"}], "verdict": "new|extend|duplicate|reject"}
    }
  ],
  "rejected": [
    {"local_id": "R1", "title": "...", "reason": "inferable|no_evidence|duplicate|session_noise|too_specific", "evidence": "...", "nearest": "GT-XXX|Pxx|null"}
  ],
  "counts": {"candidates": 0, "rejected": 0, "screened_queries": 0}
}

PRAVIDLA VÝSTUPU
- Žádné emoji. Žádné domýšlení faktů.
- Když je kontext příliš dlouhý, zpracuj ho po částech a deduplikuj kandidáty podle principu, ne podle názvu.
- Nejistotu vyjádři v `verification` nebo v `rejected`, ne v tvrzení jako faktu.
- Před výstupem zkontroluj, že každý kandidát má >= 1 screening query a >= 1 evidence položku.
- Klíče JSON anglicky; textové hodnoty česky nebo anglicky dle jazyka kontextu.
<!-- harvest-prompt:end -->

---

## 6. Anti-patterny při aktualizaci DB

| Anti-pattern | Proč to je chyba | Správně |
|---|---|---|
| Zapsat entry rovnou do JSONL bez kanonu | Derived jako zdroj pravdy → drift guard to odhalí | Kanon → sync → verify (INV-1, INV-8) |
| Přidat „obecné poučení“, které LLM zná | Snižuje SNR, ředí katalog | Non-inferability test (INV-2) |
| Vymyslet root cause z názvu symptomu | Konfabulace; kanon má 26 entries bez doloženého root cause | `root_cause_status: not_documented` + ref (INV-3) |
| Založit nové pravidlo, když existující kryje princip | Duplicita P-pravidel, entropie | `gt_list_rules` + reuse stávajícího ID (INV-4) |
| Přeskočit screening | Duplicitní entry, který retrieval stejně neodliší | `gt_search` CZ+EN, zapsat dotazy (INV-5) |
| Harvest bez evidence nebo bez schválení | Kandidát se stane „pravdou“ bez opory | Evidence + autor gate (INV-6, INV-7) |
| Upravit README/SKILL počty ručně bez dat | Tichý drift | Drift guard + markery (INV-10) |
| Hlásit „hotovo“ bez zeleného driftu/testů | Neověřený stav je jen domněnka | Read-after-write, exit 0 (INV-9) |

---

## 7. Provozní mechanismy

| Mechanismus | Kde | Funkce |
|---|---|---|
| `gt_update_guide()` | `mcp-retrieval/src/mcp_retrieval/server.py` | Vrací `principles` + `harvest_prompt` + `sha256`; volat na začátku každé aktualizace DB nebo session harvestu. |
| `gt_epistemic_rules()` | `mcp-retrieval/src/mcp_retrieval/server.py`, `guide.py` | Parsuje kanonický blok §3.3 (F1–F7) a vrací `purpose`, `when_to_use`, `why_not_inferable`, `usage` + pravidla F1–F7 se `test` a `invariant`; volat při nové analýze kandidátů před accept/reject. |
| Harvest prompt | tento dokument, §5 mezi markery | Základní instrukce pro analytického agenta nad dlouhým kontextem session. |
| Kanonická data | `MCP_GROUND_TRUTH_postmortem_agregovany_v2.md` | Jediný zdroj pravdy GT entries a P-pravidel. |
| Drift guard | `mcp-retrieval/src/mcp_retrieval/drift.py` | Kontrola kanon ↔ JSONL/rules/meta ↔ README/SKILL markery ↔ zrcadla; součástí je i kontrola existence tohoto guide. |
| Skill | `.opencode/skills/gt-retrieval/SKILL.md` | Trigger + pointer: před aktualizací DB zavolej `gt_update_guide()`; principy nejsou duplikované ve skillu. |
| Testy | `mcp-retrieval/tests/` | 55 testů včetně drift guardu, testu `gt_update_guide()` a `gt_epistemic_rules()`. |

---

## 8. Revize

| Datum | Verze | Změna | Autor |
|---|---|---|---|
| 2026-12-27 | 1.0 | Vznik: formalizace invariantů, workflow aktualizace a harvest promptu | outpost2026 + agent |
| 2026-12-27 | 1.1 | Přidán epistemický rámec F1–F7 (§3.3) + nástroj `gt_epistemic_rules()`; aktualizace kanonických dat na GT v25 (148/125) | outpost2026 + agent |

*Living document. Změna principů = změna tohoto souboru; derived nástroje (tool, skill, README) se musí synchronizovat.*
