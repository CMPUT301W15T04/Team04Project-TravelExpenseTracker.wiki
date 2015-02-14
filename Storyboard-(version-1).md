###0 Quick Show Up This App###
Overall.
![Overall]
(https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/00.png)

***
###1 Record Name And Date In A New Claim###
US01.01.01

As a claimant, I want **make an expense claim** that **records my name**, a **starting date** of travel, and an **ending date** of travel.


![US01.01.01_01](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/1.%20Record%20Name%20And%20Date%20In%20A%20New%20Claim/01.png)
***



###2 Record Destination And Reason In Claim###
US01.02.01

As a claimant, I want an expense claim to record one or more **destinations** of travel and an associated **reason** for travel to each destination.


![US01.02.01_01](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/2.%20Record%20Destination%20And%20Reason%20In%20Claim/01.png)
***



###3 View Claim###
US01.03.01

As a claimant, I want to **view an expense claim and its details**.


![US01.03.01_01](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/3.%20ViewClaim/01.png)
***



###4 EditClaim###
US01.04.01

As a claimant, I want to **edit an expense claim while changes are allowed**.


![US01.04.01](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/04.png)
***



###5 DeleteClaim###
US01.05.01

As a claimant, I want to **delete an expense claim while changes are allowed**.


![US01.05.01](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/05.png)
***



###6 AddTagsInClaim###

US03.01.01

As a claimant, I want to **give an expense claim one zero or more alphanumeric tags**, so that claims can be organized by me into groups.


![US03.01.01](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/06.png)
***



###7 EditTagsAndDestinationinClaim(US.03.01.01 and US03.02.01 and US03.03.01:)###
US.03.01.01 

As a claimant, I want to **give an expense claim one zero or more alphanumeric tags**, so that claims can be organized by me into groups.

US03.02.01 

As a claimant, I want to **manage my personal use of tags by listing the available tags**, adding a tag, renaming a tag, and deleting a tag.

US03.03.01

As a claimant, I want to **filter the list of expense claims by tags**, to **show only those claims that have at least one tag matching any of a given set of one or more filter tags**.

![US03.02.01 US03.03.01](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/07.png)
***



###8 AddaNewExpenseItem###

US04.01.01

As a claimant, I want to **make one or more expense items for an expense claim**, each of which has a date the expense was incurred, a category, a textual description, amount spent, and unit of currency.

US04.01.02

As a claimant, I want **the category for an expense item **to be one of air fare, ground transport, vehicle rental, private automobile, fuel, parking, registration, accommodation, meal, or supplies.

US04.01.03

As a claimant, I want **the currency for an expense amount** to be one of CAD, USD, EUR, GBP, CHF, JPY, or CNY.

US06.01.01

As a claimant, I want to optionally **take a single photograph of a receipt and attach the photograph to an editable expense item**, so that there is supporting documentation for the expense item in case the physical receipt is lost.

![(US04.01.01) and (US04.01.02) and (US04.01.03) and ( US06.01.01)](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/08.png)
***



###9.EditExpenseItems###

US04.06.01

As a claimant, I want to **edit an expense item while changes are allowed**.

US06.03.01

As a claimant, I want to **delete any attached photographic receipt on an editable expense item**, so that unclear images can be re-taken.

US06.04.01

As a sysadmin, I want **each receipt image file to be under 65536 bytes in size**.


![(US04.06.01) and (US06.03.01) and (US06.04.01)](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/09.png)
***



###10.ViewAnExpense() and () and ()###

US04.05.01

As a claimant, I want to **view an expense item and its details**.

US.06.02.01

As a claimant, I want to **view any attached photographic receipt for an expense item**.

US.05.01.01

As a claimant, I want to **list all the expense items for a claim, in order of entry, showing for each expense item**: the date the expense was incurred, the category, the textual description, amount spent, unit of currency, whether there is a photographic receipt, and incompleteness indicator.

![(US04.05.01) and (US.06.02.01) and (US.05.01.01)](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/10.png)
***



###11 DeleteAnExpense###

US04.07.01

