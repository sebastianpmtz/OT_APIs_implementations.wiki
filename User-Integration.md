The only interaction the users will have with Ayrshare is through the social networks linking page. Ayrshare organizes each of the users into what is called a 'User Profile'. A User Profile can have one connection to each social network.

![image](https://github.com/sebastianpmtz/OT_APIs_implementations/assets/104516515/7bc36e52-82be-40d6-9c69-49f356f87032)
## Page Customization:
We can customize many portions of the social linkage page for either all users or specific users.
- Add your own company logo or remove entirely.
- Select which social networks your users can access.
- Remove links to help pages and [add our own help pages](https://docs.ayrshare.com/multiple-client-accounts/create-manage-multi-account-profiles#help-links-visible).
- Add or remove the [profile image](https://docs.ayrshare.com/multiple-client-accounts/create-manage-multi-account-profiles#profile-image-and-log-out-visible) and logout for your users.
- Set the [top and sub headers](https://docs.ayrshare.com/rest-api/endpoints/profiles#create-a-user-profile) on the social account linkage page. We can show your user's name, their business, another message, or remove entirely.
---
## API Integration for Business:
Each of your users is set up as an Ayrshare user profile. A user profile gets one connection to each social network.
![image](https://github.com/sebastianpmtz/OT_APIs_implementations/assets/104516515/daa01249-532b-46d3-bcc9-39c7cbaaa082)
- A common workflow is to make two endpoint calls from the app or platform. 1) [create](https://docs.ayrshare.com/rest-api/endpoints/profiles#create-a-new-profile) a new Ayrshare profile and 2) [generate](https://docs.ayrshare.com/rest-api/endpoints/profiles#generate-a-jwt) the JWT URL to display the social linkage page to our user.
- After the user links their social media accounts we will be able to post to and manage their accounts via the API.

<mark>During our onboarding as a Business Plan client, we'll receive a personalized integration package with important set up and domain information, example endpoint calls, and more.</mark>