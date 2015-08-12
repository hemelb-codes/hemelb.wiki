In order to keep HemeLB's code of high quality, we use a process of peers reviewing your code immediately after being pushed to the main repository. The review is requested with the relevant [[wiki:[[TracTickets]] | Ticket]] option. The reviewer should aim at providing feedback in a reasonable time or reassigning the ticket to someone else.

One exception to this review process is merging. Merges should be kept in separate commits from original code - i.e. don't merge in the middle of doing original work. Instead, merge (then commit the merge) right before pushing. For simple merges, if all tests pass after you do the merge, or with only minor changes, you don't need to request a review for the merge.

h2. Large changes / enhancements 


Before you crack on with your 1000-line changes to create brand new feature X, it's worth thinking about the design and documenting it. The same review process described above should be applied to your design, by creating a wiki page under [wiki:Designs]. If the core team agree with your ideas, you're good to start writing the code.

Once you've written the code, request a review to check that you've written it to a high quality, explained anything complicated using comments, stuck to the original design and that you've tested the code appropriately. When you request the review, list on the ticket the changeset ids (GUIDs, rather than sequential ids) with your original code. Once that's all done, you can close the ticket and pat yourself on the back.

h3. Trivial Example 


You want to add a feature to HemeLB which would let a user view the images at the client interface with rose-tinted glasses. I.e. add a steering parameter passed from the client to the C++ code that causes all ray-tracer output to be shifted towards a pinky colour.

* Create a new ticket, summarising your change as above, with a more detailed description in the box beneath. For example,

  <code>I will add a checkbox to the client interface which adds a boolean value to the HTTP posted to the server-side HemeLB. I'll need to extend this to receive the parameter, which it will write to a new boolean parameter in the VisSettings struct.</code>

  <code>I think I can get away with doing the tinting to each pixel once, after the whole image has been composited. I'll do this in Vis::Control, by implementing the !Top[[NodeAction]] method, where I'll iterate over each pixel and replace its RGB values with (original + 0xFFCBDB) / 2. Note that 0xFFCBDB is 'pink' in web-colours.</code>

  <code>I'm assigning this ticket to <reviewer> for them to review the design.</code>

* Your chosen reviewer will then look through your design, critique it and try to pick holes before re-assigning it to you. 

* Once you've both agreed on what's to be done, start writing the code.

* With the code finished, commit, push and request a review. Describe in the ticket any changes to the original design, anything unusual in the code you ended up writing and what testing you did to be sure that the code is good e.g.

  <code>Well, here it is. I had to change the original design a bit because I found out the rose-tinted glasses looked much nicer if I use 0.75 * original + 0.25 * 0xFFCBDB and apply it before composing the image. The change in the SteeringComponent is necessary because we were assuming something wrong.</code>
 
  <code>I've checked that all the unit-tests still pass after my changes, and the diff-test passes too. I've tried setting and unsetting the checkbox from the client and it worked perfectly. I tried killing the server-side instance and the client didn't die, and I tried disconnecting the client and the server-side instance carried on without failing, so I think it's pretty robust.</code>

* Assign the ticket to someone other than your design reviewer to do a code review. They'll look through the code for things like typos, bad style, bugs you might have missed and anything that makes it short of perfect. They might ask you to do more tests or write new unit-tests. They might ask you to do some specific tests via the GUI. They might ask you to explain some stuff with a comment. Depending on how much they ask you to do, they might say you can just make the changes and carry on, or that they'd like to see the code again. Either way, once you both agree the code is ready close the ticket and give yourself that pat on the back you've been waiting for.

h2. Small changes / bug fixes 


For smaller changes, you just need to report the bug/user story in a ticket, work on it, link the relevant changeset, explain how you've tested that your commit(s) fixes the problem and ask someone to review it. Easy! Bear in mind that it's sometimes worth writing a unit-test for this kind of thing to ensure bugs don't recur.