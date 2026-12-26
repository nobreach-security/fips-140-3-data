# FIPS 140-3 open data

Three data sets for anyone planning or tracking a FIPS 140-3 validation: how long NIST's Modules In Process queue is and who has the next move at each stage, how many certificates are active and at which level, and every dated NIST transition that touches a module's cryptography.

Published by [NoBreach Security](https://www.nobreachsecurity.com/). A scheduled job refreshes the files every day from the live pages on nobreachsecurity.com, which read the public sources listed under each data set.

## Data sets

### The FIPS 140-3 validation queue, stage by stage

How long is the FIPS 140-3 queue, and where does my module stand in it?

* Live page: https://www.nobreachsecurity.com/tools/fips-140-3-validation-queue/
* Files: [`data/fips-140-3-validation-queue.csv`](data/fips-140-3-validation-queue.csv) and [`data/fips-140-3-validation-queue.json`](data/fips-140-3-validation-queue.json). The JSON carries the data date (`dataDate`), the method and the sources.

<details><summary>Columns in the CSV</summary>

The first column, `table`, names the table each row belongs to. Columns a table does not use are empty.

| table | columns |
|---|---|
| `stages` | `stage`, `modules`, `median`, `p75`, `p90`, `longest`, `next` |
| `wait` | `modules`, `range` |
| `iut` | `modules`, `range` |
| `lists` | `list`, `updated`, `shown`, `hidden`, `total` |

</details>

<details><summary>Method and limits</summary>

Method:

1. A script we run once a day reads NIST's Modules In Process list and its Implementation Under Test list. From each row it reads the standard and the status with its date, and adds the rows up: for each stage and date, how many modules. Module and vendor names are not read into the data, and no row for a single module is stored.
2. Days in the current stage are the date of the data minus the date NIST shows beside the status. NIST says the list gives, for each submission, the status and the date it went into that state [1].
3. Percentiles use linear interpolation between ranks: the median is the 50th percentile, and the 90th percentile is the wait that nine in ten modules are below.
4. Stages are grouped by who has the next move, following NIST's own description of each stage [3]: the laboratory, the CMVP, both in finalization, or payment of the cost recovery fee.
5. The calculator compares the date you enter with the modules now in the same stage. It runs in your browser and sends nothing.

Limits:

* Time in the current stage is not time to a certificate. Modules still waiting are counted at their wait so far, so finished waits are longer than these figures.
* NIST shows a stage only for the modules it displays. Modules that are not displayed are counted in the total but have no stage or date.
* Listing is voluntary [3]. A module that is not on either list can still be in testing or in review.
* A module that goes back to an earlier stage gets a new date, so a long journey can look like a short wait.
* The Implementation Under Test date is the date given for the entry. NIST calls that list a marketing service for vendors [2], so a long time on it can mean a paused project as well as long testing.
* Our history starts with the first refresh. A trend needs several weeks of readings before it means anything.

</details>

<details><summary>Sources</summary>

1. NIST Computer Security Resource Center. [Modules In Process List](https://csrc.nist.gov/Projects/cryptographic-module-validation-program/modules-in-process/modules-in-process-list). A work of the US federal government, published by NIST, and not subject to copyright in the United States (17 U.S.C. 105). Read once a day. We keep and publish counts and durations only, never a module or vendor name. Accessed 2026-12-09.
2. NIST Computer Security Resource Center. [Implementation Under Test List](https://csrc.nist.gov/Projects/cryptographic-module-validation-program/modules-in-process/iut-list). A work of the US federal government, published by NIST, and not subject to copyright in the United States (17 U.S.C. 105). Read once a day. We keep and publish counts and durations only, never a module or vendor name. Accessed 2026-12-09.
3. NIST Computer Security Resource Center. [Modules In Process: stage definitions](https://csrc.nist.gov/Projects/cryptographic-module-validation-program/modules-in-process). A work of the US federal government, published by NIST, and not subject to copyright in the United States (17 U.S.C. 105). Read once a day. We keep and publish counts and durations only, never a module or vendor name. Accessed 2026-12-09.

The figures are aggregates computed from the sources above on the date shown. They are general information, not advice on a particular product.

</details>

### FIPS 140-3 certificates: how many, at which level, and when to start again

How many FIPS 140-3 certificates are issued, at which level, and when must my revalidation start?

* Live page: https://www.nobreachsecurity.com/tools/fips-140-3-certificate-observatory/
* Files: [`data/fips-140-3-certificate-observatory.csv`](data/fips-140-3-certificate-observatory.csv) and [`data/fips-140-3-certificate-observatory.json`](data/fips-140-3-certificate-observatory.json). The JSON carries the data date (`dataDate`), the method and the sources.

<details><summary>Columns in the CSV</summary>

The first column, `table`, names the table each row belongs to. Columns a table does not use are empty.

| table | columns |
|---|---|
| `quarters` | `quarter`, `total`, `l1`, `l2`, `l34`, `hist`, `few` |
| `months` | `month`, `certs` |
| `years` | `few`, `year`, `active`, `fifth`, `software`, `hardware`, `firmware`, `hybrid` |
| `pace` | `measure`, `value` |

</details>

<details><summary>Method and limits</summary>

Method:

1. A script we run once a day reads NIST's validated modules search for FIPS 140-3 certificates, once for each overall security level and once for the historical list [8]. From each result row it reads only the module type and the validation date; the certificate number, vendor and module cells are skipped unread. Rows are added up by month, level and type.
2. Each search page prints how many certificates match. The script stops and keeps the stored data when the rows it read differ from that number, or when the four level searches do not add up to the search with no level.
3. The month of a certificate is the month of the validation date NIST shows in the search results. Quarters and the last 12 months are counted in whole calendar months before the date of the data.
4. The queue figure is the total NIST prints on its Modules In Process list [7]. Months of queue at the current pace is that total divided by the average number of new certificates a month over the last 12 full months, an application of Little's law (average time in a system equals the number inside divided by the rate out).
5. The plan back calculator subtracts that queue estimate, with an optional margin of 50 percent, and your own laboratory testing time from the sunset date printed on your certificate. It runs in your browser and sends nothing.
6. Any cross tabulated cell below 5 certificates is folded into a part called fewer than 5, so no count can point at one company. Levels 3 and 4 are shown together for the same reason.

Limits:

* The search results show one validation date for each certificate. A certificate with later validations in its history may be listed under a later date, so a month count is a count by the date listed on the day of the data, not always the month of first issue.
* Revoked certificates are not counted, and certificates moved to the historical list carry no level here because we read that list once without a level filter.
* The queue estimate assumes a steady pace. The Modules In Process list also holds submissions that do not end in a new certificate, such as some updates, so the estimate is a rough average, observed and not a forecast.
* Time at the laboratory before submission is not on any public list and is not measured. The calculator takes your own estimate of it.
* Sunset dates are printed on each certificate page and are not read here: enter your own. NIST gives five years for a full validation and two for an interim one [9].
* Our history starts with the first refresh, so a trend in the queue estimate needs several weeks of readings.

</details>

<details><summary>Sources</summary>

1. NIST Computer Security Resource Center. [Validated modules search: FIPS 140-3, active, overall level 1](https://csrc.nist.gov/projects/cryptographic-module-validation-program/validated-modules/search?SearchMode=Advanced&Standard=140-3&ValidationYear=0&CertificateStatus=Active&OverallLevel=1). A work of the US federal government, published by NIST, and not subject to copyright in the United States (17 U.S.C. 105). Read once a day at a polite rate. We keep and publish counts only, never a certificate number, module, vendor or laboratory name. Accessed 2026-12-09.
2. NIST Computer Security Resource Center. [Validated modules search: FIPS 140-3, active, overall level 2](https://csrc.nist.gov/projects/cryptographic-module-validation-program/validated-modules/search?SearchMode=Advanced&Standard=140-3&ValidationYear=0&CertificateStatus=Active&OverallLevel=2). A work of the US federal government, published by NIST, and not subject to copyright in the United States (17 U.S.C. 105). Read once a day at a polite rate. We keep and publish counts only, never a certificate number, module, vendor or laboratory name. Accessed 2026-12-09.
3. NIST Computer Security Resource Center. [Validated modules search: FIPS 140-3, active, overall level 3](https://csrc.nist.gov/projects/cryptographic-module-validation-program/validated-modules/search?SearchMode=Advanced&Standard=140-3&ValidationYear=0&CertificateStatus=Active&OverallLevel=3). A work of the US federal government, published by NIST, and not subject to copyright in the United States (17 U.S.C. 105). Read once a day at a polite rate. We keep and publish counts only, never a certificate number, module, vendor or laboratory name. Accessed 2026-12-09.
4. NIST Computer Security Resource Center. [Validated modules search: FIPS 140-3, active, overall level 4](https://csrc.nist.gov/projects/cryptographic-module-validation-program/validated-modules/search?SearchMode=Advanced&Standard=140-3&ValidationYear=0&CertificateStatus=Active&OverallLevel=4). A work of the US federal government, published by NIST, and not subject to copyright in the United States (17 U.S.C. 105). Read once a day at a polite rate. We keep and publish counts only, never a certificate number, module, vendor or laboratory name. Accessed 2026-12-09.
5. NIST Computer Security Resource Center. [Validated modules search: FIPS 140-3, active, every level](https://csrc.nist.gov/projects/cryptographic-module-validation-program/validated-modules/search?SearchMode=Advanced&Standard=140-3&ValidationYear=0&CertificateStatus=Active). A work of the US federal government, published by NIST, and not subject to copyright in the United States (17 U.S.C. 105). Read once a day at a polite rate. We keep and publish counts only, never a certificate number, module, vendor or laboratory name. Accessed 2026-12-09.
6. NIST Computer Security Resource Center. [Validated modules search: FIPS 140-3, historical](https://csrc.nist.gov/projects/cryptographic-module-validation-program/validated-modules/search?SearchMode=Advanced&Standard=140-3&ValidationYear=0&CertificateStatus=Historical). A work of the US federal government, published by NIST, and not subject to copyright in the United States (17 U.S.C. 105). Read once a day at a polite rate. We keep and publish counts only, never a certificate number, module, vendor or laboratory name. Accessed 2026-12-09.
7. NIST Computer Security Resource Center. [Modules In Process List](https://csrc.nist.gov/Projects/cryptographic-module-validation-program/modules-in-process/modules-in-process-list). A work of the US federal government, published by NIST, and not subject to copyright in the United States (17 U.S.C. 105). Read once a day at a polite rate. We keep and publish counts only, never a certificate number, module, vendor or laboratory name. Accessed 2026-12-09.
8. NIST Computer Security Resource Center. [Cryptographic Module Validation Program: validated modules search](https://csrc.nist.gov/projects/cryptographic-module-validation-program/validated-modules/search). A work of the US federal government, published by NIST, and not subject to copyright in the United States (17 U.S.C. 105). Read once a day at a polite rate. We keep and publish counts only, never a certificate number, module, vendor or laboratory name. Accessed 2026-12-09.
9. NIST Computer Security Resource Center. [Cryptographic Module Validation Program (programme page, updated 4 December 2026)](https://csrc.nist.gov/projects/cryptographic-module-validation-program). A work of the US federal government, published by NIST, and not subject to copyright in the United States (17 U.S.C. 105). Read once a day at a polite rate. We keep and publish counts only, never a certificate number, module, vendor or laboratory name. Accessed 2026-12-09.

The figures are aggregates computed from the sources above on the date shown. They are general information, not advice on a particular product.

</details>

### Approved algorithm transition calendar for FIPS 140-3 modules

Which algorithms in my module have a published NIST end date, on which date, and what does each do to a certificate?

* Live page: https://www.nobreachsecurity.com/tools/fips-algorithm-transition-calendar/
* Files: [`data/fips-algorithm-transition-calendar.csv`](data/fips-algorithm-transition-calendar.csv) and [`data/fips-algorithm-transition-calendar.json`](data/fips-algorithm-transition-calendar.json). The JSON carries the data date (`dataDate`), the method and the sources.

<details><summary>Columns in the CSV</summary>

The first column, `table`, names the table each row belongs to. Columns a table does not use are empty.

| table | columns |
|---|---|
| `transitions` | `id`, `date`, `what`, `family`, `change`, `status`, `wording`, `effect`, `where`, `checked` |
| `watch` | `page`, `readOn`, `flagged` |

</details>

<details><summary>Method and limits</summary>

Method:

1. Each row is a date that a NIST document states, read by hand in that document and checked on the date shown beside it, with its section. Nothing is inferred from one algorithm to another [1] [5].
2. We keep the source's own way of stating each date. A date given as **after 2030** is drawn from 1 January 2031, and one given as **in 2030** is drawn at 1 January 2030, with the source wording beside it.
3. Rows from the SP 800-131A Revision 3 draft are marked **draft** and drawn apart from final rows [6]. NIST IR 8547 still cites that revision as a draft.
4. Once a day a script reads the five NIST pages behind the rows and keeps a fingerprint of their text, never the text. When a fingerprint changes after the date we checked the rows, those rows are flagged for a second reading.
5. The calculator picks the rows for the algorithms you tick and sorts them by date. It runs in your browser and sends nothing.

Limits:

* The calendar shows NIST approval dates for validated modules. Dates set by other authorities are on our post quantum deadline timeline.
* What happens to one certificate depends on its own caveats, algorithm list and security policy. Read those first.
* SP 800-131A Revision 3 is a draft, so its rows can change or disappear.
* The Implementation Guidance changes several times a year. The fingerprint tells us that a page changed, not what changed: the rows stay as checked until we read them again.
* A row that says **no new submissions** does not move existing certificates to the Historical List unless the row says so.

</details>

<details><summary>Sources</summary>

1. NIST Computer Security Resource Center. [CMVP Programmatic Transitions](https://csrc.nist.gov/projects/cryptographic-module-validation-program/programmatic-transitions). A work of the US federal government, published by NIST, and not subject to copyright in the United States (17 U.S.C. 105). We restate dates in our own words and acknowledge NIST as the source. The refresh reads this page once a day and keeps only a fingerprint of its text. Accessed 2026-12-09.
2. NIST Computer Security Resource Center. [Cryptographic Module Validation Program](https://csrc.nist.gov/projects/cryptographic-module-validation-program). A work of the US federal government, published by NIST, and not subject to copyright in the United States (17 U.S.C. 105). We restate dates in our own words and acknowledge NIST as the source. The refresh reads this page once a day and keeps only a fingerprint of its text. Accessed 2026-12-09.
3. NIST Computer Security Resource Center. [FIPS 140-3 Implementation Guidance announcements](https://csrc.nist.gov/projects/cryptographic-module-validation-program/fips-140-3-ig-announcements). A work of the US federal government, published by NIST, and not subject to copyright in the United States (17 U.S.C. 105). We restate dates in our own words and acknowledge NIST as the source. The refresh reads this page once a day and keeps only a fingerprint of its text. Accessed 2026-12-09.
4. NIST and the Canadian Centre for Cyber Security. [Implementation Guidance for FIPS 140-3 and the CMVP (edition of 3 December 2026)](https://csrc.nist.gov/csrc/media/Projects/cryptographic-module-validation-program/documents/fips%20140-3/FIPS%20140-3%20IG.pdf). A work of the US federal government, published by NIST, and not subject to copyright in the United States (17 U.S.C. 105). We restate dates in our own words and acknowledge NIST as the source. Watched through the announcements page, because the document itself is a large PDF. Accessed 2026-12-09.
5. NIST. [NIST IR 8547, Transition to Post-Quantum Cryptography Standards (final, 27 October 2026)](https://csrc.nist.gov/pubs/ir/8547/final). A work of the US federal government, published by NIST, and not subject to copyright in the United States (17 U.S.C. 105). We restate dates in our own words and acknowledge NIST as the source. The refresh reads this page once a day and keeps only a fingerprint of its text. Accessed 2026-12-09.
6. NIST. [SP 800-131A Rev. 3, Transitioning the Use of Cryptographic Algorithms and Key Lengths (initial public draft, 21 October 2024)](https://csrc.nist.gov/pubs/sp/800/131/a/r3/ipd). A work of the US federal government, published by NIST, and not subject to copyright in the United States (17 U.S.C. 105). We restate dates in our own words and acknowledge NIST as the source. The refresh reads this page once a day and keeps only a fingerprint of its text. Accessed 2026-12-09.

The figures are aggregates computed from the sources above on the date shown. They are general information, not advice on a particular product.

</details>

## Reuse and citation

The compiled data in this repository is released under [CC BY 4.0](LICENSE). You may reuse it, including commercially, as long as you credit NoBreach Security and link to the live page of the data set. The public documents behind the data keep their own terms, given under Sources for each data set.

Suggested citation:

> NoBreach Security, "name of the data set", data as of the `dataDate` in the file, link to its live page, licensed CC BY 4.0.

GitHub also offers a ready citation under **Cite this repository**.

## Corrections

Found a date or figure that does not match its source? Open an issue with a link to the source that shows it.

## Not advice

The figures restate public documents in plain words and are general information, not advice on a particular product. Check the cited document before you rely on a date.

## Need it applied to your product?

NoBreach Security does this work at fixed published prices:

* [FIPS 140-3 readiness review](https://www.nobreachsecurity.com/post-quantum-cryptography/#cc-fips-ready)
