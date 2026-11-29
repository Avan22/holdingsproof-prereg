# Holdings Proof, pre-registration

This repository holds the plan of a test run by Holdings Proof, an independent service. It has no link to the SEC or any other government body. It names no firm and gives no view on any security.

The test asks one question. Investment managers who file their own Form 13F, and whose latest holdings table gives values in thousands of dollars where the form asks for dollars, are shown that error in their own public filing. Will at least 4% of those emailed pay $490 for a year of checks before each filing?

Each part is added as a new commit, and no commit changes an earlier file, so the history shows when each part came out.

1. `seed_hash.txt`, the SHA-256 of the random number that splits the managers into a group that may be emailed and a group that is not. It comes out before the list of managers is built. The number itself stays private, since anyone could rebuild the list from public filings and the number would then give both groups.
2. On the day of the split, the SHA-256 of each group's list, of the script that made the split and of the protocol as it then stands.
3. The protocol itself, before any email, with every change made since the split listed in it.
4. The SHA-256 of the list of managers to be emailed, before the first email.
5. The result, judged by the lines the protocol sets, on the day after the deadline the test runs to.

One reviewer, named in public by January 8, 2027, checks that the number, the lists and the script match these hashes, and agrees not to name any firm. No list, number or firm's name is ever published here.
