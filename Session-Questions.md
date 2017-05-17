## Is there a catalogue of syntax available that is available for use in offers?
[This](https://marketing.adobe.com/resources/help/en_US/target/target/r_passing-profile-attributes-to-the-html-offer.html) resource is a good starting point
## Does changing the AB split mix reset the test?
Not automatically. If you did do this at any point only new entrants would be affected. We strongly recommend you stop the test, take a copy, and restart as a new version. Of course, auto-allocate does this dynamically - see [here](https://marketing.adobe.com/resources/help/en_US/target/target/automated_traffic_allocation.html) for more information.
## If I have segments in Adobe Campaign can I use them in Target?
We recommend you utilise the profiles and audiences [features](https://marketing.adobe.com/resources/help/en_US/mcloud/audience_library.html) to do this at the segment level. That way you have a common ID (MCVID) and therefore keep control of when someone qualifies (or not) for a segment.
You might consider profile [update](https://www.adobe.io/apis/marketingcloud/target/docs/reference/profiles/profile-update.html) for Target only which was shown during the session.

 