As a claimant, I want to **delete an expense item while changes are allowed**.


![(US04.07.01)](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/11.png)
***



###12 SubmitAClaim###

US07.01.01

As a claimant, I want to **submit an expense claim for approval, denoting the claim status as submitted**, with **no further changes allowed by me **to the claim information (except the tags).


![US07.01.01](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/12.png)
***



###13 ClaimStatusChanged###

US07.03.01

As a claimant, I want **a submitted expense claim that was not approved to be denoted by a claim status of returned**, with further changes allowed by me to the claim information.


![US07.03.01](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/13.png)
***



###14 SeeFeedback###

US07.05.01

As a claimant, I want to **see the name of the approver and any comment(s) from the approver on a returned or approved claim**.


![US07.05.01](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/14.png)
***



###15 ViewAClaim(Approver)###

US08.01.01

As an approver, I want to **view a list of all the expense claims that were submitted for approval**, which have their claim status as submitted, showing for each claim: the claimant name, the starting date of travel, the destination(s) of travel, the claim status, total currency amounts, and any approver name.


![US08.01.01](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/15.png)
***



###16 NameAndCommentsByApprover###

US08.03.01 

As an approver, I want to **view all the details of a submitted expense claim**.

US08.05.01
As an approver, I want to **view any attached photographic receipt for an expense item**.


![US08.03.01 US08.05.01](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/16.png)
***



###17 ApproveAClaim and add reason ###

US08.06.01

As an approver, I want to **add a comment to a submitted expense claim**, so that I can **explain why the claim was returned or provide accounting details for a payment**.


![US08.06.01](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/17.png)
***



###18.ViewTheApproverNameCommentsAndStatus(SentBackByApprover)###

US07.05.01

As a claimant, I want to **see the name of the approver and any comment(s) from the approver on a returned or approved claim**.


![US07.05.01](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/18.png)
***



###19 SearchClaimsByTags###

u03.03.01

As a claimant, I want to **filter the list of expense claims by tags**, to show only those claims that **have at least one tag matching any of a given set of one or more filter tags**.


![u03.03.01](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/19.png)
***



###20 As an approver cannot return or approve an expense claim for which approver is the claimant.###

US08.09.01

As an approver, I want to **ensure I cannot return or approve an expense claim for which I am the claimant**.


![US08.09.01](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/20.png)
***

###21 .ViewAClaim(Approver) sorted by starting date of travel###

US08.02.01

As an approver, I want the **list of submitted expense claims to be sorted by starting date of travel**, in order from oldest to most recent, so that older claims are considered first.


![US08.02.01](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/21.png)
***

###22. an approver list all the expense items for a submitted claim###

US08.04.01

As an approver, I want to **list all the expense items for a submitted claim**, in order of entry, **showing for each expense item**: the date the expense was incurred, the category, the textual description, amount spent, unit of currency, and whether there is a photographic receipt.


![US08.04.01](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/22.png)
***

###23. ReturnAClaim ###

US08.07.01 

As an approver, I want to **return a submitted expense claim that was not approved***, **denoting the claim status as returned and setting my name as the approver for the expense claim**.


![US08.07.01 ](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/23.png)
***

###24. approve a submitted expense claim ###

US08.08.01

As an approver, I want to **approve a submitted expense claim that was approved**, **denoting the claim status as approved and setting my name as the approver for the expense claim**.


![US08.08.01](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/24.png)


###25 Add a photograph to an editable expense item as the receipt ###

US06.01.01

As a claimant, I want to optionally **take a single photograph of a receipt and attach the photograph to an editable expense item**, so that **there is supporting documentation for the expense item in case the physical receipt is lost**.


![US06.01.01](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/25.png)

***


###26. View The Details Of The Item()###

US.05.01.01

As a claimant, I want to **list all the expense items for a claim, in order of entry, showing for each expense item**: the date the expense was incurred, the category, the textual description, amount spent, unit of currency, whether there is a photographic receipt, and incompleteness indicator.


![US.05.01.01](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/doc/Storyboard/26.png)

***
