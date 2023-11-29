# ORCiD SSO Code Documentation

## User account creation

### How user sign-up works
Before users can utilize the ORCiD Single Sign-On (SSO) feature on Agora, they must first create an Agora account linked to their ORCiD profile. The account creation process begins on Agora’s registration page, where users will find a convenient ‘Join with ORCiD’ button.

Upon clicking this button, users will be seamlessly redirected to the ORCiD platform, where they will be prompted to log in and grant Agora permission to access their information. Once this authorization step is successfully completed, Agora will create an account for the user within its database.

After the account is created, users will be directed to Agora’s sign-in page. Here, they can choose the ‘Sign in with ORCiD’ option, which will authenticate their identity using the linked ORCiD profile, providing a streamlined and secure login experience.


### Step 1: Getting Users ORCiD ID
```html
if( process.env.ORCID_AUTHENTICATION === 'true' ) {
    %>                                 
        <script async src="/js/orcid-widget-signup.js"></script>
        <div id="orcidWidget" data-size='lg' 
        data-clientid="<%= process.env.ORCID_CLIENT_ID %>" data-env='sandbox' data-scopes='' 
        data-redirecturi='[Redirect Link]'></div>
    <%
}
```
ORCiD provides a widget to help get started with implementation [Link](https://github.com/ORCID/orcid-auth-widget). This widget gets user information like the users ORCiD identification number, given name, family name, and access token. The widget is run using the `<script src="/js/orcid-widget-signup.js"></script>`.

```JavaScript
$.ajax({
	url: "/user/orcid",
	type: "POST",
	data: JSON.stringify(
		{
			"orcidId": signedInIdToken.iss + "/" + signedInIdToken.sub,
			"orcidGivenName": signedInIdToken.given_name,
			"orcidFamilyName": signedInIdToken.family_name,
			"orcidIdToken": id_token
		}
	),
	contentType: "application/json; charset=utf-8"})
	.done((data) => {window.location = data.redirect});
```

The one issue we ran into with the ORCiD widget is that it is run on the client. We need to get that information from the client to the server to do account creation. That is what the ajex function does above. It was added to the provided ORCiD widget to add the client to sever functionality need. The information we get from the client is sent as a POST request to `/user/orcid`. 

```JavaScript
router.route( '/orcid' )
    .get( async ( req, res ) => {
        await userController.orcidSignUpPassthrough( req, res );
    })
    .post(async ( req, res ) => {
        await userController.orcidSignUp( req, res );
    });
```
The `.get` of this function is needed for the way redirect URI work on ORCiD. We as the developer tell ORCiD the URI we want the user sent to once they are done authentication on ORCiD. On Agora we tell ORCiD we want users to be sent back to `freeagora.org/user/orcid` and that is why we need the pass through to collect the information ORCiD passes back. The `.post` is used after we collect that information from the pass through and are trying to create an account.

### Step 2: Creating the Account
```JavaScript
exports.orcidSignUp = async function( req, res ) {
    [...]
    const HTTPreq = http.request(options, function (HTTPres) {
        const chunks = [];

        HTTPres.on("data", function (chunk) {
            chunks.push(chunk);
        });

        HTTPres.on("end", function () {
            const body = Buffer.concat(chunks);
            xmlString = body.toString();

            const { DOMParser } = require('xmldom');

            // Parse the XML string
            var parser = new DOMParser();
            var xmlDoc = parser.parseFromString(xmlString, "text/xml");

            // Get all email elements
            var emailElements = xmlDoc.getElementsByTagName("email:email");
            
            // if user has multiple emails on account then we get the first
            for (var i = 0; i < emailElements.length; i++) {
                var emailElement = emailElements[i];
                var email = getEmailAddress(emailElement);
                const emailPattern = /^[a-zA-Z0-9._-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,4}$/;
                if (emailPattern.test(email)){
                    createOrcidAccount(email);
                    break;
                }
            }
```
The first step in creating an account on Arora is getting the user’s email. Because email is not one of the variables delivered by the widget, we need to find it. This HTTP request does that by going to `pub.sandbox.orcid.org/v3.0/${orcidID}/email`. This request gives us an XML string and the code takes that string and parses out the email.

```JavaScript
async function createOrcidAccount(primaryEmail) {
    const userid = req.body.orcidGivenName;

    let profileImage = 'profile-default.png';
        
    // randomly generate a 7 character extesion
    const extension = createRandomExtension( 7 );
    const usename = req.body.orcidGivenName + "-" + extension;
    createUser(primaryEmail, usename, req.body.orcidGivenName, req.body.orcidFamilyName, req.body.orcidIdToken, profileImage, req, res, false, true);               
}
```
Once the email is found we are able to create a user on Agora with the information provided by ORCiD. Once this code is done the user is sent to sign-in. 

### Know Issue
ORCiD allows the user to decide how visible their email is. The three options are: `Everybody`, `Trusted Parties`, and `Only Me`. If the user chooses anything but `Everybody` then Agora will not be able to get the email and will not be able to authenticate it.
```JavaScript
if (emailElements.length === 0){
    res.end(JSON.stringify({"redirect": "/user/orcid-user-issue"}));
}

[...]

router.route( '/orcid-user-issue' )
    .get( async ( req, res ) => {
        res.render( 'user-signup', 
        {error_message: "Account not created! Verify that your email remains publicly accessible in ORCiD."});
    })
```
The user will be notified that the account failed to create, and they need to go to OCRiD and make that change. In the future we could just use the Users ORCiD ID as their email as that is also unique but at the moment that is not viable.

## User account Sign-In
### Step 1: Getting Users Sign-In Information
The process we take to get information for Sign-In is exactly the same as Sign-Up. We run the same widget provided by ORCiD and collect the same information.

### Step 2: Authentication
```JavaScript
async function loginOrcidAccount(primaryEamil) {
        const userid = req.body.orcidGivenName;

        let user = await userService.getUserByEmail( primaryEamil );        

        if (user)  {
            req.session.isAuth = true;
            req.body.signInEmail = primaryEamil;
            await signIn( req, res );

            if( req.session.authUser.emailValidated ) {              
                res.end(JSON.stringify({"redirect": "/dashboard"}))
            }
        }
        else {
            res.end(JSON.stringify({"redirect": "/orcid-auth-issue"}))
        }
    }
};
```
Once we find an email in the HTTP request, we then try to find a user with that email. If that email exists, then we authenticate that user and send them to the dashboard. If it does not exist, they are sent to create their account. 

## What else?
### Email Verification 
An important aspect of ORCiD is that it only lets you make your email public if it is verified. Because of that we do not need to do email verification because it has already been done by ORCiD. 

### Local Development 
Because of the security measures put in place by ORCiD you cannot work on development locally without getting access from Prof. Gormanly. This is because of the redirect URI talked about above. This redirect needs to be manually entered on ORCiD. You also need access to the ORCID client IDs that Prof. Gormanly has access to.

### Demo
Here is a quick video demonstration how the user experience would be and showing the accounts being created in the database [Demo 1](https://youtu.be/5AxFrE4ODVI?si=zNEITzTRv0rqlbmK) & [Demo 2](https://youtu.be/B66aKbbQbsg).