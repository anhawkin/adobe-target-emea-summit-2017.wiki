## Level : Intermediate

# Step 1
If you have any kind of authentication process in your site or app you will be familiar with the concept of a customer ID or a unique user ID. If you pass this ID value to Target you can create a truly synchronous, cross-device experience for your customers.

# Step 2
The first thing you have to do is pass the ID in a specific Target parameter on any request to Target (usually a page load event after authentication occurs). The parameter must be `mbox3rdPartyId`. More information on exactly how this functionality manifests is available [here](https://marketing.adobe.com/resources/help/en_US/target/target/c_3rd-party_id.html). 
 
# Step 3
As well as creating a unified profile experience it is also possible to send data values directly to the 3rd Party ID. Then, anywhere the 3rd Party ID is declared (after any authentication) the data will be available for targeting. You do not have to send this data in-session during a visit to the site or mobile app. In fact, it is more likely that a connected database or propensity model scoring system would output values and connect directly to the profile update API. This is as simple as making an http GET request to `http://[clientcode].tt.omtrdc.net/m2/[clientcode]/profile/update?mbox3rdPartyId=123456&profile.attr=0&profile.attr2=1`

# Step 4
If the 3rd Party ID has previously been seen by Target then the profile is updated in real-time. More information is [here](https://www.adobe.io/apis/marketingcloud/target/docs/reference/profiles/profile-update.html).
