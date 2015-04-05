Our Simple Refactors:

At the very beginning, there was only one controller in this app. It is caused by the misunderstanding of the MVC concept. Then we divide it into 3 controllers. After that, since every c

Refactors from JDeodorant tool:

In the ClaimEditController, there is a method called setClaim which is design for setting all the attributes of a claim object. However, the original code is recommended to do a "Move Method" refactor be JDeodorant. 
                  public Claim setClaim(String cName, String cDescription, String cTag, Date sDate, Date eDate,                    ArrayList<Destination> destination, String user, ArrayList<Item> items, ArrayList<String> comments) {
		   return claim.setClaim(cName, cDescription, cTag, sDate, eDate,
				destination, user, items, comments, this);
	}