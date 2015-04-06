**Feb 02:** 
Project part 1 due date.

**Feb 02:**
Project part 2 starts.

**Feb 05:**
Read through the description of project part 2, and to post Release Planning on team wiki.
The team leader assign work to all team members.
Yufei and Chenrui is mainly responsible for the storyboards design.
Yang and Ji is mainly responsible for the use cases, glossary, release plan and specifying the requirements.
Youdong Ma and Weijie help negociate and help all the task.
jUnit tests are assigned to all the members.
Need a meeting after the use cases and storyboard are finished.

**Feb 06:**
Need to clarify user requirements, and to post Requirements Specification on team wiki. Main parts of 
Discussing basic classes and relationships between them. Then, make a hand drawing draft for UML.

**Feb 10:**
The storyboard and mockup should be finished and posted on team wiki.
Start working on the UML and the Sequence Diagram.

**Feb 11:**
The UML and the Sequence Diagram should be finished.
Based on the UML, start working on the basic code structure of the app.
Start working on jUnit tests of different methods.
Writing the Glossary.

**Feb 12:**
Most parts of the project part 2 are completed.
Includes:
Requirements Specification
User Interface Mockup and Storyboard
Release Planning
Glossary
Object-Oriented Analysis (UML, basic code structure: classes, attributes and methods)
JUnit test

**Feb 13:**
Project part 2 due date.

**Feb 13:** 
Project part 3 starts.
The current plan should be at least 75% completed before Feb 19. Based on team members's personal time schedules, the plan may be changed.

**Feb 13 ~ Feb 23:**
Use Cases to Implement:
All the activities has been established. There is no implementaion for the data storage. The basic structure of the application is finished.
No detailed implementation for tags and destination.
Note: most of the use cases in this part are about views and activities. Because the classes work on user input and storage has not been completed in this part, we will use hard code to test this part.

**Feb 23:** 
Project part 3 ends.

**Feb 23:**
Project part 4 starts.

**Feb 23 ~ Mar 10:**
All the functions should be finished(excluding tags and destinations) and tested offline.
No implementaion for storage.

**All the parts are basically discussed and designed together but mainly responsed by the following assignment. US with * means this US won't be coded or completely coded.**

US01 & US02 & US09:

Ji Yang & Yang Zhang

Expense Claims / Overall

US01.01.01
As a claimant, I want make an expense claim that records my name, a starting date of travel, and an ending date of travel.

US01.02.01
As a claimant, I want an expense claim to record one or more destinations of travel and an associated reason for travel to each destination.

US01.03.01
As a claimant, I want to view an expense claim and its details.

US01.04.01
As a claimant, I want to edit an expense claim while changes are allowed.

US01.05.01
As a claimant, I want to delete an expense claim while changes are allowed.

*US01.06.01
As a claimant, I want entered information to be remembered, so that I do not lose data.

Expense Claims / Listing

US02.01.01
As a claimant, I want to list all my expense claims, showing for each claim: the starting date of travel, the destination(s) of travel, the claim status, tags, and total currency amounts.

*US02.02.01
As a claimant, I want the list of expense claims to be sorted by starting date of travel, in order from most recent to oldest, so that ongoing or recent travel expenses are quickly accessible.

US03 & US04 & US05:

Yufei Zhang & Chenrui Lei

Expense Claims / Tags

US03.01.01 updated 2015-02-09
As a claimant, I want to give an expense claim one zero or more alphanumeric tags, so that claims can be organized by me into groups.

*US03.02.01
As a claimant, I want to manage my personal use of tags by listing the available tags, adding a tag, renaming a tag, and deleting a tag.

*US03.03.01
As a claimant, I want to filter the list of expense claims by tags, to show only those claims that have at least one tag matching any of a given set of one or more filter tags.

Expense Items / Overall

US04.01.01
As a claimant, I want to make one or more expense items for an expense claim, each of which has a date the expense was incurred, a category, a textual description, amount spent, and unit of currency.

US04.02.01
As a claimant, I want the category for an expense item to be one of air fare, ground transport, vehicle rental, private automobile, fuel, parking, registration, accommodation, meal, or supplies.

US04.03.01
As a claimant, I want the currency for an expense amount to be one of CAD, USD, EUR, GBP, CHF, JPY, or CNY.

*US04.04.01
As a claimant, I want to manually flag an expense item with an incompleteness indicator, even if all item fields have values, so that I am reminded that the item needs further editing.

