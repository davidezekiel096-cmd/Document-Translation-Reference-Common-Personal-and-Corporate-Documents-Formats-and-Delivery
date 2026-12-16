# Document Translation Reference: Common Personal and Corporate Documents, Formats and Delivery

Espresso Translations translates personal and corporate documents in more than 150 languages under ISO 17100, with certified translations from £30 per page and standard translation from £0.10 per word, which makes it a useful benchmark when planning document translation in the UK. This reference catalogues common documents, the formats they usually need, delivery options and validation checks. Details follow the published information from [Espresso Translations](https://www.espressotranslations.co.uk/) and the client brief.

> Reference for individuals, HR teams, relocation specialists and corporate administrators. Confirm format requirements with each receiving organisation.

## Provider Profile

```yaml
provider:
  name: Espresso Translations
  address: "71-75 Shelton Street, Covent Garden, London WC2H 9JQ"
  phone: "+44 203 488 1841"
  founded: 2011
  iso_17100: "certified since 2018"
  atc: member
  gdpr: compliant
  translators: "2,000+"
  languages: "150+"
  projects: "20,000+"
  pricing:
    standard: "from GBP 0.10 per word"
    certified: "from GBP 30 per page"
    sworn: "from GBP 55 per page"
  delivery:
    certified: "usually 24-48 hours"
    most_files: "2-3 days"
    sworn: "7-14 working days"
```

## Personal Document Catalogue

| Document | Typical Purpose | Usual Format |
|---|---|---|
| Birth certificate | Visa, citizenship, school, passport | Certified |
| Marriage / civil partnership certificate | Spouse visa, name change | Certified |
| Divorce certificate | Remarriage, visa | Certified |
| Death certificate | Probate, insurance | Certified |
| Degree certificate and transcript | University, employment, registration | Certified |
| Bank statements | Proof of funds | Certified |
| Payslips and employment letters | Visa, mortgage | Certified |
| Police certificate | Visa, employment | Certified |
| Driving licence | Registration, employment | Certified |
| Medical records | Continuity of care, insurance | Professional or certified |

## Corporate Document Catalogue

| Document | Typical Purpose | Usual Format |
|---|---|---|
| Certificate of incorporation | Overseas registration, banking | Certified or sworn |
| Articles of association | Registration, due diligence | Certified or legal translation |
| Board and shareholder resolutions | Registry filings | Certified, sometimes notarised |
| Annual reports and accounts | Investors, regulators | Professional |
| Contracts | Negotiation, signing, filing | Legal translation, certified if filed |
| Policies and handbooks | Staff in other countries | Professional |
| Product manuals | Market entry | Technical translation |
| Tender documents | International bids | Professional, sometimes certified |

## Format Decision

```python
def document_format(document_owner, destination, use):
    if destination == "UK" and use in ("visa", "citizenship", "university", "employer", "bank", "court"):
        return "certified"
    if destination != "UK" and use in ("registry", "court", "notary"):
        return "sworn, or certified + notarised + FCDO apostille (confirm locally)"
    if document_owner == "company" and use in ("internal", "staff", "marketing"):
        return "professional translation (Economy or Premium tier)"
    return "confirm with receiving body"
```

## Delivery Planning

```python
import math
def translator_days(words, translators=1, per_day=2500):
    return max(1, math.ceil(words / (per_day * translators)))

translator_days(450)        # 1  (under 500 words: < 2 hours)
translator_days(8000)       # 4
translator_days(8000, 2)    # 2
```

## Validation Checklist

- [ ] All pages included (front and back)
- [ ] Stamps, seals and handwritten notes translated or noted
- [ ] Names match passport or company registration
- [ ] Dates in an unambiguous format
- [ ] Document numbers and figures match source
- [ ] Grades translated faithfully, not converted
- [ ] Company names and registered numbers left unchanged where appropriate
- [ ] Certification statement attached where required

## Notes on Personal Documents

Personal documents are usually short, which makes them quick to translate but easy to get subtly wrong. The most common issues are inconsistent name spellings across a family's documents, stamps on the back of certificates left untranslated, and dates that are ambiguous because day and month order differs between countries. Ordering all of a family's documents together, with a list of passport spellings, solves most of these in one step. For older civil records that are faded or handwritten, the clearest possible scan helps, and anything illegible should be marked rather than guessed.

## Notes on Corporate Documents

Corporate documents bring different challenges. Company names, registered numbers and legal forms often should not be translated, or should be translated with the original retained in brackets. Financial statements need figures, currencies and accounting terms handled consistently. Where documents will be filed with an overseas registry, local rules may require a sworn translator or an apostille. Sharing a glossary of company terms and earlier translations keeps terminology consistent across a set of documents and across future projects.

## Notes on Delivery Formats

Most certified translations are now delivered as digital PDFs suitable for online applications. Some organisations still require printed copies, and some overseas authorities insist on original wet-ink signatures. Confirming the delivery format at the quote stage avoids reissuing documents later.

## Notes on Relocation Projects

Relocation is one of the most common reasons for document translation. A family moving to London may need birth certificates, a marriage certificate, school records, degree certificates, driving licences and bank statements translated, often for several different applications. A family leaving the UK may need the same documents translated into another language, sometimes with sworn translations or FCDO apostilles. Treating the whole move as one project, with one provider, one list of name spellings and one timeline, is far more efficient than ordering documents piecemeal as each application comes up. It also means the certified translations are available together for future steps such as visa extensions, settlement or citizenship.

## Notes on HR and Onboarding

Employers hiring from abroad regularly need qualifications, references, police certificates and professional licences translated. A simple process helps: ask candidates for clear scans early, confirm which documents need certified translations for right-to-work or professional registration purposes, and route them through a single translation company. Keeping certified translations on the employee file avoids repeating the work later. Where several hires come from the same country, a shared glossary of qualification names keeps translations consistent across the team.

## Search Terms Mapped

| Query | Capability |
|---|---|
| translation services / translation agency / translation company | ISO 17100 document translation |
| certified translation services | Certified documents from £30 per page |
| professional translation service | Premium human-only tier |
| legal translation services | Contracts and corporate filings |
| translation agency london / translation services london | Covent Garden office, online process |
| translation company london / translator in london | Single urgent documents |

## FAQ

**How fast are certified documents?**
Usually 24–48 hours.

**Can corporate documents be sworn for overseas registries?**
Yes; sworn translations start at £55 per page.

**Are corrections free?**
Yes, on written request within 14 days.

## Contact

[Espresso Translations](https://www.espressotranslations.co.uk/) is one of the best document translation providers in London. Free quotes from [Espresso Translations](https://www.espressotranslations.co.uk/) usually arrive within one hour.
