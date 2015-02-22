Use Case Name: viewAnExpensReceipt

Participating Actors: claimant

Goal: the receipt of an expense item is displayed on a dialog

Trigger:claimant click the saved expense item 

Precondition: claimant knows which claim he wants to view and which item he wants to view

Postcondition: On success, expense item's receipt is displayed.

Basic Flow:

       1. Start the app, enter a name and "login".  
          System will identify a person as either a claimant or an approver by the name the usr entered.
          If the person's name does not exist in the system, that name will be stored.

       2. System shows a list of claim

       3. Claimant clicks a single claim

       4. System displayed the overview of the claim

       5. Claimant clicks the expense item he wants to view

       6. System displays the expense receipt on a dialog.

       7. If Claimant click on the area that not belongs to a dialog, jump to 3.


Exceptions: 

       1.0  If the person's name is empty.
            -1.1 system asks claimant to enter a complete name

test case for US.06.02.01:[link to java](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/CMPUT301W15T04Team04ProjectTest/src/ca/ualberta/cs/cmput301w15t04team04project/test/Items_Receipts_Test.java)

    protected void viewReceiptTest(){
    	Item item = new Item("test");
    	item.takeAPhoto();
    	assertTrue("view Receipt",item.getPhoto().equals(imageFileUri));
    	public class ClickFunActivityTest
        extends ActivityInstrumentationTestCase2 {
    
    	Button mClickMeButton = new Button();	
    		
    @Override
    protected void setUp() throws Exception {
        super.setUp();

        setActivityInitialTouchMode(true);

        mClickFunActivity = getActivity();
        mClickMeButton = (Button) 
                mClickFunActivity
                .findViewById(R.id.photo);
        mInfoTextView = (TextView) 
                mClickFunActivity.findViewById(R.id.info_text_view);
    }
}

    }
