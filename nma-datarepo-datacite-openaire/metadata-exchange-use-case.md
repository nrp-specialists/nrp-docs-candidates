# Analýza toku metadat: datarepo.eosc.cz → DataCite → OpenAIRE
 
Záznam: https://datarepo.eosc.cz/datasets/records/datst.bacck-32r88
DOI verze: 10.48700/datst.bacck-32r88 · DOI konceptu (všech verzí): 10.48700/qys18-kkm85
Stav ověřen 2. 12. 2026.
 
## 0. Stav ve zdrojovém repozitáři (datarepo.eosc.cz)
 
Ověřeno 2. 12. 2026 přes REST API a OAI-PMH datarepo (přes prohlížeč, robots.txt blokuje automatické nástroje).
 
### Dotazy
 
REST API (InvenioRDM):
```
https://datarepo.eosc.cz/api/datasets/datst.bacck-32r88
https://datarepo.eosc.cz/api/datasets/datst.bacck-32r88/versions
https://datarepo.eosc.cz/api/datasets?q="10.48700/datst.bacck-32r88"
https://datarepo.eosc.cz/api/datasets/qys18-kkm85            (odkaz "parent" ze záznamu)
```
Landing pages a přesměrování DOI:
```
https://datarepo.eosc.cz/datasets/records/datst.bacck-32r88
https://datarepo.eosc.cz/doi/10.48700/datst.bacck-32r88    (cílová URL v DataCite)
https://datarepo.eosc.cz/doi/10.48700/qys18-kkm85          (cílová URL v DataCite)
https://datarepo.eosc.cz/records/qys18-kkm85               (odkaz "parent_html")
```
OAI-PMH:
```
https://datarepo.eosc.cz/oai2d?verb=GetRecord&metadataPrefix=datacite&identifier=oai:datarepo.eosc.cz:datst.bacck-32r88
https://datarepo.eosc.cz/oai2d?verb=GetRecord&metadataPrefix=oai_dc&identifier=oai:datarepo.eosc.cz:datst.bacck-32r88
https://datarepo.eosc.cz/oai2d?verb=GetRecord&metadataPrefix=datacite&identifier=oai:datarepo.eosc.cz:qys18-kkm85
https://datarepo.eosc.cz/oai2d?verb=ListIdentifiers&metadataPrefix=oai_dc&set=openaire_data
https://datarepo.eosc.cz/oai2d?verb=ListIdentifiers&metadataPrefix=oai_dc&set=openaire
```
 
### Výsledek: REST API
 
| Pole | `datst.bacck-32r88` (verze) | `qys18-kkm85` (koncept) |
|---|---|---|
| Existence | záznam, `published`, revize 8 | **není samostatný záznam**, je to *parent* (InvenioRDM) verze datst |
| API | 200 | `/api/datasets/qys18-kkm85` → **410 „The record has been deleted.“**; `/records/qys18-kkm85` → 404 |
| Vyhledání podle DOI | 1 výsledek | 0 výsledků (parent DOI se neindexuje) |
| DOI | `pids.doi` = 10.48700/datst.bacck-32r88 (datacite) | `parent.pids.doi` = 10.48700/qys18-kkm85 (datacite) |
| Rozlišení DOI | `/doi/…datst…` → záznam datst | `/doi/…qys18…` → záznam datst (nejnovější verze) ✅ |
| Verze | `versions.index` 1, `is_latest` true; seznam verzí: 1 (jen datst) | – |
| Vytvořeno / upraveno | 2026-04-23 / 2026-06-23 | – |
| Komunita | `heyrovsky` | – |
| publication_date | 2026-04-23 | – |
| publisher | Eötvös Loránd Tudományegyetem | – |
| resource_type | `dataset` | – |
| version | nevyplněno | – |
| related_resources | **žádné** | – |
| rights / access | `cc-by-4.0`; `access.status` = `open`, soubory veřejné | – |
| Soubory | 1 soubor, 3 429 150 B (ZIP) | – |
| Autoři / financování | 10 / 7 | – |
 
### Výsledek: OAI-PMH
 
