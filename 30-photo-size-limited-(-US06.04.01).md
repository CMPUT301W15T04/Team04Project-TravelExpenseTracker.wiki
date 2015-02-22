Use Case Name: photo size limited

Participating Actors: claimant

Goal: get receipt of expense item and saves the changes and the receipt photo size less then 65536

Trigger:claimant longclick the expense on claim overview

Precondition: claimant knows which claim he wants to edit items in and which item he wants to edit (while the claim is not submitted )

Postcondition: On success, expense item's details are edited.

Basic Flow:

        1. Start the app, enter a name and "login".  
           System will identify a person as either a claimant or an approver by the name the usr entered.
           If the person's name does not exist in the system, that name will be stored.

        2. System shows a list of claim on the MainPage

        3. Claimant clicks claim

        4. System displayed the overview of the claim

        5. Claimant longclick on an expense item he wants to edit

        6. System prompts the claimant to delete or edit the expense

        7. Claimant chooses the picture

        8. System shows the receipt of the expense (the cameron are designed to take picture under size of 65536)

        9. System record the changed value of the item. Then, jump to the MainPage.

Exceptions: 

       1.0  If the person's name is empty.
            -1.1 system asks claimant to enter a complete name


Tese case for US06.04.01:[link to java](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/CMPUT301W15T04Team04ProjectTest/src/ca/ualberta/cs/cmput301w15t04team04project/test/Items_Receipts_Test.java)

	protected void underSizeReceiptTest() {
		Item item = new Item("test");
		item.takeAPhoto();

		assertTrue("undersize", item.getPhotoSize() <= 65536);
	}