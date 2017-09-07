# Workflow
* Client creates order (Created)
* Client Confirms Order (Confirmed)
* Client Prints Order to include with samples that are sent
* Lab gets samples with included printout
* Lab writes work request number on printout and adds/removes tests from printout
* Lab passes around printout for approval and other changes
* Lab enters in tests into lab works
* Lab then goes into Anlab, clicks received and enters the work request number (Received)
* Anlab validates that workrequest number exists
* Anlab pulls in the tests/prices and overwrites what was originally entered 
* Lab may email partial results outside of Anlab
* Lab Finalizes order in Anlab, enters results/Adjustment
* Anlab pull in tests and prices (may use older price scheme) (Finalized)
* Client Accepts Prices/Results (Accepted)
* Client May download Results

## Non-Uc Payment workflow after user clicks Accept
* Client is directed to Payment Page with Shareable link Paid flag not set
* Client may choose to pay with other than a credit card. If so, they are directed to an informational page. This page will have a mailto with a subject and body pre-populated.
* If client choose to pay by CC, they do so and are returned to an error page or a receipt page. behind the scenes, cybersource calls our site and we change paid flag
* When money has moved, sloth? Anlab updates or to completed 
* If they choose other way, account role updates order to be paid, moves to (Complete)

## UC Payment after user clicks Accept
* Order is marked as paid
* When money actually moves (Sloth? or account person, order is (Complete)





