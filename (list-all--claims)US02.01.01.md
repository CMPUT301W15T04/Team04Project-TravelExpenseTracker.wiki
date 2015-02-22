Use Case Name: list all claims

Participating Actors: claimant

Goal:list all claims with the starting date of travel, the destination(s) of travel, the claim status, tags, and total currency amounts.

Trigger:claimant wants to view claims

Precondition: claims are saved and there is no missing information

Postcondition: On success,all claims with the starting date of travel, the destination(s) of travel, the claim status, tags, and total currency amounts are shown.

Basic Flow: 

         1.claimant saved his claim and back to the main page
         2.system shows a list of the saved claim(s) with the starting date of travel, the destination(s) of travel, the claim status, tags, and total currency amounts.

Exceptions:
           
          1.0 some information of the claim is missing
            1.1-ask user to fill the missing information
Test Case:[JAVA file for tst case](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/CMPUT301W15T04Team04ProjectTest/src/ca/ualberta/cs/cmput301w15t04team04project/test/Claims_Listing_Test.java)       