US04.05.01
As a claimant, I want to view an expense item and its details.

US04.06.01
As a claimant, I want to edit an expense item while changes are allowed.

US04.07.01
As a claimant, I want to delete an expense item while changes are allowed.

*US04.08.01
As a claimant, I want the entry of an expense item to have minimal required navigation in the user interface.

Expense Items / Listing

US05.01.01
As a claimant, I want to list all the expense items for a claim, in order of entry, showing for each expense item: the date the expense was incurred, the category, the textual description, amount spent, unit of currency, whether there is a photographic receipt, and incompleteness indicator.

US06 & US07 & US08:

Youdong Ma & Weijie Sun

Expense Items / Receipts

US06.01.01
As a claimant, I want to optionally take a single photograph of a receipt and attach the photograph to an editable expense item, so that there is supporting documentation for the expense item in case the physical receipt is lost.

US06.02.01
As a claimant, I want to view any attached photographic receipt for an expense item.

*US06.03.01
As a claimant, I want to delete any attached photographic receipt on an editable expense item, so that unclear images can be re-taken.

US06.04.01
As a sysadmin, I want each receipt image file to be under 65536 bytes in size.

Expense Claims / Statuses

US07.01.01
As a claimant, I want to submit an expense claim for approval, denoting the claim status as submitted, with no further changes allowed by me to the claim information (except the tags).

US07.02.01
As a claimant, I want a visual warning when trying to submit an expense claim when there are fields with missing values or there are any incompleteness indicators on the expense items.

*US07.03.01
As a claimant, I want a submitted expense claim that was not approved to be denoted by a claim status of returned, with further changes allowed by me to the claim information.

US07.04.01
As a claimant, I want a submitted expense claim that was approved to be denoted by a claim status of approved, with no further changes allowed by me to the claim information (except the tags).

*US07.05.01
As a claimant, I want to see the name of the approver and any comment(s) from the approver on a returned or approved claim.

Expense Claims / Approval

US08.01.01
As an approver, I want to view a list of all the expense claims that were submitted for approval, which have their claim status as submitted, showing for each claim: the claimant name, the starting date of travel, the destination(s) of travel, the claim status, total currency amounts, and any approver name.

US08.02.01
As an approver, I want the list of submitted expense claims to be sorted by starting date of travel, in order from oldest to most recent, so that older claims are considered first.

US08.03.01
As an approver, I want to view all the details of a submitted expense claim.

US08.04.01
As an approver, I want to list all the expense items for a submitted claim, in order of entry, showing for each expense item: the date the expense was incurred, the category, the textual description, amount spent, unit of currency, and whether there is a photographic receipt.

*US08.05.01
As an approver, I want to view any attached photographic receipt for an expense item.

*US08.06.01
As an approver, I want to add a comment to a submitted expense claim, so that I can explain why the claim was returned or provide accounting details for a payment.

*US08.07.01
As an approver, I want to return a submitted expense claim that was not approved, denoting the claim status as returned and setting my name as the approver for the expense claim.

*US08.08.01
As an approver, I want to approve a submitted expense claim that was approved, denoting the claim status as approved and setting my name as the approver for the expense claim.

US08.09.01 added 2015-02-12
As an approver, I want to ensure I cannot return or approve an expense claim for which I am the claimant.

Expense Claims / Offline

*US09.01.01
As a claimant, I want to make and work on expense claims and items while offline, and push application and expense information online once I get connectivity.


**Mar 10 ~ Mar 16:**

## Ji Yang
**1**

Debugging. Optimize the code. Check the coding style and comments. 

**2**

Implementing the tags and destinations feature. 

## Yang Zhang

**1**

Debugging. Optimize the code. Check the coding style and comments. 

**2**

Implementing the tags and destinations feature. 

## Chenrui Lei

**1**

Implementing the storage feature which can make the data be pesistence, this part will base on Gson(By Chenrui)

## YouDong Ma

**1**

UML motified  (version 5)

**2**

Test Case motified especially the UI test. (Youdong Ma, Weijie Sun)

**3**

Layout design (Yufei Zhang, Youdong Ma)

**4**

Activity design (Yufei Zhong, Youdong Ma)

## Weijie Sun

**1**

UML motified  (version 6)

**2**

Release plan 

**3**

Test Case motified especially the UI test.

##Yufei Zhang

**1**

Layout design (Yufei Zhang, Youdong Ma)

**2**

Activity design (Yufei Zhong, Youdong Ma)

## All tasks 


