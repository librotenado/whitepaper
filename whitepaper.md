---
title: librotenado
subtitle: An open protocol for accounting data in Europe
version: 0.14
status: Draft
---

> [!NOTE]
> Written anew on 2026-12-30 after the whitepaper rule of falkoss/starterpack (docs/practices.md, "The whitepaper"): why
> and where to, not how far. The former version (0.12) is in this repository's history. How the protocol works is in the
> specification; what is decided, planned and open is in the main repository's docs/design.md and docs/roadmap.md. Notes
> like this one and the section "Open points" stay in the Markdown only – the PDF leaves them out. Statements that are
> not verified yet are marked **OPEN**.

*This paper says why librotenado exists and what it wants to become. What it can do today is in the
[main repository](https://github.com/librotenado/librotenado).*

## 1. The problem

A carpenter in Lille buys oak from a sawmill near Freiburg and sells a staircase to a hotel in Milan. Each of these
transactions is simple. Something was delivered, somebody owes money, the bank says when it arrived. Written down, it
would fit on a postcard.

In the books it becomes something else. The invoice from Freiburg follows one set of rules, the one to Milan another. The
bank reports payments in a third format. The accounts carry the numbers of the French chart of accounts, which mean
nothing to the sawmill's bookkeeper. The tax return wants the same figures again, sorted differently. And if the carpenter
changes the accounting program one day, it turns out that the postcard cannot simply be handed over: the new program keeps
its books in a way of its own.

Bookkeeping is one of the oldest common languages of business. Debit and credit mean the same in Lille, Freiburg and
Milan. The data in which books are kept has no common language. That shows in four places:

- **Moving.** Books travel from one program to another, from a business to its tax adviser, from a parent to the child who
  takes over the shop. They travel through files made for another purpose, and what the file cannot express stays behind:
  which receipt belongs to which entry, what was corrected and why, the finer distinctions of the old accounts.
- **Working together.** An owner, a bookkeeper and an adviser look at the same books, but each often has a copy. Then
  somebody has to find out which one is right.
- **Keeping.** In Germany, books have to be kept for ten years and booking documents for eight [1]. That is longer than
  many a program lives. Data that only its own program can read is a cabinet whose key somebody else holds.
- **Reporting.** Every state wants figures from the books in forms of its own, and the forms change. Each maker of
  accounting software then reads the same rules and builds the same change, and the same work is done once per
  program.

How much this costs all businesses together we do not know; we have found no figures. Whoever has moved books once
knows it for their own case.

## 2. How it came to this

In 1494 the mathematician Luca Pacioli had a thick book printed in Venice. Between algebra and tables of coins it contained
a treatise on double-entry bookkeeping [2]. He had not invented the method; a ledger of Florentine bankers from 1211
already shows clear signs of it [3]. But now it was in print, and it spread across Europe. The idea is so good that it has
hardly changed: every amount is written down twice, where it comes from and where it goes, and if the two sides are not
equal, there is a mistake.

For centuries paper carried this idea, and paper is generous. Anyone who had learned the trade could open a stranger's
ledger and read it.

With the computer, each program got a memory of its own, laid out as its makers saw fit. That was no ill will. There was
simply no agreement on what an entry looks like when a machine keeps it. Agreements came later, one after the other, and
each came from someone who needed one particular part:

- **The auditors.** In 2005 the OECD published the first guidance on a standard audit file for tax, SAF-T, so that
  auditors get data from any accounting system in a readable form [4]. Norway has required all but small businesses to
  be able to produce such a file for periods from 2020 on [5].
- **The banks.** ISO 20022 describes, among many other messages, the account statement that a bank sends to its customer
  [6].
- **The stock exchanges and tax offices.** Listed companies in the EU publish their annual reports in a single electronic
  format [7]. German businesses transmit their balance sheet to the tax office as a prescribed data set [8].
- **The buyers.** A directive of 2014 called for a European standard for the electronic invoice, EN 16931, which public
  authorities have to accept [9].

The invoice is where Europe came closest to a common language. It is also where one can watch the dialects grow. Italy
has required electronic invoices between businesses at home since 2019 [10]. Poland introduced its national system in
stages from February 2026 [11]. Spain has chosen to regulate the invoicing software itself; its rules demand that
every invoice record contain a fingerprint of the one before [12]. France set the start for September 2026, with small
and medium-sized businesses following a year later in issuing [13]. In Germany, only structured data has counted as an
electronic invoice since 2025 [14]. Each country has its reasons, dates, exceptions and additions.

The EU is trying to bring this back together: from July 2030, transactions between businesses across borders are to be
reported digitally, and by 2035 countries with a reporting system of their own must have aligned it with the European
one [15]. That will help the invoice. The books behind it are not its subject.

Perhaps that is no accident. Auditors, banks and tax offices need their part every day and can ask for it. Whoever
wants to take their books along needs the whole, but only once or twice in a lifetime, and seldom sits at the table
where standards are made.

## 3. What there is today

**The standards for the parts** are good, and nobody should replace them. EN 16931 says precisely what belongs in an
invoice, and Peppol, which builds on it, gives everyone who uses it one set of rules for sending it [16]. The
account statement of ISO 20022 says precisely what happened at the bank. But an invoice does not know which entry it became, and
an account statement does not know which invoice it settled.

**SAF-T** goes further. It holds the general ledger, customers and suppliers, invoices and payments, and since its second
version inventory and fixed assets [4]. Norway's tax administration points out that the file also makes it easier to share
data between different accounting systems [5]. Its purpose is the audit, though: a picture of a certain period, taken out of a
system for somebody who examines it. One does not go on working in the picture.

**XBRL Global Ledger** comes closest to what librotenado wants. It is an open standard for recording the details of any ledger
independently of the system, for archiving them, drilling down from a report to the single entry and moving data from
system to system [17]. Whoever wants to connect the ledgers of a large group finds a thought-out vocabulary there. It
describes the entries. How two people keep writing in the same books without a common server, which receipt has to stay unaltered, and
how a national chart of accounts maps onto another are questions that its introduction does not raise.

**Plain-text accounting**, the family of Ledger, hledger and Beancount, has shown something else: books can be a
simple file that a person can read, that needs no vendor, and that several independent programs understand, more or
less [18]. It is the most convincing proof that open bookkeeping data works. The law it leaves to its users: the names
of accounts, tax and official forms are up to whoever writes the file.

**National charts of accounts** are a common language, too, within their borders. France prescribes one that every entity
derives its own from [19]. In Germany the charts published by DATEV, SKR 03 and SKR 04, are the most widely used [20];
they are free to download and updated every year. Between countries there is no dictionary.

**The format of one maker** can become a common language as well. DATEV describes openly the file in which other
programs hand bookings to its own [21]. It is practical and does its job. But it is laid out for one program and for
German account numbers and tax keys, it carries bookings and master data rather than whole books, and one company
decides what it will look like tomorrow.

**The programs themselves** fill the gaps, each with an inner model of its own. How far such a model carries shows as
soon as life does not fit it. Somebody in Germany runs a bicycle shop and a café. Each has books and a result of its
own. For VAT the two are one enterprise, because the law counts everything a person does in business as one [22], so a
single return covers both.

Lexware Office, a German service for the browser, describes openly that an account holds one business only, that data
from several accounts cannot be merged automatically, and that joint returns have to be put together by hand outside
it [23]. An installed program of the same maker, for Windows, can add the two up [24]. What a business is, each
program decides for itself.

So there are standards for the edges of bookkeeping: for what comes in, what goes out and what is examined. For the
middle, the books people work in every day, everybody still builds their own.

## 4. The idea

**One model for the whole of the books, and every existing format a translation of it.**

Translators know the trick. To translate between thirty languages directly, one needs a dictionary for every pair. With one
language in the middle, each needs only one. librotenado wants to be this language in the middle: a description of everything that
belongs in books, from the owner to the entry, the receipt, the report and the return to the tax office. An invoice from Freiburg, an
account statement from Milan and a chart from Paris are translated into it and, where needed, out of it.

This only works if the middle is not the lowest common denominator. That is where the first principle comes from, and the others
follow from what books are.

### The model grows, the translation does not bend

If a country distinguishes something that the model does not know, the model learns it, for everyone. The convenient
alternative would be a remark, a miscellaneous field, a special case for that country. That is how common formats turn into thirty dialects
again. For the same reason every translation has to say what gets lost, if anything does. A gap one knows about can be
handled. A gap that a program quietly fills with a guess ends up in a tax return.

### The original stays the receipt

A translation is a convenience, the invoice as it arrived is the evidence. German tax law, for example, wants the structured part
of an electronic invoice kept intact in its original form [14]. Therefore the original is kept byte for byte, and what the
books need from it stands beside it. If a translation turns out to be wrong ten years later, it can be made again.

### Nothing is overwritten

Proper bookkeeping has no eraser. Whoever makes a mistake strikes the entry with a counter-entry, and both remain
legible. This old rule turns out to be just what computers need to work together: if entries are only ever added and never
changed, two devices can compare which entries the other is missing and hand them over, in any order, as often as they
like, and end up with the same books. No central computer has to decide who is first. The carpenter books on the train without a
connection, the bookkeeper in the office at the same time, and in the evening both have everything.

If every device also links its entries like a chain, each with a fingerprint of the one before, a missing or altered
entry shows. Spain's rules for invoicing software, which take effect in the course of 2027, ask for the same, to make
sure that nothing was skipped or left out [25].

### A person decides

Working apart has a price. Two people may cancel the same entry, or somebody books into a month the other has just
closed. A program could resolve that silently by some rule. For a list of groceries that would be fine. In books it would
be a forgery with good intentions. Such cases therefore go onto a list, a person decides, and the decision itself
becomes part of the books.

### Private by design

Books tell what somebody earns, whom they owe and how they are doing. They should be readable for those who keep and
check them and for nobody on the way. The protocol demands that whatever carries books between devices cannot read
them. And because nobody else can open the books, it demands a way back for those who have lost every device. It does
not say how, because the answer has nothing to do with accounting and will change more often than accounting does.

### Kept as long as needed, then gone

That nothing is overwritten does not mean that everything stays forever. Books name customers, suppliers and
employees, and European law wants data about people kept no longer than its purpose requires [26]. While the law asks
for the books, nothing may disappear from them. Once it no longer does, whoever keeps them must be able to let them
go, and what remains should show that they were erased on purpose and not tampered with.

### Exact, and the same everywhere

Money is counted, not measured: twelve euros forty are 1,240 cents, not a fraction that a computer rounds. And every
content has exactly one way of being written down, so that two programs from two makers arrive at the same fingerprint for the
same entry. Without that, "the same books" would be a matter of opinion.

## 5. The vision

The carpenter in Lille changes the accounting program. It takes as long as copying a folder. Every entry is there, with its
receipt, its corrections and the note from March. The old program could be opened tomorrow, and the books would still be right.

The tax adviser uses other software than the carpenter. Neither notices. They work in the same books, not on two copies
of them, and when both touch the same thing, they see it and talk about it.

One person runs a bicycle shop and a café, teaches music and manages a company. Every activity has its own result, the
tax returns draw on all of them, and nobody adds anything up by hand.

A French group buys a workshop in Freiburg. Nobody retypes a chart of accounts. The accounts from Freiburg can be
seen as French ones, and where the two countries mean different things, the difference has a name.

A parliament changes a form. Today, every maker of accounting software in that country reads the same law and builds the same
change. In future one of them, or a chamber of tax advisers, or the ministry itself writes the translation down once,
with examples to test it against, and all others use it. Makers compete on being pleasant and clever. They no longer compete on who
has typed in the form.

The tax office announces an audit. The auditor gets the year in question and nothing else, can follow every figure
back to its receipt, and can check that nothing is missing.

Somebody writes a small program for one single thing, a cash book for a village festival, a statistic for a co-operative of
farmers. It does not have to become an accounting suite first, because it can read and write books.

And in forty years a historian opens the books of a small company that no longer exists. The family gave them to the
town archive instead of erasing them. Nobody remembers the program they were kept in, and they can be read like a
ledger from Pacioli's time.

That is the aim: **that books belong to those who keep them, and can be read by everyone they are shown to** – in every
program, in every country of Europe, for as long as they are needed.

## 6. Why free and open

A language that somebody owns is not one. If a company could decide who may speak it, what a word means from next year on or what the
dictionary costs, all others would do well to keep their own. This is why librotenado has to be open, more so than any program built on it.

The specification is therefore under CC BY 4.0: anyone may copy it, build on it and take it over into a standard. The
reference library is under MIT, so that it can go into any software, including that of commercial makers. They are expressly
invited. A protocol for accounting data that only free programs understand would have missed its purpose, for the
carpenter does not choose the adviser's software.

The tests belong to it as well. "We support the format" is easily said. Public examples with the expected result let anyone check
whether it is true.

Openness alone does not keep a language together. Anyone may change the specification, but a changed one should carry
a name of its own. Whoever says "librotenado" should mean the same thing, and the tests should be able to show it.

librotenado is published by [falkOSS](https://falkoss.org), which is being founded to work for the common good and
measures itself against its [manifesto](https://github.com/falkoss/manifesto). spezado, its free accounting program,
is the first user. Neither should be the owner of the protocol in the long run. That is why the protocol has had its
own name, its own home and its own paper from the start, and why its rules assume nothing about spezado: it can move
as a whole to an independent body when enough others build on it. Who that will be is for them to decide as well.

## 7. The name

```
LIBRO + TENi + ADO → librotenado
```

*librotenado* is Esperanto for bookkeeping: *libro* (book) + *teni* (to keep) + *-ado* (ongoing action) – book-keeping,
word for word. The dictionary [27] explains it as entering income and expenditure, *en- kaj el-spezoj*, into the books –
the very word spezado, its first implementation, is named after. Esperanto belongs to no nation and takes its roots
mostly from European languages – fitting for a protocol meant to become a European standard. Say *li-bro-te-NA-do*.

The mark is a T-account, the classic picture of bookkeeping. Two short strokes have been taken out of its crossbar and
stand below it: debit and credit, equal in length, so the account balances. The two corners around it mark an excerpt
from a larger, open whole.

## Sources

Web pages retrieved on 2026-12-29 and 2026-12-30.

[1] Abgabenordnung, § 147 (3). <https://www.gesetze-im-internet.de/ao_1977/__147.html>

[2] MacTutor History of Mathematics, University of St Andrews, *Luca Pacioli*.
<https://mathshistory.st-andrews.ac.uk/Biographies/Pacioli/>

[3] Wikipedia, *Double-entry bookkeeping*, "Early evolution".
<https://en.wikipedia.org/wiki/Double-entry_bookkeeping>

[4] OECD, *Guidance for the Standard Audit File – Tax, Version 2.0* (2010), sections 9 to 15.
<https://web-archive-storage.oecd.org/aemint-web-archive-prod/web-archive/31/319f3ea18d49a9a849ac736cc1cb6b6325080f23fcee60705509cf6b00a8af4e.pdf>

[5] Norwegian Tax Administration, SAF-T Financial.
<https://www.skatteetaten.no/en/business-and-organisation/start-and-run/best-practices-accounting-and-cash-register-systems/saf-t-financial/>

[6] ISO 20022, Message Definition Report, Bank-to-Customer Cash Management (camt.053).
<https://www.iso20022.org/sites/default/files/2020-12/ISO20022_MDRPart2_BankToCustomerCashManagement_2020_2021_v1_ForSEGReview.pdf>

[7] European Securities and Markets Authority, Electronic Reporting (ESEF).
<https://www.esma.europa.eu/issuer-disclosure/electronic-reporting>

[8] Einkommensteuergesetz, § 5b. <https://www.gesetze-im-internet.de/estg/__5b.html>

[9] European Commission, European legislation on eInvoicing (Directive 2014/55/EU, EN 16931).
<https://ec.europa.eu/digital-building-blocks/sites/display/DIGITAL/European+legislation+on+eInvoicing>

[10] Agenzia delle Entrate, La fattura elettronica.
<https://www.agenziaentrate.gov.it/portale/web/guest/aree-tematiche/fatturazione-elettronica/guida-fatturazione-elettronica/la-fattura-elettronica>

[11] Ministry of Finance of Poland, scope of mandatory KSeF.
<https://ksef.podatki.gov.pl/informacje-ogolne-ksef-20/zakres-obowiazkowego-ksef/>

[12] Agencia Tributaria, VERI\*FACTU, questions on the "huella" (hash).
<https://sede.agenciatributaria.gob.es/Sede/iva/sistemas-informaticos-facturacion-verifactu/preguntas-frecuentes/huella-hash.html>;
the regulation: Real Decreto 1007/2023, <https://www.boe.es/diario_boe/txt.php?id=BOE-A-2023-24840>

[13] Service Public Entreprendre, Facturation électronique.
<https://entreprendre.service-public.gouv.fr/actualites/A15683>

[14] Bundesministerium der Finanzen, questions and answers on the mandatory e-invoice, questions 1 to 13.
<https://www.bundesfinanzministerium.de/Content/DE/FAQ/e-rechnung.html>

[15] European Commission, VAT in the Digital Age (ViDA).
<https://taxation-customs.ec.europa.eu/taxation/vat/vat-digital-age-vida_en>

[16] OpenPeppol, Peppol BIS Billing 3.0. <https://docs.peppol.eu/poacc/billing/3.0/bis/>

[17] XBRL International, XBRL Global Ledger: Transactional Reporting.
<https://www.xbrl.org/the-standard/what/global-ledger/>

[18] Plain Text Accounting, overview and comparison of the programs. <https://plaintextaccounting.org/>

[19] Autorité des normes comptables, Plan comptable général (1 January 2026), articles 1011-5, 1121-1 and 1131-1.
<https://www.anc.gouv.fr/files/anc/files/1_Normes_fran%C3%A7aises/Plans%20comptables/2026/PCG--1er-janvier-2026.pdf>

[20] DATEV, Standard-Kontenrahmen.
<https://www.datev.de/web/de/berufsgruppenuebergreifend/ratgeber/rechnungswesen/datev-standard-kontenrahmen>

[21] DATEV Developer Portal, DATEV-Format.
<https://developer.datev.de/de/file-formats/details/datev-format/getting-started>

[22] Umsatzsteuergesetz, § 2 (1). <https://www.gesetze-im-internet.de/ustg_1980/__2.html>

[23] Lexware Office, help: several companies in one account.
<https://help.lexware.de/de-form/articles/547978-kann-ich-mehrere-firmen-in-einem-account-verwalten>

[24] Lexware, handbook 2026 for *buchhaltung* and *financial office*, "Konsolidierte Umsatzsteuer-Voranmeldung".
<https://www.lexware.de/fileadmin/support/handbuecher/2026/handbuch_buchhaltung_financialoffice.pdf>; system
requirements: <https://www.lexware.de/systemvoraussetzungen/>

[25] Agencia Tributaria, practical guide, VERI\*FACTU.
<https://sede.agenciatributaria.gob.es/Sede/ayuda/manuales-videos-folletos/manuales-practicos/folleto-actividades-economicas/5-impuesto-sobre-valor-anadido/5_12-veri-factu.html>

[26] Regulation (EU) 2016/679 (General Data Protection Regulation), Article 5 (1) (e).
<https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng>

[27] Reta Vortaro, the free Esperanto dictionary, articles *libr/o* and *spez/o*.
<https://www.reta-vortaro.de/revo/art/libr.html>, <https://www.reta-vortaro.de/revo/art/spez.html>

---

## Open points

- OPEN: figures on what is lost, or what it costs, when books move between programs; none are known to the authors.
- OPEN: XBRL Global Ledger is described after the introduction by XBRL International, not after its taxonomy; how widely it is
  used is not verified.
- OPEN: the state of the French, Polish and Spanish obligations after the dates named here. Spain has postponed its
  own; the dates of 1 January and 1 July 2027 are those of the Agencia Tributaria's page of 30 April 2026 [25].
- OPEN: how erasing books after their retention period is recorded, so that a chain of entries that begins later can
  be told from a damaged one; the specification leaves this open, too (part 0010).
- OPEN: which independent body could take over the protocol, and how.
