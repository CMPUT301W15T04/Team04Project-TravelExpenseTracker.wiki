Use Case Name: Cannot return or approve an expense claim for which approver is the claimant.

Participating Actors: Approver/claimant

Goal: Can not approve or return the claim which he is an claimant

Trigger:Approver click the status of submitted claim to return or approve

Precondition: The claim is create by the claimant

Postcondition: The Approver can not approve or return the claim create by himself.

Basic Flow:

1.System shows a list of claim

2.Approver clicks claim which submitted by claimant

3.System displayed the overview of the claim

4.Clikc into the submitted Claim which create by the approver.

5.Click on the status, change to return or approve.

6.Get a message, the Claimant can not return or approve the claim.

7.The status of claim is not changed.

Test case for US08.09.01 added 2015-02-12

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