**1**    Addressing Feedback:
    Address any TA feedback on the previous project part.

**2**    Code Base of Prototype:
    Your system will be demonstrated in the lab and its source code will be inspected. The code should conform to some consistent coding convention. At this point, your prototype should be implemented to provide something tangible to the user, supporting about half the requirements. Deliver the source code to your source repository.

    The code base must be synchronized with the test cases and the requirements spec and the UML diagrams.

**3**    Code Documentation:
    For each source code file, you should have a brief introductory comment describing its purpose or role within the application or a design pattern, as well as any currently outstanding issues. Provide Javadoc interface documentation for your use cases and basic command classes and their public methods (at least). Deliver the compiled Javadoc documentation to your source repository.

**4**    Test Cases:
    Provide JUnit test cases for your model classes and public methods. The interface to your model should be complete (and documented, above); however, the implementation need not be complete. Applying test-driven development, the test suite should test the entire interface of the model (not only the working part). Some tests will obviously fail because of incomplete functionality, and that is fine. Deliver the test code to your source repository. If you have test data files, also include those. Test the use cases and ensure that the intent of the use case is encoded in the use case tests.

**5**    Object-Oriented Design:
    Update your object-oriented design using a UML class diagram (or diagrams), including detail on key attributes and methods. Include notes on the use of design patterns among the classes. The diagram(s) may be reverse engineered from the code, but must be edited, arranged, and selective (not a raw dump). The diagram(s) must be neat and tidy, and drawn well using tools like eUML2 and dia and embedded as image(s) in your team wiki. The diagram(s) will likely evolve.

**6**    Release Planning:
    Plan the major use cases and user stories that need to be done for project part 5. This plan will likely evolve and should be maintained up-to-date in your team wiki. It should be clear from the plan the progress towards satisfying all the specified requirements.

**7**    Reuse Statement:
    Document instances of software reuse. Give proper credit to the original developers. Obtain approval for the use of third-party libraries as appropriate. Enter this information in your team wiki.




**Mar 16:**
Project part 4 ends.
[Link to Release Plan(Project 4)](https://raw.githubusercontent.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/master/doc/ReleasePlanForProjectPart4-1.png)
**=====================**

**Release plan for project part 5:**

**Task assignment:**

1.Addressing feedback

All the team

2.Code Base of Prototype:

All the team. 

Specifically,

## Ji Yang
**1**

Debug. Optimize the code. Check the coding style and comments.

**2**

Continue on implementing the tags and destinations feature. 

**3**

Write the test cases for US01 and US02

**4**

Do refactors by JDeodorant suggestion. 

**5**

Update the release plan of this project.

## Yang Zhang

**1**

Update the recently added requirements. Writing new use cases for US10.x

**2**

Implementing the tags and destinations feature. 

**3**

Writing the test cases for US01 and US02

**4**

Update the UML

## Chenrui Lei

**1**

Implementing the geolocation feature.

**2**

Make a video demo for this project.

**3**

Redesign some parts of UI.


## YouDong Ma

**1**

UML updated

**2**

Test Case motified especially the UI test. (Youdong Ma, Weijie Sun)

**3**

Some Layout re-design (Yufei Zhang, Youdong Ma)

**4**

Javadoc

**5** 

Network features

## Weijie Sun

**1**

UML motified  (version 6)

**2**

Test Cases for US03 and US06

**3**

Implement the geolocation feature(mainly responsible)

##Yufei Zhang

**1**

Layout design (Yufei Zhang, Youdong Ma)

**2**

Activity design (Yufei Zhong, Youdong Ma)

**3**

Test cases US07 and US08

3.Code Documentation

All the team. Each group member is responsible for the part they are assigned in the **Code Base of Prototype** part.
The Javadoc in HTML form will be generated and modify by Ji Yang

4.Test Cases

All the team. According to the use cases which are assigned to each member.

5.Requirements Specification

New use cases are updated by Yang Zhang

6.Object-Oriented Design

New UML are updated by Yang Zhang, Ji Yang and Youdong Ma

7.Refactoring

Refactors are done by Ji Yang, Yufei Zhang and Weijie Sun

8.Power Use Estimation

Chenrui Lei

9.Planning

Ji Yang for the current release plan.

Next iteration design will be finished by the whole team after a discussion.

10.Reuse Statement

Everyone should cite any code from others work.

11.Demo Presentation

The team.

Bonus: Video Demo

This task is assigned to Chenrui Lei only. Other 5 guys only do the review for the video demo.