## Is there a catalogue of syntax available that is available for use in offers?
[This](https://marketing.adobe.com/resources/help/en_US/target/target/r_passing-profile-attributes-to-the-html-offer.html) resource is a good starting point
## Does changing the AB split mix reset the test?
Not automatically. If you did do this at any point only new entrants would be affected. We strongly recommend you stop the test, take a copy, and restart as a new version. Of course, auto-allocate does this dynamically - see [here](https://marketing.adobe.com/resources/help/en_US/target/target/automated_traffic_allocation.html) for more information.
## If I have segments in Adobe Campaign can I use them in Target?
We recommend you utilise the profiles and audiences [features](https://marketing.adobe.com/resources/help/en_US/mcloud/audience_library.html) to do this at the segment level. That way you have a common ID (MCVID) and therefore keep control of when someone qualifies (or not) for a segment.
You might consider profile [update](https://www.adobe.io/apis/marketingcloud/target/docs/reference/profiles/profile-update.html) for Target only which was shown during the session.
## Are you able to add dynamic content to JS import from a CMS?
When you pull content from a CMS in Target offer you will create a 'remote' [offer](https://marketing.adobe.com/resources/help/en_US/target/target/c_about-remote-offers.html). The content from that location will be delivered as the offer and there is no chance to parse it before it renders. The only option would be to make an AJAX-type request in a custom HTML offer, handle the response, and dynamically inject your values.
## Can you create a different experience for desktop and mobile within one activity?
Yes. Use an Experience Targeting (XT) Activity and create differentiated content for multiple audiences. Audiences can be comprised of Mobile Device Type or Browser Width for this particular scenario.
## Are you able to make dynamic code changes in the form editor and what are the benefits of visual vs form?
Yes. Code created in the form editor works in exactly the same way with respect to dynamic content. 
Although you specify which method you want to work with for each activity you can have a mix across all your activities so you shouldn't feel you have to choose one method and stick with it. One useful feature of using Custom Code in visual is that you can specify whether your code goes into the head or the body. With form editor it is always delivered into the head. This is an edge case but can have an impact if you want to send in new HTML elements and reference them.    
## Are there limitations regarding what you can capture in Profile Scripts?
Things to watch for:
* An undefined variable to referenced
* An invalid value is referenced. This is often caused by referencing URL values and other user-inputted data without proper validation
* Too many JavaScript instructions are used. Target has limit of 2,000 JavaScript instructions per script, but this cannot simply be calculated by manually reading the JavaScript. For example, Rhino treats all function calls and "new" calls as 100 instructions. Also, the size of any entry data, such as URL values, can impact the instructions count.  

You can set and get local variables (local to the script) so that references can be made to previous page or even session values within scripts.

Some best practice and guidelines are detailed [here](https://marketing.adobe.com/resources/help/en_US/target/target/c_script_profile_attributes.html). 
