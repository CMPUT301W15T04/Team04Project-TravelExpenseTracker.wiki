Use Case Name: sort  all claims

Participating Actors: claimant

Goal:list sort all claims by starting date of travel, in order from most recent to oldest

Trigger:claimant wants to view claims

Precondition: claims are saved and there is no missing information

Postcondition: On success,all claims are sorted by starting date of travel, in order from most recent to oldest.

Basic Flow: 

     1.claimant saved his claim and back to the main page
     2.system shows a list of the saved claim(s) sorted by starting date of travel, in order from most recent to oldest.

Exceptions:
          1.0 some information of the claim is missing
              1.1-ask user to fill the missing information

TestCase:[Link to JAVA](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/CMPUT301W15T04Team04ProjectTest/src/ca/ualberta/cs/cmput301w15t04team04project/test/Claims_Listing_Test.java)