| | `datacite` | `oai_dc` |
|---|---|---|
| Záznam datst | nalezen, datestamp 2026-06-23 | nalezen |
| Sady | `openaire_data`, `community-heyrovsky` | totéž |
| Typ | `resourceTypeGeneral=Dataset` | **`info:eu-repo/semantics/other`** (místo dataset) |
| Datum | Issued a Available 2026-04-23 | 2026-04-23 |
| Vztahy | `IsVersionOf` → 10.48700/qys18-kkm85 ✅ | žádné |
| Práva | CC BY 4.0 (SPDX); **chybí `info:eu-repo/semantics/openAccess`** | CC BY 4.0; přístup neuveden |
| Afiliace s ROR / funding | 10 / 7 | – / – |
| Záznam qys18 (koncept) | **No matching identifier** | – |
 
Velikost sad: `openaire_data` = 207 záznamů, `openaire` = 0, `community-heyrovsky` = 83.
 
### Shrnutí pro repozitář
- Záznam verze je v produkci v pořádku a úplný; koncept existuje jen jako *parent* v InvenioRDM. DOI konceptu se správně přesměruje na nejnovější verzi, ale vlastní záznam (API, landing page, OAI-PMH) nemá. API na odkazu `parent` dokonce vrací 410 „deleted“, což je matoucí.
- Metadata konceptu v DataCite (`IsVersionOf` sám na sebe) generuje repozitář při registraci parent DOI, ne uživatel. Jde o chybu v integraci InvenioRDM ↔ DataCite.
- Export pro OpenAIRE (`openaire_data`) postrádá přístupová práva podle OpenAIRE Guidelines a `oai_dc` uvádí typ `other` místo dataset.
## 1. DataCite – dotazy na metadata
 
```
https://api.datacite.org/dois/10.48700/datst.bacck-32r88?affiliation=true&publisher=true
https://api.datacite.org/dois/10.48700/qys18-kkm85?affiliation=true&publisher=true
```
 
`affiliation=true` a `publisher=true` jsou potřeba, aby API vrátilo i ROR u afiliací a identifikátor vydavatele. Bez nich vrací jen názvy.
 
XML podle schématu DataCite:
```
https://api.datacite.org/dois/application/vnd.datacite.datacite+xml/10.48700/datst.bacck-32r88
```
 
Výsledek (shodný u obou DOI, pokud není uvedeno jinak):
 
| Pole | Hodnota |
|---|---|
| state | findable |
| client / provider | `kdby.damqif` / `cesnet` |
| url | `https://datarepo.eosc.cz/doi/10.48700/…` |
| resourceTypeGeneral / resourceType | Dataset / prázdné |
| publisher | „Eötvös Loránd Tudományegyetem“, bez identifikátoru |
| publicationYear, dates | 2026; Issued a Available 2026-04-23 |
| version | null |
| creators | 10 osob, všechny s ORCID; afiliace s ROR (v XML) |
| subjects | FORD (4×, u verze česky, v OpenAIRE u konceptu anglicky) + 6 klíčových slov |
| rights | CC BY 4.0 (SPDX `cc-by-4.0`) |
| fundingReferences | 7, všechny s ROR poskytovatele a číslem grantu |
| relatedIdentifiers | verze: `IsVersionOf` → qys18-kkm85; koncept: `IsVersionOf` → **sám na sebe** |
| alternateIdentifier | verze: `oai:datarepo.eosc.cz:datst.bacck-32r88`; koncept: žádný |
| registrace | verze 2026-04-23; koncept 2026-06-23 (o dva měsíce později než verze) |
 
Klient:
```
https://api.datacite.org/clients/kdby.damqif
```
Název „Data Catch-all Repository“, url `https://datarepo.eosc.cz`, prefix 10.48700, `re3data: null`, `opendoar: null`.
 
