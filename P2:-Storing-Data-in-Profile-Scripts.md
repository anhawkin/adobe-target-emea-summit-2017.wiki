## Level : Intermediate

# Step 1
You might want to display an experience to a visitor based on some data. But what happens if that data is not present at the time you deliver the experience? Target can store data in a visitor profile which persists not just for the session but indefinitely. This means you can re-target a visitor based on this data by simply adding the data point to an audience in Target. This data is stored against a visitor ID in a cookie. More information [here](https://marketing.adobe.com/resources/help/en_US/target/ov/c_cookie_behavior.html).

# Step 2
In the Target UI go to Audiences > Profile Scripts and create a script. Each script returns a value and is evaluated each time a request is made to Target. More information on the syntax is available [here](https://marketing.adobe.com/resources/help/en_US/target/target/c_script_profile_attributes.html) but if you know even a small amount of JavaScript, you will be able to do a lot with profile scripts. The right-hand menu shows a list of available tokens. This is useful as a reminder when you are writing your scripts. We will create a script that captures the value of a URL parameter called city by writing:  
`if (page.param('city')) return page.param('city');`  

# Step 3
Create an Audience with this data value by selecting Visitor Profile from the drop-down menu of options when you add rules to your [audience](https://marketing.adobe.com/resources/help/en_US/target/target/c_target_rules.html). All profile scripts begin with user.

 