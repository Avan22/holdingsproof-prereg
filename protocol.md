# Test protocol, version 2

Draft of Sunday 22 November 2026, approved by the founder on Thursday 3 December 2026 and not yet published. Version 2 follows the choices the founder settled on 5 November 2026 on every item that the draft of Tuesday 3 November 2026 marked Open, and his answers of 8, 16 and 19 November 2026 on the address search, the dates and the rest of the draft. Section 13 lists each change of this draft with the decision behind it, and marked as Proposed the points that waited for his confirmation, those of a second review of sections 3 and 4 item 1 and of the software on 22 November, which he confirmed on Thursday 3 December 2026, before the split. He confirmed the two Proposed points of 19 November on 1 December 2026. Three lines the founder settled on 24 November 2026 are in sections 4, 5 and 6. One line the founder settled on 29 November 2026 is in section 6. Lines the founder settled on 1 December 2026 are in sections 2, 3, 4, 5, 6, 8 and 11, and that day he also confirmed the working day of section 4 item 1, one of the points of 22 November. The point marked Proposed on 1 December 2026 in section 3 he confirmed with them, and he had confirmed those of section 4 on 1 December 2026. Lines the founder settled on 2 December 2026 are in sections 4 and 7. Lines the founder settled on 3 December 2026 are in sections 4 and 5. One line the founder settled on 12 December 2026 was in section 5. One line the founder settled on 13 December 2026 is in section 6. One more the founder settled on 19 December 2026 is in section 6. Lines the founder settled on 19 December 2026 are in sections 3, 5 and 6, and the one in section 5 takes the place of that of 12 December. Every other rule and line stands as it was.

This test is run by an independent service. It has no link to the SEC or any other government body. It names no firm and gives no view on any security.

## 1. What the test asks

Managers who file their own Form 13F, and whose latest holdings table gives values in thousands of dollars where the form asks for dollars, are shown that error in their own public filing. Will at least 4% of those emailed prepay $490 for a year of checks before each filing?

The 4% bar is the rate the business plan's revenue path needs. The test answers whether firms pay at all. It does not prove the plan's revenue forecast, and section 9 says how the result will be read next to that forecast.

## 2. Who is in the test

A manager is a target when all of these hold.

1. In each of the two quarters before the test, June and September 2026, its original holdings report gives at least 90% of the securities that can be checked at about one thousandth of the price other filers reported for the same security, within 10%. A security can be checked when it is reported in shares, is not an option, has a value and a share count above zero, and at least five other filers reported it. The report needs at least five such securities. The same 90% must also hold over the rows that can be checked, each row taken on its own, and there must be at least five such rows.
2. The report does not look like a table with its value and share columns swapped, which is when, for at least half of the securities that can be checked, the share count divided by the value is within 10% of the median price other filers reported.
3. The report's accession number begins with the manager's own CIK, and so did the manager's last report before the SEC's new login system began on 15 September 2025, unless it had none. Since that date the number no longer shows who filed (Belief, since 1,068 filers moved to their own CIK as the prefix between June and September 2025, against 49 to 153 in every other pair of quarters, Known), so the earlier report is the evidence that the manager files its own reports, and no email tells a firm who filed.
4. The state on the cover page of its newer report is one of the 50 states or the District of Columbia. No other place is in scope, Puerto Rico included, as the founder settled on 5 November 2026.

Managers that share a signer, by phone number or name, form one unit, since one person decides for all of them. A unit is split, emailed and counted as one. Every count below is in units. A unit with a manager outside the places in item 4 stays in the test for its managers inside them, and only those are counted or emailed. A unit tied to one of the 30 units of the pilot, whose row of 8 November is in section 13, by a CIK on both or by a signer's phone number or name as above, is left out whole before the split, and the count left out is logged, as the founder settled on 1 December 2026. So no unit the pilot searched, and none that shares a signer with one, is in the test.

Values for the size bands are the values in the newer report multiplied by 1,000, which undoes the error, summed over every manager of the unit, any outside the places in item 4 included. The bands are above $1 billion, $250 million to $1 billion, and under $250 million. Confirmed on 3 December 2026, a unit of $1 billion goes in the first band and one of $250 million in the second, as the script has always done, so the first band is $1 billion and above.

## 3. The split

1. A script with a random number written into it and committed before it runs splits the units within each size band into a contact arm and a holdout. The script stops if any unit in scope is left out of both arms. A band with fewer than two units in scope joins the band next to it in size for the split alone, as the founder settled on 1 December 2026, and each unit keeps its own band in every count by band. The band next to it is the one listed after it in section 2, or for the last band the one before it, and bands are joined again until each group holds at least two. Where bands are joined, each band in this item and in item 2 reads as each group of joined bands, so a joined band's units may all go to one arm. The founder approved both readings on 1 December 2026. Confirmed on 3 December 2026, the script also stops before it writes anything if fewer than two units are in scope in all, or while the script or this protocol differs from its last commit, so the protocol's hash published with the arms is that of the protocol the split ran under.
2. The ratio is three to one in favour of the contact arm, as the founder settled on 5 November 2026. In each band three quarters of the units go to the contact arm, and a fraction of a unit left over is settled by one draw from the same random number. Confirmed on 3 December 2026, to say what the script does, each band is shuffled and has its own draw in turn, in the order the bands are listed in section 2, and the units of a band are taken in the order of their unit numbers read as text, so 1001 comes before 999, before the shuffle. Bands joined under item 1 are shuffled and drawn as one band, in the place of the first of them, under the reading of item 1. The business plan uses one to one, which sends about 40 emails and fails a true 4% rate about half the time (Estimate, the binomial chance of 0 or 1 payers in 40 at 4% is 52%). Three to one sends about 58 to 61 emails if half the contact arm has an address, and then fails a true 4% rate 29% to 32% of the time, with a holdout of about 39 to 41 units (Estimate, the same reckoning on a list of about 157 to 163 units).
3. The split is made before any search for the address of a unit in scope, so both arms stay alike.
4. The SHA-256 hash of each arm's list is published with this protocol before any email is sent, with the hash of the script as it was committed when it made the split and the Python that ran it, its implementation, version and machine, such as CPython 3.13.1 on arm64, so anyone can rebuild the arms on the same Python, as the founder settled on 1 December 2026. The lists stay private. A list is hashed as the CIK numbers of its managers in scope, ten digits each, sorted, one to a line, each line ending in a newline. Confirmed on 3 December 2026, a newline here is a line feed, the byte 0A, with no other line end. The founder settled the three choices below on 5 November 2026.
   - The random number stays private, since anyone could rebuild the list of targets from public filings and the number would then give both arms.
   - The SHA-256 hash of the number alone, written in decimal digits with no newline after them, is published before the list is built, by Wednesday 2 December 2026, which shows that the number came before the target list. The script's own hash cannot show this, since the script is committed again after the number was drawn and its hash is taken at the commit that makes the split. The number holds 128 random bits, so it cannot be found from its hash by trial.
   - One reviewer, whom the founder names in public by Friday 8 January 2027 and who agrees not to name any firm, may check the lists, the number and the script against the hashes. The reviewer may also check a sample of the managers on the target list against their public Forms 13F, to show that the list follows the rule of section 2 that builds it, and is given that rule and the source of the filings with the files, as the founder settled on 19 December 2026. The reviewer's checks are to be done by Friday 22 January 2027. The name is one line added to the repository of section 8 item 1 after the reviewer agrees, and not to the service's website, as the founder settled on 1 December 2026, and on 19 December 2026 in place of the day the reviewer agrees.

