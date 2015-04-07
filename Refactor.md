Our Simple Refactors:

At the very beginning, there was only one controller in this app. It is caused by the misunderstanding of the MVC concept. Then we divide it into 3 controllers. After that, since every activity which may let the user change any data in the model part, we splited the MyClaimListController into two controller, named MyClaimListController and ClaimEditController. Also, we added searchController.

**Refactors from JDeodorant tool:**

**Feature Envy:**

We do several refactors by using JDeodorant, here is two example which is easy to describe.

In the ClaimEditController.java, there is a method called setClaim which is design for setting all the attributes of a claim object. However, the original code is recommended to do a "Move Method" refactor be JDeodorant. 
This is the code after refactoring

    public Claim setClaim(String cName, String cDescription, String cTag, Date sDate, Date eDate, ArrayList<Destination> destination, String user, ArrayList<Item> items, ArrayList<String> comments) {
        return claim.setClaim(cName, cDescription, cTag, sDate, eDate, destination, user, items, comments, this);
    }

In FragmentEditItem2.java, there is a method called getPath. But this refactor involves some code in other .java file. I won't attach all of them.

**God Class problem:**

As we need destinations in a claim object. JDeodorant suggests to extract Destination as another class.

Therefore, we build a new class called Destination.

**Type Checking:**

Type checking problems are solved by automatically correction.

**Summary:**
Most suggestion from JDeodorant are good and valueble to make changes. There are also some other refactored code recommendation, for example, some controllers which are responsible to modify some data stored. However, most of them will involve tons of changes in the whole project structure. It may not be a good idea to change all of them at this time.