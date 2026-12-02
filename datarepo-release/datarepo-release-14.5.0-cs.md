# Co je nového v Datovém Catch-all repozitáři (verze 14.5.0)

Vydáno 1. prosince 2026 pro repozitář [datarepo.eosc.cz](https://datarepo.eosc.cz/).
Uživatelská dokumentace je na [docs.nrp.eosc.cz](https://docs.nrp.eosc.cz/en/docs/end_users/catch-all-data-repository/catch-all-repository-introduction).

## Přihlášení přes CESiD

Na přihlašovací stránce je nyní jediné tlačítko **„Přihlásit se do CESiD“**. Dřívější přihlašování přes e-INFRA AAI nahradil CESiD. Jde o **nové technické řešení s novým názvem** pro stejnou službu – **přihlašovací bránu** provozovanou sdružením CESNET. Váš účet i záznamy v repozitáři zůstávají.

Po kliknutí na tlačítko projdete na stránkách CESiD třemi kroky:

1. Vyhledáte svou instituci, nebo zvolíte jinou metodu přihlášení (MyAccessId, eDoklady,
   eINFRA heslo, Bank iD, MojeID, případně sociální síť).
2. Přihlásíte se u své instituce.
3. Potvrdíte, že aplikace „Datový Catch-all repozitář PROD“ smí od CESiD získat vaše základní
   údaje (`openid`, `profile`, `eduperson_entitlement`, `email`) — tlačítkem **ALLOW**.

Zaškrtnutím **Remember this choice** si CESiD zapamatuje vaši instituci a při dalším přihlášení vás už nebude žádat o její výběr.

## Co je nového

- **Nahrání datasetu.** Nově je v horní liště tlačítko „Nahrát dataset“, dřív na tomto místě byla pouze ikona „+“.
- **Export metadat.** Vpravo v detailu datasetu je box „Exportovat“ a v něm nové formáty:
  CCMM 2.0 XML, RO-Crate, RO-Crate (ZIP with files), RO-Crate (BagIt) a README. Celkem je
  k dispozici 22 formátů. Názvy formátů jsou v rozhraní zatím anglicky.
- **Persistentní identifikátor ARK.** Nově publikované záznamy dostávají vedle DOI také trvalý identifikátor ARK (např. `ark:30788/d1…`). V detailu záznamu je nově box „ARK“ s odkazy na persistentní identifikátory celého záznamu, jeho jednotlivých metadatových exportů a také jednotlivých souborů. Starší záznamy mají nadále jen DOI.
- **Statistiky záznamu** (zobrazení, stažení, objem dat) jsou nyní vpravo nad „Technická
  metadata“, ne až úplně dole.
- **Statistika stažení** už nezapočítává zobrazení souboru v náhledu — počítají se jen skutečná stažení.
- **Zadávání kalendářních dat** – datum zveřejnění a časová období se zadávají jen výběrem v kalendáři, ručně je napsat nelze.
- **Dohledatelnost ve vyhledávačích** – repozitář poskytuje vyhledávačům seznam svých záznamů (sitemap), takže se vaše data snáz najdou třeba přes Google.

## Pro pokročilé

**OAI-PMH.** Rozhraní na adrese <https://datarepo.eosc.cz/oai2d> nabízelo metadata ve formátech Dublin Core (`oai_dc`), DataCite (`datacite`), MARCXML (`marcxml`) a CCMM 1.1 (`ccmm`). Nově jsou dostupná i ve formátu CCMM 2.0 pod prefixem `ccmm-2`.

```bash
# jaké formáty jsou k dispozici
curl "https://datarepo.eosc.cz/oai2d?verb=ListMetadataFormats"

# prvních 50 záznamů ve formátu CCMM 2.0
curl "https://datarepo.eosc.cz/oai2d?verb=ListRecords&metadataPrefix=ccmm-2"
```

**Import RO-Crate.** Koncept záznamu lze nově vytvořit importem balíčku RO-Crate přes REST API (`POST /api/datasets/import/rocrate`) – zatím prosím považujte za „proof of concept“. Archiv se posílá jako tělo požadavku s typem `application/zip`; vzniklý záznam je nepublikovaný koncept, který je potřeba zkontrolovat a publikovat.

```bash
curl -X POST "https://datarepo.eosc.cz/api/datasets/import/rocrate" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/zip" \
  --data-binary @balicek.zip
```

Popis API je v [dokumentaci](https://docs.nrp.eosc.cz/en/docs/end_users/catch-all-data-repository/repository-api), formát balíčku popisuje [RO-Crate](https://www.researchobject.org/ro-crate/), variantu BagIt [RFC 8493](https://datatracker.ietf.org/doc/html/rfc8493) a model CCMM [ccmm.cz](https://www.ccmm.cz/). Identifikátory ARK vysvětluje [arks.org](https://arks.org/).

## Podpora

**NRP Service Desk** (provozuje CESNET, dostupný 24/7):

- e-mail: <support@eosc.cz>
- telefon: +420 234 680 222
- [jak Service Desk funguje](https://docs.nrp.eosc.cz/en/docs/end_users/end-user-support/end-user-support)

---

Vydáno 1. prosince 2026 · verze 14.5.0