## 4. The send list

1. Addresses are found for the contact arm only. Only an address that the firm or the person has published counts, the address of the person who signed the filing or one the firm gives for compliance. No address is guessed. Every contact-arm unit is searched, in the drawn order, in each of the four sources below, in this order, as the founder settled on Sunday 8 November 2026, before any search. No other source is used, such as a directory, a social network, a page behind a login or a contact form.
   1. The SEC's monthly list of registered and exempt reporting advisers on www.sec.gov, the latest before the search starts, looked up by the manager's CIK. It gives the web addresses the firm lists on Form ADV and no email address.
   2. The firm's own website at those addresses. Its home page and the pages it links to whose link or address names contact, team, people, about, compliance, disclosures, legal, privacy, Form ADV or brochure, with any brochure posted there, at most 10 pages for each site. A page that the site's robots rules or terms close to software is not read by software, and a site closed to software that way is not read by the founder either. A site that does not answer gets one more try on the next working day, the same for every unit, and then counts as giving no address.
   3. The firm's latest Form ADV Part 2A brochure on the SEC's adviser site, opened by the founder in a web browser, since that site's robots rules close its brochure pages to software.
   4. Only when the first source gave no website, the website the brochure names, or else the first page of one web search, run by the founder by hand in a web browser with the same search tool for every unit, for the name and city on the manager's cover page. A site counts as the firm's own only if it gives that name and the address or phone number of the cover page. It is then read as in the second source.

   How the software reads these sources, as the founder settled on Thursday 19 November 2026.
   - Source 2 reads the home page, then the terms pages it links to, then each other linked page in the order of the words in source 2, contact first, and follows links from the home page only. It stops at the first page that closes the site to software.
   - The limit of 10 pages counts every page read, the site's terms included.
   - For a unit of several managers, source 1 takes the website of the first manager by CIK that lists one, and the signer is the first manager's by CIK.
   - A website on a social network, such as LinkedIn or Facebook, counts as no website.
   - On a website the software decides whether an address is the signer's, one for compliance or a general one, from the signer's name in the address and the words just before it. In the brochure the founder decides. A general address, such as an info@ address, does not count.
   - Confirmed on 3 December 2026, to say what the software does. An address is the signer's when it holds the signer's name, or holds the first or last name as a whole part with both names near it on either side. It is for compliance when its name holds compliance or cco as a whole part, or when the words just before it, on its own line or the line above, or the words of its link name the CCO, a compliance officer, department or team, or questions on compliance.
   - Confirmed on 3 December 2026, the founder checks the kind of every address by eye on the send sheet before the send list is fixed, and a line whose kind is not the signer's or compliance, or whose address the search did not keep, is not used.
   - Confirmed on 3 December 2026, robots rules are read as RFC 9309 says. The software takes the group for its own name, or else the group for every robot, the longest rule that matches a page wins, and Allow wins a tie. It waits between two requests at least as long as the site's crawl delay asks, and a site that asks for more than 10 minutes counts as closed.
   - Confirmed on 3 December 2026, at most 20 requests for each site, every answer counted, robots rules and redirects included, and no link to a picture or any other file but a page or a PDF is followed.
   - Confirmed on 3 December 2026, a site also counts as closed when its home page refuses the software with an answer of 401 or 403, when a terms page it links to is closed by robots rules, refuses the software or is on another site, and when words on any page read forbid robots, crawlers, scrapers, data mining, harvesting of addresses or data, or automated access to the site. Words such as tax-loss harvesting close nothing. A terms page that does not answer, and a home page that moves to another site, count as the site not answering.
   - A working day here is a US business day, Monday to Friday except US federal holidays, as the founder confirmed on 1 December 2026. So a site that does not answer on Friday 18 December gets its one more try on Monday 21 December. Confirmed on 3 December 2026, if the day of the one more try passes with no run, the site counts as giving no address, and the number of such misses is published with the result.
   - Confirmed on 3 December 2026, for a unit of several managers only its managers in the 50 states and DC count, so the first manager by CIK is the first of those. The brochure of source 3 is that of the manager whose website source 1 took, or else that of the first of them the adviser file lists.
   - Confirmed on 3 December 2026, the phone number of the cover page in source 4 is the one in its signature block.
   - Confirmed on 3 December 2026, the founder takes no address from any website himself. He opens a site from source 4 only to see that it is the firm's own, before the software reads it.
   - Confirmed on 3 December 2026, to be reported with the result. The software names itself and the service's website in every request, as fair access asks, so a firm in the contact arm could see the visit in its logs before any email, which no firm in the holdout can.

   The signer's address comes before a compliance address, as item 1 of section 5 asks, and between two of one kind the one from the earlier source. Each unit's search is one line of a record with the day and each source's result and no address, and the founder's script that reads it refuses a line out of the drawn order. However few addresses are found, the test is read on the units emailed, on the lines of section 6, with no remedy and no change that depends on the count, as the founder settled on the same day.