> **Aktualizace (vyjádření podpory DataCite):** Pole re3data u klienta už nejde ve Fabrice nastavit, bylo odstraněno kvůli problémům s integrací s re3data (datacite/datacite#2304). Atribut se navíc chystá vyřadit i z odpovědí API, takže `re3data: null` **není chyba a nelze ji opravit**. Spoj „DataCite klient → re3data → datový zdroj OpenAIRE“ tedy ze strany DataCite vytvořit nelze.
 
## 2. OpenAIRE – dotazy na záznam
 
Graph API v1 (k nalezení OpenAIRE ID; `hostedBy` ani `collectedFrom` u těchto záznamů nevrací):
```
https://api.openaire.eu/graph/v1/researchProducts?pid=10.48700/datst.bacck-32r88
https://api.openaire.eu/graph/v1/researchProducts?pid=10.48700/qys18-kkm85
```
 
Search API (vrací provenienci, `collectedfrom` a `hostedby`):
```
https://api.openaire.eu/search/researchProducts?doi=10.48700/datst.bacck-32r88
https://api.openaire.eu/search/researchProducts?doi=10.48700/qys18-kkm85
https://api.openaire.eu/search/researchProducts?doi=10.48700/datst.bacck-32r88&format=json
```
 
Obě DOI vedou na jeden deduplikovaný záznam **`doi_dedup___::4b18a342408188701c00d7b47d9f8585`**.
 
## 3. Z jakých zdrojů je záznam v OpenAIRE sestaven
 
```
doi_dedup___::4b18a342408188701c00d7b47d9f8585   (sloučeno OpenAIRE, dedup-result-decisiontree-v4)
├── doi_________::4b18a342…  ← DataCite, 10.48700/datst.bacck-32r88 (verze)
└── doi_________::8d7329dc…  ← DataCite, 10.48700/qys18-kkm85  (koncept)
```
 
- **Jediný zdroj je DataCite** (`collectedfrom` = Datacite, `openaire____::9e3be59865b2c1c335d32dae2fe7b254`) u obou dílčích záznamů i u všech instancí.
- **`hostedby` = „Unknown Repository“** (`openaire____::55045bd2a65019fd8e6741a755395c8c`) u všech instancí.
- **Žádná instance z NMA** („National Metadata Directory“, `fairsharing_::25f09e44e51b17fb527fba402bfba5ab`) ani přímo z datarepo. U záznamu z LINDAT (handle 11234/1-5369) přitom instance z NMA existují, takže kanál NMA → OpenAIRE funguje. Tento konkrétní záznam z datarepo jím ale neprošel; pravděpodobná příčina je v sekci 3a (záznam není v OAI sadě `openaire-nma`).
- Doplněno inferencí OpenAIRE: 6 vazeb na organizace (`hasAuthorInstitution`, z afiliací v DataCite a z raw afiliací) a ORCID autorů. U 9 z 10 autorů je ORCID ve stavu `orcid_pending`, tedy převzatý ze zdroje a zatím neověřený proti registru ORCID.
## 3a. Stav v NMA (nma.eosc.cz)
 
Ověřeno 2. 12. 2026 přes REST API a OAI-PMH NMA.
 
### Dotazy
 
REST API (InvenioRDM):
```
https://nma.eosc.cz/api/datasets?q="10.48700/datst.bacck-32r88"
https://nma.eosc.cz/api/datasets?q="10.48700/qys18-kkm85"
https://nma.eosc.cz/api/datasets/doi/10.48700/datst.bacck-32r88
https://nma.eosc.cz/api/datasets/doi/10.48700/qys18-kkm85
https://nma.eosc.cz/api/datasets/doi/10.48700/datst.bacck-32r88/versions
```
Landing pages:
```
https://nma.eosc.cz/datasets/records/doi/10.48700/datst.bacck-32r88
https://nma.eosc.cz/datasets/records/doi/10.48700/qys18-kkm85
```
OAI-PMH (formát, který čte OpenAIRE, a sady v hlavičce):
```
https://nma.eosc.cz/oai2d?verb=GetRecord&metadataPrefix=oai_datacite&identifier=oai:nma.eosc.cz:doi/10.48700/datst.bacck-32r88
https://nma.eosc.cz/oai2d?verb=GetRecord&metadataPrefix=oai_datacite&identifier=oai:nma.eosc.cz:doi/10.48700/qys18-kkm85
https://nma.eosc.cz/oai2d?verb=ListSets
https://nma.eosc.cz/oai2d?verb=ListIdentifiers&metadataPrefix=oai_datacite&set=openaire-nma
```
Srovnávací záznam z LINDAT (ten v OpenAIRE s `collectedfrom` = NMA je):
```
https://nma.eosc.cz/oai2d?verb=GetRecord&metadataPrefix=oai_datacite&identifier=oai:nma.eosc.cz:handle/11234/1-5369
```
 
### Výsledek
 
| | `doi/10.48700/datst.bacck-32r88` (verze) | `doi/10.48700/qys18-kkm85` (koncept) |
|---|---|---|
| Komunita / odkud sklizeno | `datarepo` | `datacite` (kopie z DataCite) |
| Vytvořeno v NMA | 2026-10-27 | **2026-12-02** (dnes) |
| Parent (InvenioRDM) | `f6jqb-t3j98` | `pasm7-pev57` (jiný, záznamy nejsou propojené) |
| `original_repository` | **`https://test1.datarepo.du.cesnet.cz`** (testovací instance!) | – |
| URL a odkaz na soubor | na `test1.datarepo.du.cesnet.cz` | – |
| OAI sady | `openaire_data`, `community-datarepo` | `openaire_data`, **`openaire-nma`**, `community-datacite` |
| Issued (oai_datacite) | **2026-01-01** (DataCite: 2026-04-23) | 2026 a 2026-04-23 (duplicitní) |
| relatedIdentifier (oai_datacite) | `References` → **sám na sebe** | `References` → **sám na sebe** |
| Vztah verze ↔ koncept | chybí | chybí |
| Přístupová práva | `info:eu-repo/semantics/openAccess` + CC BY 4.0 ✅ | totéž ✅ |
| Identifikace hostitelského repozitáře v oai_datacite | jen URL na test1, žádný re3data ID / HostingInstitution | žádná |
 
### Systémová zjištění
- **Srovnání s produkcí:** v produkčním datarepo má záznam komunitu `heyrovsky`, datum vydání 2026-04-23, poslední úpravu 2026-06-23 a vztah `IsVersionOf` → koncept. Kopie v NMA (z test1, sklizená 2026-10-27) má datum vydání 2026-01-01 a žádné vztahy, tedy neodpovídá produkčnímu stavu.
- **Ze 194 záznamů komunity `datarepo` v NMA jich 190 pochází z testovací instance** `test1.datarepo.du.cesnet.cz`, jen 4 z produkční `datarepo.eosc.cz`. Do OpenAIRE by se přes NMA dostaly odkazy na testovací server.
- **Sada pro OpenAIRE:** záznamy z LINDAT, které v OpenAIRE s `collectedfrom` = NMA jsou, mají sadu `openaire-nma` (8 449 záznamů). Záznam verze z datarepo v sadě `openaire-nma` **není** (jen v `openaire_data`, 8 715). Pravděpodobně proto chybí v OpenAIRE instance z NMA. Koncept (kopie z DataCite) v `openaire-nma` je, takže se v OpenAIRE může objevit po příští sklizni, s `hostedBy` = NMA jako u LINDAT.
- **Duplicity:** komunita `datacite` obsahuje 189 záznamů s prefixem 10.48700 vedle 194 záznamů komunity `datarepo`. Část objektů z datarepo je tedy v NMA dvakrát (z repozitáře a z DataCite), bez vzájemného propojení.
- **Export oai_datacite z NMA** nenese identifikaci zdrojového repozitáře (ani u LINDAT), což vysvětluje `hostedBy` = National Metadata Directory v OpenAIRE. Navíc generuje chybný vztah `References` sám na sebe.
 
## 4. Dotazy na zdroje (OpenAIRE, DataCite, registry)
 
| Zdroj | Dotaz | Stav |
|---|---|---|
| datarepo v OpenAIRE | `https://api.openaire.eu/graph/v1/dataSources?search=datarepo.eosc.cz` | numFound 0 |
| datarepo v OpenAIRE podle re3data | `https://api.openaire.eu/graph/v1/dataSources?search=r3d100014970` | numFound 0 |
| NMA v OpenAIRE | `https://api.openaire.eu/graph/v1/dataSources/fairsharing_::25f09e44e51b17fb527fba402bfba5ab` | dotaz z mé strany selhal, ověřit v prohlížeči |
| DataCite jako zdroj v OpenAIRE | `https://api.openaire.eu/graph/v1/dataSources/openaire____::9e3be59865b2c1c335d32dae2fe7b254` | dtto |
| obsah sklizený přes NMA | `https://api.openaire.eu/graph/v1/researchProducts?collectedFromId=fairsharing_::25f09e44e51b17fb527fba402bfba5ab&pageSize=1` | dtto |
| obsah s hostedBy = NMA | `https://api.openaire.eu/graph/v1/researchProducts?hostedById=fairsharing_::25f09e44e51b17fb527fba402bfba5ab&pageSize=1` | dtto |
| DataCite klient | `https://api.datacite.org/clients/kdby.damqif` | re3data: null (atribut DataCite vyřazuje, nevyužívat) |
| DataCite všechny DOI klienta | `https://api.datacite.org/dois?client-id=kdby.damqif&page[size]=1` | počet záznamů |
| re3data | `https://www.re3data.org/api/v1/repository/r3d100014970` | existuje od 2026-10-15, provozovatel CESNET (ROR 050dkka69), OAI-PMH + REST uvedeny |
| FAIRsharing (NMA) | `https://fairsharing.org/10.25504/FAIRsharing.dbab97` | „National Metadata Directory“, centrální agregátor |
| OAI-PMH datarepo | `https://datarepo.eosc.cz/oai2d?verb=Identify` · `…?verb=ListSets` · `…?verb=ListMetadataFormats` | sady `openaire`, `openaire_data`; formáty `datacite` (kernel 4.5), `oai_dc`, `ccmm`, `ccmm-2`, `marcxml` |
| záznam přes OAI-PMH | `https://datarepo.eosc.cz/oai2d?verb=GetRecord&identifier=oai:datarepo.eosc.cz:datst.bacck-32r88&metadataPrefix=datacite` | nalezen, viz sekce 0 |
| sada openaire_data | `https://datarepo.eosc.cz/oai2d?verb=ListIdentifiers&metadataPrefix=oai_dc&set=openaire_data` | 207 záznamů, datst v ní je |
 
## 5. Vyhodnocení
 
### Zdrojový repozitář (datarepo.eosc.cz)
- ✅ Záznam verze je publikovaný, otevřený, se souborem; v OAI-PMH je v sadě `openaire_data` ve formátu DataCite.
- ✅ Bohatá metadata: ORCID u všech autorů, ROR afiliací, 7 grantů s ROR poskytovatelů, FORD, licence SPDX.
- ⚠️ Export pro OpenAIRE: chybí přístupová práva (`info:eu-repo/semantics/openAccess`), `oai_dc` uvádí typ `info:eu-repo/semantics/other`, sada `openaire` je prázdná.
- ⚠️ Koncept `qys18-kkm85` je jen *parent* bez vlastního záznamu; API odkaz `parent` vrací 410 „deleted“, v OAI-PMH koncept chybí.
- ⚠️ Vydavatel (publisher) je ELTE (afiliace jednoho autora). U dat uložených v datarepo se jako vydavatel obvykle uvádí repozitář nebo jeho provozovatel, případně instituce odpovědná za data. Ověřit, zda jde o záměr.
- ⚠️ `resourceType` je prázdné a `version` není vyplněna, takže se verze od konceptu liší jen DOI.
- ❌ Model verzování v DataCite: repozitář při registraci parent DOI posílá u konceptu `IsVersionOf` sám na sebe. Správně má koncept mít `HasVersion` → datst a verze `IsVersionOf` → qys18. Parent DOI byl navíc registrován až 2026-06-23, v den poslední úpravy verze (pravděpodobně dodatečné zapnutí konceptových DOI).
### DataCite
- ✅ Oba záznamy jsou findable a kompletní na úrovni povinných i většiny doporučených polí.
- ℹ️ Klient `KDBY.DAMQIF` nemá re3data. Podle podpory DataCite se pole už nepodporuje a vyřazuje se z API, takže to není nedostatek repozitáře. Pro OpenAIRE to ale znamená, že klienta k datovému zdroji nemůže spárovat podle DataCite a mapování musí vzniknout na straně OpenAIRE.
- ⚠️ Název klienta „Data Catch-all Repository“ odpovídá re3data, ale ne názvu v OAI-PMH Identify („Catch-All repository for Czech scientific data“). Sjednotit. Jde jen o kosmetiku, ale shoda názvu a URL usnadní párování.
- ❌ Chyby vztahů u konceptu (viz výše) se propisují do `relationships.versions` a `versionOf` v DataCite (záznam je verzí sám sebe).
### NMA
- ✅ Oba záznamy v NMA jsou, export oai_datacite nese přístupová práva (`openAccess`) a ROR afiliací, tedy víc, než OpenAIRE teď má z DataCite.
- ❌ Záznam verze je sklizen z **testovací instance** datarepo (`test1.datarepo.du.cesnet.cz`) a stejně tak 190 ze 194 záznamů komunity `datarepo`.
- ❌ Záznam verze není v sadě `openaire-nma`, kterou OpenAIRE zřejmě sklízí. Proto v OpenAIRE chybí instance z NMA.
- ❌ Verze a koncept jsou v NMA dva nepropojené záznamy z různých zdrojů (datarepo vs. DataCite). Obecně jde o duplicity mezi komunitami `datarepo` a `datacite`.
- ❌ Export oai_datacite: chybí identifikace zdrojového repozitáře (podmínka pro správné `hostedBy`), vztah `References` sám na sebe, datum Issued 2026-01-01 místo 2026-04-23.
### OpenAIRE
- ✅ Záznam existuje a obě DOI jsou správně sloučena do jednoho výsledku. Afiliace jsou propojeny s 6 organizacemi.
- ❌ `hostedBy` = Unknown Repository, protože datarepo v OpenAIRE neexistuje jako datový zdroj a DataCite klient na něj není namapován.
- ❌ Žádná instance z NMA ani přímo z datarepo. Z OpenAIRE nelze doložit, že repozitář předává metadata přes NMA.
- ⚠️ `bestaccessright` = UNKNOWN a `resourcetype` = UNKNOWN, ačkoli DataCite uvádí CC BY 4.0. Přístupová práva DataCite neobsahuje (chybí `rightsList` s COAR access right / `info:eu-repo/semantics/openAccess`). Na to bez instance z repozitáře nebo NMA nemá OpenAIRE odkud přijít.
- ⚠️ Nekonzistence ve výstupu: podle toho, přes které DOI se ptáte, vrací Search API výsledek jednou jako `other` bez licence (sklizeno 2026-10-23) a jednou jako `dataset` s CC BY (sklizeno 2026-11-22). Měla by se srovnat při dalším přepočtu grafu.
## Doporučené kroky
 
| # | Kdo | Krok |
|---|---|---|
| 1 | datarepo | Opravit generování metadat parent DOI pro DataCite (`HasVersion` místo `IsVersionOf` na sebe); doplnit `resourceType`, `version`, zvážit `publisher`; do DataCite i OAI exportu přidat přístupová práva (`info:eu-repo/semantics/openAccess`); v `oai_dc` mapovat typ na dataset; opravit odpověď 410 na odkazu `parent` |
| 2 | NMA | **Přepojit sklizeň datarepo z `test1.datarepo.du.cesnet.cz` na produkční `datarepo.eosc.cz`** a přesklidit (týká se 190 záznamů) |
| 2a | NMA | Vyjasnit pravidla zařazení do sady `openaire-nma` (záznamy z datarepo v ní nejsou); řešit duplicity `datarepo` × `datacite` (deduplikace podle DOI, přednost zdrojovému repozitáři) |
| 2b | NMA | Opravit export oai_datacite: doplnit identifikaci zdrojového repozitáře (re3data ID, např. `contributor` typu HostingInstitution nebo dohodnuté pole) pro mapování `hostedBy`; odstranit `References` na vlastní DOI; převzít správné datum Issued; přenášet vztahy verzí |
| 3 | NMA / EOSC CZ → OpenAIRE helpdesk | Požádat o (a) založení datového zdroje datarepo z re3data, (b) **ruční** mapování DataCite klienta `KDBY.DAMQIF` → datarepo (výslovně uvést, že DataCite atribut re3data nepodporuje, takže automatické párování nelze očekávat), (c) mapování `hostedBy` pro záznamy z NMA podle zdrojového repozitáře. Hromadně za všechny české DataCite klienty, nejen za datarepo |
| 4 | NMA | Nosným kanálem pro správné `hostedBy` je NMA. Identifikace zdrojového repozitáře (re3data ID) v exportu NMA je teď jediný spoj, který máme pod kontrolou. Jako záložní varianta pro jednotlivé repozitáře zůstává přímá registrace v OpenAIRE PROVIDE (datarepo má sadu `openaire_data`), ale za cenu dvojí sklizně |
| 5 | CESNET / datarepo | Sjednotit název DataCite klienta s re3data a OAI-PMH (kosmetické, usnadní párování). Pole re3data u klienta ve Fabrice doplnit nelze, DataCite ho už nepodporuje |
| 6 | kontrola | Po dalším přepočtu grafu znovu spustit dotazy ze sekce 2: očekává se `hostedby` = datarepo a druhá instance s `collectedfrom` = National Metadata Directory |
 