Use Case Name: Cannot return or approve an expense claim for which approver is the claimant.

Participating Actors: Approver/claimant

Goal: Can not approve or return the claim which he is an claimant

Trigger:Approver click the status of submitted claim to return or approve

Precondition: The claim is create by the claimant

Postcondition: The Approver can not approve or return the claim create by himself.

Basic Flow:

       1. Start the app, enter a name and "login".  
          System will identify a person as either a claimant or an approver by the name the usr entered.
          If the person's name does not exist in the system, that name will be stored.

2.System shows a list of claim

3.Approver clicks claim which submitted by claimant

4.System displayed the overview of the claim

5.Click into the submitted Claim which create by the approver.

6.Click on the status, change to return or approve.

7.Get a message, the Claimant can not return or approve the claim.

8.The status of claim is not changed.

Exceptions:

   1.0  If the person's name is empty.
        -1.1 system asks claimant to enter a complete name

Test case for US08.09.01 added 2015-02-12[link to java](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/CMPUT301W15T04Team04ProjectTest/src/ca/ualberta/cs/cmput301w15t04team04project/test/Items_Receipts_Test.java)

	public void claimantCanNotChangeClaimStatusTest(){
		String name = "J";
		
		Claimant testClaimant = new Claimant(name);
		Approval testApproval = new Approval(name); 
		
		Claim claimA = new Claim("A");
		claimA.setClaimant(testClaimant);
		claimA.setApprover(testApproval);
		claimA.setStatus("Submitted");
		assertEquals("should change", claimA.getStatus(), "Submitted");
		claimA.setStatus("Returned");
		assertEquals("should not changed", claimA.getStatus(), "Submitted");
		claimA.setStatus("Approved");
		assertEquals("should not changed", claimA.getStatus(), "Submitted");

		
		
	}