2. Every contact-arm unit with such an address and a finding the founder has accepted under item 4 goes on the send list, in an order drawn by the same script, up to 100 units. There is no lower cap, as the founder settled on 5 November 2026. The send list is fixed before the first email, and a unit that drops out later is not replaced. The SHA-256 hash of the send list, taken as for an arm's list in section 3, is published before the first email, as the founder settled on 5 November 2026. A line holding a private random number of 128 bits, written as 32 lowercase hex digits and a line feed, comes before the list's lines in what is hashed, as the founder settled on 24 November 2026, since anyone who rebuilt the units in scope from public filings could otherwise try every set of units of the send list's size against a bare hash. The script draws the number once, before the hash is taken, and refuses to draw it again. It stays private with the split's random number, and the reviewer of section 3 item 4 may check the send list against the hash with it.
3. On a unit's send day, the report the target list was built from and every whole report its manager filed on or after that report's filing date, in any quarter, are opened on EDGAR and checked again by the same test, each with median prices from its own quarter. A manager passes only if every one of them still passes, as item 3 of the precision rule in `docs/RULES.md` section 9 says. Both arms get a send day from the drawn order and are checked the same way. On every send day, whichever report is newest, the rows of the report the target list was built from, as read on EDGAR, must also be the rows of the SEC's data set, every field trimmed, as item 3 of the precision rule in `docs/RULES.md` section 9 asks, or the manager counts as no longer passing.
   - A unit each of whose managers has a report among them that no longer passes the 90% test gets no email and is not counted among the units emailed. It stays in its arm for the diagnostic in section 7.
   - A unit that has already filed a newer report still in thousands, with every report since the targeted one still passing, is emailed with rows from the newest report of the latest quarter.
   - If the report the target list was built from cannot be found in the manager's list of filings, the check stops that day and names the unit, and no email goes out until the founder has opened that report on EDGAR by hand.
   - A report of a new quarter filed before the send day cannot be judged from the SEC's data set for that quarter, which comes out weeks after its deadline. It is judged by the same test with medians built the same way, in the same two passes as the target list, from every original report of that quarter that EDGAR's full index lists that day, as the founder settled on 5 November 2026. That index runs to the business day before, as the SEC's page on EDGAR's indexes says, so a report filed on the send day itself is left out of these medians. On reports in thousands filed early, such medians gave the same answer as the full quarter's on 105 of 106 (Known, a count over the SEC data sets for June 2026 and December 2025). The founder checks a finding drawn from such a report by eye on its send day, as item 4 says. If these medians cannot be built on a send day, the units of that day get no email that day, EDGAR's status is checked, and they wait until the next working day. If the medians still cannot be built then, only those of the waiting units whose newer report needs these medians get no email, are not counted among the units emailed and stay in their arm, as under the other reading, and the other waiting units get their email that day, as the founder settled on 1 December 2026. So a unit's first email waits once at most. As the founder settled on 1 December 2026, a unit whose follow-up falls on such a day waits for it in the same way, and if the medians still cannot be built then, a unit whose newer report needs them gets no follow-up and still counts as emailed, as section 5 item 4 treats a report that no longer passes. As the founder settled on 1 December 2026, a working day when sec.gov does not answer the send-day check counts as a day when these medians cannot be built. sec.gov does not answer when a manager's list of filings or a filing the check reads for a unit still gives a server error of 500, 502, 503 or 504, a refusal for too many requests, a file cut short, a timeout or a failed connection, whether at sec.gov or on the way to it, at the fetcher's fifth try, with waits of 5, 15, 45 and 90 seconds between tries. A file that fails in this way while these medians are built makes a day when they cannot be built, as above, and not a day when sec.gov does not answer, since the check can then still tell which waiting units need them. If the working day a unit waited for is also a day when sec.gov does not answer, nothing can tell which of the waiting units need these medians, so every waiting unit gets no email, is not counted among the units emailed and stays in its arm, and a waiting follow-up goes to no one while its unit still counts as emailed. A refusal of access, a 403, makes the fetcher send no request to sec.gov until the founder finds its cause. A send day whose check cannot pass because of a 403, or because requests are still stopped after one, is a day when sec.gov does not answer, whatever the cause of the 403, as the founder settled on 1 December 2026, and like any such day it moves whole days, never chosen units. A wait moves the first emails and follow-ups of section 11 that it touches by one working day, and section 6 item 9 then starts the day after the last follow-up as it falls. If this reading is not built and tested by Friday 8 January 2027, the other reading applies to the whole test, and a unit whose manager filed such a report gets no email, is not counted among the units emailed and stays in its arm. Tested means that its checks on made-up filings pass, that one run on EDGAR in the week of 4 January 2027 has built medians from the reports of that quarter filed so far, and that medians built from EDGAR for the quarter ended September 30, 2026 have been compared with the medians of the SEC data set for that quarter and give the same verdict on every report in thousands that the target list counts, among those both sides hold, as the founder settled on 1 December 2026. If even one verdict differs, the other reading applies to the whole test. As the founder settled on 1 December 2026, a comparison that judges no report does not count as tested, and a report the build of medians from EDGAR skipped is one EDGAR's side does not hold, so it is left out of the verdicts, and the number skipped is published with the result. A comparison that judges no report may run again until Friday 8 January 2027, and it does not by itself send the test to the other reading, as the founder settled the same day. As the founder settled on 2 December 2026, the comparison that counts uses the medians built from EDGAR on Monday 16 November 2026, the quarter's deadline, from the reports of that quarter that EDGAR's indexes listed then, a build made before the SEC's data set for that quarter came out, whose file has the SHA-256 39deb7b9db021ac0981a12d735407ea0598062b241240d362a72001a0a88876f. No other build of medians for that quarter is compared. The send day also stops if the quarter of the report the target list was built from has no medians, which is not expected since the list is built from that data set.
4. The founder checks every finding by eye against EDGAR from Monday 4 to Friday 8 January 2027, before the send list is fixed. A unit whose finding the founder rejects then does not go on the send list and stays in its arm, and the number of such rejections is published with the result. Once the send list is fixed, a unit leaves the count of units emailed only through the test of item 3, which has no judgment in it. On its send day the founder checks again by eye any finding drawn from a newer report. A unit whose finding is rejected then gets no email but still counts as a unit emailed, so no choice made once payments can come in moves the lines in section 6. One more line is published with the send list's hash, as the founder settled on 3 December 2026, in the form `hand checks record, N lines, sealed SHA-256 H`, where N is the number of lines in the private record of these checks when the send list is fixed, and H is the SHA-256 of a line holding the send list's private number of item 2, then the record's header and those N lines, so the reviewer can check the published number of rejections against the record.
5. The holdout gets no outreach email or other approach from this service until the second diagnostic in section 7 has been read. If a firm in the holdout writes in first, it gets an answer to what it asked and nothing more, and the number of such firms is published with the result.

## 5. The offer and the messages

1. One plain email to the address found under section 4 item 1, the signer's where there is one. A compliance address with no name beside it on its page gets the email with the address alone on its To line, and the email opens Dear Chief Compliance Officer, or with the title the page gives, as the founder settled on 1 December 2026. It shows two rows from the firm's own filing, with the share count, the reported value and the median price other filers reported, states the form's rule that values are given to the nearest dollar, citing Special Instruction 8, and links to a private page with the full finding and a free check of the firm's next draft. The page comes down within one working day when the firm files a fixed report, when it disputes the finding, when it asks for the page to come down, or when a later check no longer finds the error, each takedown on the founder's go, as the founder settled on 3 December 2026. A disputed page can go back up after the founder's review.
2. One offer. $490 prepaid, covering one filing manager's next four quarterly Form 13F reports, those due on or after the day of payment, with a check before each, reminders of the filing deadlines and of the SEC's login rules, and a tool to build the firm's Form N-PX by August 31, 2027. The refund is full, for any reason, if the firm asks within 30 days of paying. If the N-PX tool is not ready by August 31, 2027, the firm can ask for $245 back, half the price, by the last day of its plan. The plan lasts 12 months from the day of payment, or until the fourth report's due date if that is later, and does not renew by itself. Until CUSIP Global Services licenses the data, the plan includes every check that needs no list of CUSIPs, among them the check for a table whose typical holding is priced under a dollar. From the licence's first day it adds the check of each row against the median price other filers reported and the checks against the SEC's list of Section 13(f) securities. The founder settled this on 19 December 2026, in place of the lines of 12 December 2026. It moves no count and no line in section 6. The founder settled these on 3 November 2026, the refund for any reason, the last day and the renewal on 5 November 2026, and the four reports and the plan's length on 8 November 2026.
3. Every email meets US law on commercial email, with an accurate sender and subject, a clear statement that it is an offer, a working way to opt out that is honoured within one working day, and a postal address.
4. One follow-up outreach email to each unit that has not replied, paid, opted out or had its email bounce, seven days after its first email, moved to the next working day if that is a holiday. On its own day the unit is checked again by the test of section 4 item 3, and no follow-up goes about a report that no longer passes. The follow-up is only about the report of the first email, so a unit whose manager has filed a newer whole report since then gets none. A unit that gets no follow-up for either reason still counts as emailed, since its first email went. No second address is tried. There is no third message.
5. Sends are spread over five working days, about 10 to 20 a day. None goes on a US federal holiday, and no outreach email goes on or after the deadline day. An answer to a firm that writes in, and the delivery of what a firm bought, are not outreach.

