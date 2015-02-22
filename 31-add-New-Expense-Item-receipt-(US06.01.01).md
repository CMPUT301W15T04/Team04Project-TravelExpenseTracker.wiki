Use Case Name: add New Expense Item receipt

Participating Actors: claimant

Goal: take a receipt of one items for an expense claim.

Trigger: claimant click the receipt button on the left bottom of the item describe dialog.

Precondition: claimant entered in a claim and he wants to add receipt photo for expense item(s).

Postcondition: On success, the receipt of an expense item to the current claim and it will show up on the claim description dialog.


Basic Flow: 

       1. Start the app, enter a name and "login".  
          System will identify a person as either a claimant or an approver by the name the usr entered.
          If the person's name does not exist in the system, that name will be stored.

       2. System jumps to the "Main" page and shows a list of claim.

       3. Claimant clicks the claim he wants to add items.

       4. System jumps to the "Claim" page and shows the detail of that claim.

       5. Claim clicks the add button (+) and jumps to "Add/Edit Item" page.

       6. System prompts the claimant to enter the details of the expense item: 
          take a single photograph of a receipt.

       7. Claimant enters the details respectively of an expense item.
          7.1 If the claimant clicks on the confirm button("√") to save the changes and jump to 3. 
          7.2 If the claimant clicks on "+", system will save the edited item and then jump to 5 to add a new item.
       

Exceptions: 

       1.0  If the person's name is empty.
            -1.1 system asks claimant to enter a complete name

       7.0 claimant selected a photo more than 65536 bytes in size.
           -7.1  system prompts the claimant to select another photo.

Test case for US06.01.01:[link to java](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/CMPUT301W15T04Team04ProjectTest/src/ca/ualberta/cs/cmput301w15t04team04project/test/Items_Receipts_Test.java)

	protected void addReceiptTest(){
		
		Item item = new Item("test");
		item.takeAPhoto();
		assertTrue("exist photo", item.getPhoto() != null);
	}