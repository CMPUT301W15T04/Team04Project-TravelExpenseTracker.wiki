Use Case Name: Approver view An Expense Receipt

Participating Actors: Approver

Goal: the receipt of an expense item is displayed on a dialog

Trigger:Approver click the saved expense item 

Precondition: Approver knows which claim he wants to view and which item he wants to view

Postcondition: On success, expense item's receipt is displayed.

Basic Flow:

       1. Start the app, enter a name and "login".  
          System will identify a person as either a claimant or an approver by the name the usr entered.
          If the person's name does not exist in the system, that name will be stored.

       2. System shows a list of claim

       3. Approver clicks a single claim

       4. System displayed the overview of the claim

       5. Approver clicks the expense item he wants to view

       6. System displays the expense receipt on a dialog.

       7. If Approver click on the area that not belongs to a dialog, jump to 3.


Exceptions: 

       1.0  If the person's name is empty.
            -1.1 system asks Approver to enter a complete name


Test case for US08.05.01:[link to java](https://github.com/CMPUT301W15T04/Team04Project-TravelExpenseTracker/blob/master/CMPUT301W15T04Team04ProjectTest/src/ca/ualberta/cs/cmput301w15t04team04project/test/Appoval_Test.java)

    protected void viewReceiptTest(){
    	Approval approver = new Approval("test");
    	Claim Aclaim = new Claim("test");
    	Item item = new Item("test");
    	Aclaim.addItem(item);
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