## 6. What counts

1. The units emailed are the units on the send list less those the test of section 4 item 3 took off it. A unit on the send list that got no email for any other reason, a finding rejected on its send day included, still counts as emailed.
2. Only completed payments count, made by or for a unit emailed, on or after its first email and by the end of the deadline day, US Eastern time. A payment from any other unit, one made before that unit's first email, or one that names no manager in the test, is reported next to the result and not counted. A unit counted as emailed under item 1 that got no email has no first email, so no payment from it counts.
3. A payment is completed when the payment provider, or the bank for a transfer, shows the whole $490 as paid, and its time is the time on that record, read in US Eastern time. It counts whatever fee the route takes. A part payment counts from the time the rest is paid. A payment belongs to the unit of the manager named on the order or the invoice.
   - The routes are a card payment through Paddle and an invoice paid by bank transfer, as the founder settled on 5 November 2026. Every route is live and tried by Friday 8 January 2027, and the checker is live for paying firms by Monday 11 January 2027, so a firm that pays on its first email can check its next draft.
4. A unit that pays more than once counts once, and one person or firm who pays for several units counts once.
5. A bounced email still counts as a unit emailed.
6. Replies of interest are not payments.
7. A payment whose refund is asked for by the end of the deadline day does not count, as the founder settled on 5 November 2026. The rule reads when the refund was asked for, by email or through the payment provider, not when it was paid, since the founder controls when a refund is paid. Every refund is reported with the result, as section 9 says.
8. From Wednesday 17 February 2027, or a later date the founder sets, the founder may email managers found from public SEC filings outside the test. No such email goes to a unit in either arm, or to any manager whose report is signed by a signer or from a phone that signs for a unit in either arm, and no payment from such an email counts toward the test's result. The founder settled this on 24 November 2026.
9. A manager whose newer report gives the United Kingdom on its cover page, and that meets items 1 to 3 of section 2, is outside the test under item 4 of section 2. From the day after the test's last follow-up, Wednesday 27 January 2027 on the dates of section 11, to Friday 12 February 2027, the founder may email such a manager about its own report, with the checks of section 2 and of section 4 item 3 and the founder's check by eye of section 4 item 4. Managers that share a signer, by phone number or name, are emailed as one, as a unit is. Their addresses are found from the day after the test's last first email, Wednesday 20 January 2027 on the dates of section 11, from the sources of section 4 item 1 in their order, outside the test, as for the pilot of section 13. No such email goes to a manager in a unit in either arm, to any manager whose report is signed by a signer or from a phone that signs for a unit in either arm, or to any manager the founder judges by eye to be one group with a unit in either arm. No payment from such an email counts toward the test's result, and each is reported next to it. The founder settled this on Sunday 29 November 2026.
10. From Monday 26 April 2027 the founder may send one email to each manager that filed a restatement of its Form 13F report for the quarter ended 31 December 2026, as EDGAR's index shows, if the manager is in no unit in scope and shares no phone or signer's name with one. The email names the restatement and no finding of the check. Any reply or payment it brings is reported next to the result and not counted in it. The list holds every such manager whose restatement was filed from Wednesday 27 January to Friday 23 April 2027, read from EDGAR's daily index no more than once a day, and leaves out every manager in a unit in scope, in either arm, and every manager that shares a phone or a signer's name with one. There is no follow-up. The founder settled this on Tuesday 1 December 2026.
11. From Monday 4 January 2027, or a later date the founder sets, the founder may email public companies that file no Form 13F, found from their own SEC filings, to offer a check of their insiders' Section 16 reports. No such email goes to a unit in either arm, or to any company whose filings are signed by a signer or from a phone that signs for a unit in either arm. No such email goes from the test's sending domain, and no payment from such an email counts toward the test's result. The founder may also email law firms that gave the legal opinion on such a company's registration statement, from Monday 4 January 2027, or a later date the founder sets, to offer the same check, under the same limits, and to no firm that acts for a unit in either arm, as far as public filings show. The founder settled this on Sunday 13 December 2026, and the sentence on law firms on Saturday 19 December 2026. He moved its first day from Monday 8 February to Monday 4 January 2027 on Saturday 19 December 2026.

| Result | Units emailed that paid, by the end of the deadline day | Next step |
|---|---|---|
| PASS | At least the larger of 3 and 4% of the units emailed, rounded up. So 4 when 76 to 100 are emailed and 3 when 75 or fewer are | Build version 1 and run the next round at the following deadline |
| MIDDLE | 2 or 3 when 76 to 100 are emailed, or 2 when 75 or fewer are | Repeat once at the next deadline with the same lines, then stop if it does not pass |
| FAIL | 0 or 1 | Stop, and deliver or refund any order in full |

Fewer than 60 emailed. The lines above for 75 or fewer apply, as the founder settled on 5 November 2026. The business plan says the test then becomes a simple count of paid orders and gives no lines for it. At 50 emailed a true 4% rate then fails about 40% of the time and a true 1% rate fails about 91% of the time (Estimate, the binomial chance of 0 or 1 payers). At 20 emailed a true 4% rate fails about 81% of the time (Estimate, the binomial chance of 0 or 1 payers). A FAIL at that size will be reported as weak evidence.

A MIDDLE repeat covers the same arms, as the founder settled on 5 November 2026, with each unit checked again on the next quarter's reports by the same tests. Contact-arm units that have not paid, opted out or had an email bounce get one new email and one follow-up, the holdout stays silent, and the lines are counted on the units emailed in the repeat.

The business plan's top-up from filers with other kinds of error is not used, as the founder settled on 5 November 2026, since those findings do not meet the test in section 2. A short send list is read on the lines for 75 or fewer.

## 7. Diagnostics

