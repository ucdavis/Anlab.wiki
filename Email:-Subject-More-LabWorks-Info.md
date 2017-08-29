Here are some of the items that you wanted to know further info about:

•	Where Rush lives in the database
o	USERFLDS.RUSHYNP  — N, 1, 1.5
	N means price as normally calculated
	1 means it's a rush but no additional charge
	1.5 means it's a rush and it is 1.5 x more costly
o	USERFLDS.RUSHDC  — the date that the Rush is promised by

•	A list of some Work Requests with actual costs:
o	UC Clients—
	17S199 — $3620.00
	17S200 —  $732.00
	18S016 — before Rush = $2442.00
	after Rush = $3663.00
	18M005 — $1564
o	Non-UC Clients—
	18P011 — before Rush = $730.00
	after Rush = $1095.00
	18W001 — $789.00
	18P004  — $251.00

•	I am attaching the document detailing the ALOGINO.exe routine provided by LabWorks.  I will ask the LabWorks help folks if there is any way that they would provide info about an API to write via stored procedures.

•	I will make up a test code for SetUp Charges then let you know where/what it is.


Finally some important points brought up this morning for our Next Meeting With Scott™....

1) When writing out to the KFS Scrubber files, our program breaks down the charges into a line by line accounting of each charge.  Is this absolutely required? Or can there be a KFS dump that is just the "one lump charge" sort of Scrubber accounting?

2) Why?
    Things will get more interesting at the transition between fiscal years.
    That is, once the new fiscal year begins, all pricing data is updated within LabWorks and there is nothing in LabWorks that remembers the previous prices.  Our system stores the historical prices so that we can continue to bill the Work Requests that were started under the previous price regime.  And we often will be dealing with the previous Work Requests for a couple of months AFTER the change has been made.

    If KFS only wants a "one lump sum charge" accounting, we can show you in another database (on the same server) where the price lives that we are actually charging.  But somehow I think that the client will want to see a true break down of costs and sending them a bill with correct line by line details of costs.

    That means that your system better capture prices and store them as history for future use.