These explain a result and cannot turn a FAIL into anything else. The first is read from the reply log after the deadline. For the second, each manager's newest report for the quarter of the test is read again from EDGAR, by filing date, by the same code as the send-day check, skipping an amendment that only adds holdings, and judged by the 90% test with median prices from the SEC data set that holds that quarter. The last four such sets carry dates 14 to 19 days after their deadlines (Known, the Last-Modified dates the SEC gave the files), so it follows the result by two to three weeks.

1. The share of units emailed that sent a reply from a person. Under 3% is a warning about delivery or the message.
2. The share of units in the whole contact arm whose report for the quarter no longer passes the 90% test, against the same share in the whole holdout. A unit counts as no longer flagged only when every one of its managers in scope filed a report for the quarter that no longer passes, and a unit with no report counts as still flagged, in both arms alike. Without any contact, of managers that passed the 90% test over securities in two quarters in a row and filed a report the next quarter that could be judged, 6.0% to 13.6% no longer passed it, over the twelve quarter pairs that end from June 2023 to June 2026 other than the pair ending September 2025, when EDGAR Next began and 17.4% did. The last three pairs gave 6.0% to 7.7% (Known, a count over the SEC data sets). That count is over managers, not units, and a manager with several reports in a quarter passed if any of them did, so it is a guide to the holdout and not the same measure. The business plan gave 6% to 9% on its own measure. A gap under 10 points, the contact arm above the holdout, is weak evidence either way, and shows neither that firms acted on the message nor that they did not. The contact arm includes units that got no email for want of a published address, which narrows the gap.

As the founder settled on 2 December 2026, this records that before the split, on Tuesday 1 December 2026, the company page of this service on LinkedIn invited 300 of the founder's own first-degree connections in finance roles to follow it, many of them at US investment managers, that the page names no firm, that its About is drawn from the words of the service's website, that its tagline names values entered in thousands among the errors the service looks for, and that no count of the invitees is made in either arm.

## 8. Rules

1. Nothing in this protocol changes after it is published. It is published in one public git repository, and each later part, the hashes, the result and the readings, is added as a new commit that changes no earlier file.
2. No firm is named in public, in the result or anywhere else.
3. The result is published the day after the deadline against the lines above.
4. From the first email until the result is published, the founder and this service post nothing in public about this error, the quarterly census included. Pages that describe the service, live before the first email and unchanged in what they say about this error until the result, such as the website and the service's profile pages, are not posts.

## 9. Second reading

Next to the result, two readings are published that cannot change it.

1. The paying rate applied to the measured pool of managers still in error, as a forecast of revenue twelve months on, set against the plan's forecast.
2. Refunds asked for in the 30 days after each payment, published on Friday 19 March 2027, once the last of those windows has closed.

## 10. Later checkpoints

New modules stop if the units that paid are under 2% of the units emailed in the February and May rounds, a unit emailed in both rounds counted twice, as the founder settled on 5 November 2026. Since 3 December 2026 the units that paid are counted from every pool, the test's and every other, not the thousands pool alone. Each round counts its units emailed as section 6 does, so a follow-up adds nothing to the count. The business plan stops new modules if fewer than 20 firms have paid after the May 2027 round, a line set for a November start on a larger pool, and on the measured pool that line would stop new modules even at a true 4% rate under a February start (Estimate). A MIDDLE result in February repeats on Monday 17 May 2027, and the check that some firm has paid by 30 April 2027 stays.

The line counts whole payers, so the chance of a stop jumps where 2% of the emails passes a whole number. The table gives it at each side of every step from 80 to 290 emails (Estimate, the binomial chance of that many paid or fewer). From 80 to 290 emails it runs from 2.4% to 22.6% at a true 4% rate. At about 143 to 286 emails, the sizes the plan's model gives for the two rounds, it runs from 2.7% to 14.2% at a true 4% rate, the highest at 151, and from 80.9% to 95.8% at a true 1% rate (Estimate, the same binomial at every size in that range). A stop just past a step is read as the weak signal it is.

| Emails in the two rounds | A stop at this many paid or fewer | Chance of a stop at a true 4% | At a true 1% |
|---|---|---|---|
| 80 | 1 | 16.5% | 80.9% |
| 100 | 1 | 8.7% | 73.6% |
| 101 | 2 | 22.6% | 91.9% |
| 150 | 2 | 5.8% | 80.9% |
| 151 | 3 | 14.2% | 93.4% |
| 200 | 3 | 4.0% | 85.8% |
| 201 | 4 | 9.3% | 94.7% |
| 250 | 4 | 2.7% | 89.2% |
| 251 | 5 | 6.2% | 95.8% |
| 290 | 5 | 2.4% | 92.7% |

## 11. Dates

The test runs to a deadline of Tuesday 16 February 2027. The founder chose it on 3 November 2026 over Monday 16 November 2026. A November email would have come from a domain a few days old, about half these filers have filed a week before the deadline against about 5% to 18% at four to five weeks, and November left a day or two for each of the steps the law and this protocol need (Belief).

| Date | Step |
|---|---|
| By Wednesday 2 December 2026 | Hash of the random number published, with the founder's go-ahead that day. The number was drawn and committed on Tuesday 3 November 2026 |
| Thursday 3 and Friday 4 December | Target list built from the SEC data set that covers September to November 2026, once it is out |
| By Friday 4 December | Split script reviewed on made-up lists |
| Monday 7 December | Sections 3 and 4 item 1 approved by the founder with the pilot's result in hand, since the split and the search follow them, then with his go-ahead that day the split run and committed, and the hashes of both arms, of the split script at that commit and of the protocol as it then stands published |
| Monday 7 to Friday 18 December | The rest of the protocol reviewed |
| Tuesday 8 to Friday 18 December | Address search for the contact arm only, in the drawn order, with the SEC's adviser file the latest on 8 December. Monday 21 December for the one more try of a site that did not answer on 18 December |
| By Friday 18 December | Protocol published, with any change since 7 December in section 13 and none to sections 3 or 4 item 1, with the founder's go-ahead that day |
| From Monday 21 December | Finding pages built and emails written, none sent |
| Monday 4 to Friday 8 January | Founder checks every finding, then the send list is fixed |
| By Friday 8 January | Every payment route live and tried, the reviewer of the hashes named, and the reading of section 4 item 3 for a report of a new quarter built and tested, or the other reading applies |
| By Monday 11 January | Hash of the send list published, with the founder's go-ahead that day, and the checker live for paying firms |
| Tuesday 12 to Friday 15 January and Tuesday 19 January | First emails |
| Monday 18 January | Martin Luther King Jr. Day, no sending |
| Tuesday 19 to Tuesday 26 January | Follow-ups, seven days after each first email |
| Monday 15 February | Washington's Birthday |
| Tuesday 16 February | Deadline, payments counted to the end of the day, US Eastern time |
| Wednesday 17 February | Result published |
| Wednesday 17 February | Reply rate read |
| From about Wednesday 3 March | Second diagnostic read from the SEC data set for December to February |
| Friday 19 March | Refunds asked for in the 30 days after each payment published |

If the SEC data set comes out late, every step from the target list on moves by the same number of days, and the search still starts the day after the split, as the founder settled on Thursday 19 November 2026.

## 12. Changes from version 1

| Change | Reason |
|---|---|
| Dates moved to the chosen deadline | Version 1 set the first emails for 2 and 3 November 2026, which have passed |
| Targets on stricter tests, at least 90% of securities and of rows near one thousandth, no swapped columns, and the manager's own CIK as the prefix of its report and of its last report before the new login system | Version 1 counted 284 targets, of which 229 pass these tests (Known). The rest seem to include firms filed for by an agent and tables in thousands only in part (Belief) |
| The 50 states and DC only | Other countries have their own email laws, and the founder chose to add no other place, Puerto Rico included |
| Units of managers that share a signer | One person deciding for several managers could pass the test alone |
| A split of three to one in favour of the contact arm, where the plan split one to one | At one to one the test fails a true 4% rate about half the time (Estimate) |
| One send-day check, the same in both arms | Firms that correct their filing before the send must be treated alike in both arms |
| No top-up from other errors | Those findings do not meet the test for a whole table in thousands |
| A payer who pays for several units counts once | One decision maker could pass the test alone |
| A gap under 10 points in the second diagnostic read as weak evidence, where the plan read it as the message not acted on | The contact arm includes units that got no email for want of an address, which narrows the gap |
| The holdout hears nothing until the second diagnostic is read, where the plan kept it silent until the deadline | An email to the holdout before then would narrow the gap the diagnostic measures |
| The founder's check by eye made before the send list is fixed, and a unit held back on its send day still counted as emailed | So no choice made once payments can come in changes the count the lines are read on |
| A completed payment defined, and the checker live by Monday 11 January 2027, where the plan named the routes and had the checker live a week before the deadline | The plan's dates were for November, and a firm that pays on its first email should be able to use what it paid for |
| A refund read by when it was asked for | The founder controls when a refund is paid |
| The hash of the random number alone published before the target list is built | The script still changes after that date, so its hash could not show that the number came first |
| No post about this error in public from the first email to the result | A post could reach firms in either arm |
| The plan's timestamped public repository is one public git repository, each later part added as a new commit | So the history shows when each part was added |
| No next test named after a FAIL, where the plan names the Japan monitor's pre-sale | Which test comes next is a separate choice and does not change how this one is read |
| Sends over five working days, where the plan used two | Fewer emails a day from a new domain are less likely to be filtered as spam (Belief) |
| The second diagnostic read from the SEC data set two to three weeks after the deadline, where the plan read EDGAR | The 90% test needs the quarter's own median prices, which the data set gives |
| Four quarters of checks in place of four checks, with the price check and the checks against the SEC's list in the plan from the day CUSIP Global Services licenses the data | A checker that runs on the firm's own computer cannot count checks, and the price file and the SEC's list are keyed by CUSIP numbers, whose use CUSIP Global Services licenses |
| A full refund for any reason asked for within 30 days of paying | With no limit, the plan's rule on the share of refunds could not be read |
| The Form N-PX tool kept as a promise, with $245 back if it is not ready by August 31, 2027 | A firm that pays for the tool should get it or part of its money back |
| Lines under 60 emailed set in advance | Version 1 gave none |
| A second reading and restated later checkpoints | A PASS is not proof of the plan's forecast, and the May 2027 line was set for a larger pool |
| A report of a new quarter filed before its send day judged on that quarter's medians from EDGAR so far | Its quarter's data set comes out weeks after the deadline, and the quarter before's medians would drop nearly every such firm as fixed |
| The hash of the send list published before the first email | The PASS line steps from 3 to 4 between 75 and 76 emailed, so the send list is fixed in public before any reply comes in |
| A refund asked for by the deadline not counted | A firm that took its money back did not prepay |
| A MIDDLE repeat on the same arms | It keeps the holdout for a second reading of the diagnostic and needs no new split |

## 13. Changes in version 2

The founder settled each choice in the first table on Thursday 5 November 2026, unless the row gives another day. The D numbers are the labels of his private log of decisions. Every threshold, line and rule that none of them changed stands as it was in the draft of Tuesday 3 November 2026.

| Section | Change | Decision |
|---|---|---|
| Opening | Version 2, with no Open item left | All below |
| 2, item 4 | The 50 states and DC only, Puerto Rico and every other place left out | D11 |
| 3, item 2 | Three to one in favour of the contact arm, and how a fraction of a unit left over in a band is settled | D16 |
| 3, item 4 | The random number stays private, the hash of the number alone is published by Wednesday 2 December 2026, and one reviewer is named in public by Friday 8 January 2027. How a list is hashed is written out, and the reason the script's hash cannot date the number is stated again, since the ratio is now in the script | D7 |
| 4, item 2 | No cap under 100, and the hash of the send list published before the first email | D16 and D35 |
| 4, item 3 | A report of a new quarter judged on medians from EDGAR so far, the other reading for the whole test if that is not built and tested by Friday 8 January 2027, what tested means, and no email on a day these medians cannot be built | D34 |
| 4, item 1 | The four sources of the address search, in a fixed order for every contact-arm unit, which address comes first, the record of each search with no address in it, and the reading on the units emailed however few addresses are found, settled on Sunday 8 November 2026 before any search | Few addresses |
| 4, item 1 | A pilot of the search on 30 units outside the test, before the split, settled on Sunday 8 November 2026. They are drawn by a seed committed first, in the same size bands, from managers that file their own reports but whose June 2026 report is not in thousands by section 2, so none can be a target, and none shares a signer with a possible target. They are searched in the same order with the same record, no address kept and no one contacted. No rule of this protocol changes, and the pilot's count and result are published with the test's result | Few addresses |
| 5, item 2 | The plan counts the next four quarterly reports due on or after the day of payment, and lasts 12 months or until the fourth report's due date if that is later, settled on Sunday 8 November 2026 | D46 |
| 6, item 2 | A payment counts only if it is made on or after its unit's first email, so a payment that came before the email is reported next to the result and not counted, settled on Monday 16 November 2026 before any payment route opened | Step 20 |
| 6, item 3 | The routes, a card payment through Paddle and an invoice paid by bank transfer | D5 |
| 6, item 7 | A refund asked for by the deadline does not count | D35 |
| 6, under the lines | The lines for 75 or fewer apply under 60 emailed, and the choice of no verdict below a floor is dropped | D18 |
| 6, under the lines | A MIDDLE repeat covers the same arms | D35 |
| 6, under the lines | No top-up from other errors, so a short send list is read on the lines for 75 or fewer | D14 |
| 10 | New modules stop if the units that paid are under 2% of the units emailed in the February and May rounds, and how each round is counted | D19 |
| 11 | The founder's go-ahead on the day for the hash of the number and the hash of the send list, and the date for the reading of section 4 item 3 | D7, D34 and D35 |
| 12 | Rows brought up to date for the places, the split and the top-up, and four rows added for the new rules | D11, D14, D16, D34 and D35 |

The founder settled each choice below on Thursday 19 November 2026, except the two marked Proposed, which he confirmed on Tuesday 1 December 2026. None of them moves a threshold or a line.

| Section | Change | Decision |
|---|---|---|
| Opening | The draft brought up to date with the founder's answers of 16 and 19 November 2026 | Step 20 |
| 3, item 3 | The split comes before any search for the address of a unit in scope, where it said any search for an email address, since the pilot searched units outside the test before the split | Step 20 |
| 4, item 1 | A site closed to software by its robots rules or terms is not read by the founder either, and a site that does not answer gets one more try on the next working day, the same for every unit, and then counts as giving no address | Step 20 |
| 4, item 1 | How the software reads a site, which website and signer a unit of several managers takes, a page on a social network counted as no website, who decides the kind of an address, a general address not counted, and each web search of source 4 run by the founder by hand | Step 20 |
| 4, item 3 | Notes on how this item came about, and three phrases asking for the founder's approval, taken out, with no rule changed | Step 20 |
| 4, item 3 | A report of a new quarter judged on medians from what EDGAR's full index lists on the send day, which runs to the business day before, where it said on EDGAR that day | Step 20 and D34 |
| 4, item 3 | When these medians cannot be built, the units of that day wait, EDGAR's status is checked, and if the medians still cannot be built, those units get no email, are not counted among the units emailed and stay in their arm, where the day stopped until they could be built. Proposed, a wait of one working day | Step 20 and D34 |
| 4, item 3 | Tested also asks that medians built from EDGAR for the quarter ended September 30, 2026 are compared with the SEC data set's for that quarter | Step 20 and D34 |
| 5, item 1 | The email goes to the address found under section 4 item 1, the signer's where there is one, where it said the person who signed the filing, and the finding page comes down within one working day of a fixed report, a dispute or a later check that no longer finds the error | Step 20 |
| 5, item 4 | The follow-up's unit checked again on the follow-up's own day, with no follow-up about a report that no longer passes, and the unit still counted as emailed. Proposed, the follow-up only about the report of the first email, as the code has done since the outreach was built | Step 20 |
| 6, item 2 | A unit counted as emailed that got no email has no first email, so no payment from it counts | Step 20 |
| 8, item 4 | Pages that describe the service, live before the first email and unchanged until the result, are not posts | Step 20 and D48 |
| 11 | The split and its hashes on Monday 7 December, the split script reviewed and sections 3 and 4 item 1 approved by Friday 4 December, the search from Tuesday 8 to Friday 18 December, and every step from the target list on moved alike if the data set is late | Step 20 and few addresses |

Each change below was proposed on Sunday 22 November 2026, after a second review of sections 3 and 4 item 1 and of the software that splits the units and searches for addresses, and the founder confirmed each on Thursday 3 December 2026, before the split and before the pilot's full result. The row for section 3 item 1 is changed by the table of 1 December below, and the working day of the rows for section 4 item 1 and section 11 was confirmed that day. Most say in words what the software does. None of them moves a threshold or a line.

| Section | Change | Decision |
|---|---|---|
| Opening | The Proposed points of 22 November named | Step 20 |
| 2, item 3 | A unit of $1 billion in the first band and one of $250 million in the second | Step 20 |
| 3, item 1 | The script also stops on a band of fewer than two units in scope, or while the script or this protocol differs from its last commit | Step 20 |
| 3, item 2 | Each band shuffled with its own draw, in the order of section 2, from its units in the order of their unit numbers read as text | Step 20 |
| 3, item 4 | A newline is a line feed, the byte 0A | Step 20 |
| 4, item 1 | Which address is the signer's and which is for compliance, written out | Step 20 |
| 4, item 1 | The founder checks the kind of every address before the send list is fixed, and a line of another kind or an address the search did not keep is not used | Step 20 |
| 4, item 1 | Robots rules read as RFC 9309 says, a site's crawl delay kept, and one above 10 minutes counted as closed | Step 20 |
| 4, item 1 | At most 20 requests for each site, and no file followed but a page or a PDF | Step 20 |
| 4, item 1 | The other cases in which a site counts as closed or as not answering | Step 20 |
| 4, item 1 | A working day is a US business day, the one more try of 18 December made on 21 December, and a missed one more try counted as no address and published | Step 20 |
| 4, item 1 | Only the managers in the 50 states and DC count for a unit of several, and whose brochure is read | Step 20 |
| 4, item 1 | The cover page's phone number is the one in its signature block | Step 20 |
| 4, item 1 | The founder takes no address from any website himself and opens a site from source 4 only to see that it is the firm's own | Step 20 |
| 4, item 1 | The visit a firm in the contact arm could see in its logs, reported with the result | Step 20 |
| 11 | Monday 21 December for the one more try of a site that did not answer on 18 December | Step 20 |

The founder settled each change below on Tuesday 24 November 2026. None of them moves a threshold or a line.

| Section | Change | Decision |
|---|---|---|
| Opening | The changes of 24 November named | D35, D10 and D54 |
| 4, item 2 | A private random number of 128 bits on the first line of what the send list's hash is taken from, drawn once by the script and kept private with the split's number | D35 |
| 5, item 2 | Median prices worked out on the buyer's own computer from the SEC's data set, only if CUSIP Global Services confirms in writing by Monday 11 January 2027 that this needs nothing from the service, with every check still free. Replaced on 12 December 2026, as that day's table below says | D10 |
| 6, item 8 | Email outside the test from Wednesday 17 February 2027, to no unit in either arm and no manager tied to one by a signer or a phone, with no payment from it counted | D54 |

The founder settled each change below on Sunday 29 November 2026. None of them moves a threshold or a line.

| Section | Change | Decision |
|---|---|---|
| Opening | The change of 29 November named | D49 |
| 6, item 9 | Email to managers in the United Kingdom outside the test, from the day after the test's last follow-up to Friday 12 February 2027, with addresses found from the day after its last first email, to no unit in either arm and no manager tied to one by a signer, a phone or a group, with no payment from it counted | D49 |

The founder settled each change below on Tuesday 1 December 2026, and confirmed the points of 19 November marked Proposed. None of them moves a threshold or a line. The point of 1 December marked Proposed below he confirmed on Thursday 3 December 2026.

| Section | Change | Decision |
|---|---|---|
| Opening | The changes of 1 December named, the two Proposed points of 19 November confirmed, and the day of the founder's approval of the Proposed points of 22 November | Step 20 |
| 2 | A unit tied to a pilot unit by a CIK, a phone number or a signer's name is left out whole before the split, and the count left out is logged, where nothing said what happens if the September data set ties one | Step 20 |
| 3, item 1 | A band with fewer than two units in scope joins the band next to it in size for the split alone, where the Proposed point of 22 November stopped the split. Which band is next to it, and each band read as each group of joined bands, approved the same day. Proposed, the stop moved to fewer than two units in scope in all | Step 20 |
| 3, item 2 | Bands joined under item 1 shuffled and drawn as one band, under the reading of item 1 approved the same day | Step 20 |
| 3, item 4 | The reviewer named as one line added to the public repository on the day the reviewer agrees, and not on the website | Step 16 and D7 |
| 3, item 4 | The Python that ran the split published with the hashes | Step 20 |
| 4, item 1 | The pilot's count and result published with the test's result, as the row of 8 November says, confirmed | Step 20 |
| 4, item 1 | A working day of the address search is a US business day, confirmed, where it was Proposed on 22 November | Step 20 |
| 4, item 3 | The wait of one working day for medians that cannot be built, confirmed. If they still cannot be built, only the waiting units whose newer report needs them leave the count, where it said those units. A follow-up waits in the same way, confirmed the same day, where it was Proposed | Step 20 and D34 |
| 4, item 3 | Tested also asks the same verdict under both medians on every report in thousands that the target list counts, among those both sides hold, or else the other reading for the whole test. A comparison that judges no report does not count, and a report skipped on EDGAR is not held by both, so it is left out of the verdicts and the number skipped is published with the result, confirmed the same day, where it was Proposed without the number | Step 20 and D34 |
| 4, item 3 | A comparison that judges no report may run again until Friday 8 January 2027 and does not by itself send the test to the other reading | Step 20 |
| 4, item 3 | A day when sec.gov does not answer the send-day check counts as a day when the medians cannot be built, and if the day a unit waited for is also one, every waiting unit leaves the count and stays in its arm, while a waiting follow-up goes to no one and its unit still counts as emailed. A give-up while the medians are built is a day when they cannot be built. A send day whose check cannot pass because of a 403, or of requests still stopped after one, is such a day whatever the 403's cause, settled the same day, where it was Proposed as a stop | Step 20 |
| 5, item 1 | A compliance address with no name beside it on its page gets the email with the address alone on its To line, opening Dear Chief Compliance Officer, or with the title the page gives | Step 20 |
| 5, item 1 | The email states the form's rule that values are given to the nearest dollar, citing Special Instruction 8, where it said quotes, with the email as approved | Step 21 |
| 5, item 4 | The follow-up only about the report of the first email, confirmed | Step 20 |
| 6, item 3 | The card route keeps Paddle's name | Step 20 |
| 6, item 10 | One email from Monday 26 April 2027 to each manager outside the test that restated its report for the quarter ended 31 December 2026, to no unit in scope and no manager tied to one by a phone or a signer, with no payment from it counted | Step 20 |
| 8, item 4 | Pages that describe the service unchanged in what they say about this error until the result, where it said unchanged | Step 20 and D48 |
| 11 | Sections 3 and 4 item 1 approved on Monday 7 December, before the split, with the pilot's result in hand, where it said by Friday 4 December | Step 20 |
| 11 | Monday 21 December for the one more try of a site that did not answer on 18 December, confirmed, where it was Proposed on 22 November | Step 20 |

The founder settled each change below on Wednesday 2 December 2026. None of them moves a threshold or a line.

| Section | Change | Decision |
|---|---|---|
| 4, item 3 | The comparison that counts uses the build of medians from EDGAR of 16 November 2026, named by the SHA-256 of its file, and no other build, where nothing said which build | Step 20 |
| 7 | One sentence records the 300 invitations of 1 December, before the split, to follow the service's page on LinkedIn, with no count in either arm | Step 20 and D48 |

The founder confirmed each change below on Thursday 3 December 2026, before the split. None of them moves a threshold or a line.

| Section | Change | Decision |
|---|---|---|
| Opening, 2 item 3, 3 items 1, 2 and 4, and 4 item 1 | The 14 points marked Proposed, those of 22 November and the stop of 1 December in section 3 item 1, confirmed and marked with the day | Step 20 |

The founder settled each change below on Thursday 3 December 2026, before the split. None of them moves a threshold or a line.

| Section | Change | Decision |
|---|---|---|
| 4, item 4 | One line published with the send list's hash, the number of lines in the private record of the founder's checks and its seal, so the reviewer can check the published number of rejections against the record | D35 |
| 5, item 1 | A finding page also comes down within one working day when the firm asks for it to come down, and each takedown is on the founder's go | Step 21 |

The founder settled the change below on Thursday 3 December 2026, after version 2 was approved, by his yes to a correction in his private log. It changes what counts toward the later stop line of section 10 and moves no threshold or line of the test.

| Section | Change | Decision |
|---|---|---|
| 10 | The units that paid are counted from every pool, not the thousands pool alone, where nothing said which | D19 and D55 |

The founder settled the change below on 12 December 2026, before the split and before any email. It moves no count, threshold or line of the test.

| Section | Change | Decision |
|---|---|---|
| 5, item 2 | The check against the median prices other filers reported is in the plan whatever CUSIP Global Services answers, from a file that holds no CUSIP. It replaces the line of 24 November 2026 and the line before it that made every check free without an answer. Replaced on 19 December 2026, as that day's table below says | D10 |

The founder settled the change below on Sunday 13 December 2026, before the split and before any email. It moves no count, threshold or line of the test.

| Section | Change | Decision |
|---|---|---|
| 6, item 11 | Email to public companies that file no Form 13F, about their insiders' Section 16 reports, outside the test from Monday 8 February 2027, to no unit in either arm and no company tied to one by a signer or a phone, with no payment from it counted. Its first day moved on 19 December 2026, as that day's table below says | D83 |

The founder settled each change below on Saturday 19 December 2026, before the split and before any email. None of them moves a count, threshold or line of the test.

| Section | Change | Decision |
|---|---|---|
| 3, item 4 | The reviewer may also check a sample of the managers on the target list against their public Forms 13F, to show that the list follows the rule of section 2, and is given that rule and the source of the filings with the files. The checks are to be done by Friday 22 January 2027 | D7 and D90 |
| 3, item 4 | The reviewer's name added to the repository after the reviewer agrees, where it said on the day the reviewer agrees | D7 and D90 |
| 5, item 2 | Until CUSIP Global Services licenses the data, the plan includes every check that needs no list of CUSIPs, and from the licence's first day the check against the median prices other filers reported and the checks against the SEC's list. It replaces the line of 12 December 2026 | D10 and D90 |
| 6, item 11 | The first day moves from Monday 8 February to Monday 4 January 2027, or a later date the founder sets, with every other condition as it was | D83 and D90 |

The founder settled the change below on Saturday 19 December 2026, before the split and before any email. It moves no count, threshold or line of the test.

| Section | Change | Decision |
|---|---|---|
| 6, item 11 | One more sentence. Email to law firms that gave the legal opinion on such a company's registration statement, from Monday 4 January 2027 or a later date the founder sets, under the same limits | D87 |
