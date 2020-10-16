There are 3 Realm secrets that you need to obtain and configure when deploying the Google OAuth stuff:

|Value Name|Type|Description|
|---|---|---|
| `GOOGLE_ACCOUNT_ID` | Plain text | This points to the account you wish to query, such as MongoDB. MongoDB's account ID is 'UCK_m2976Yvbx-TyDLw7n1WA', which was obtained [here](https://developers.google.com/youtube/v3/docs/channels/list?apix=true&apix_params=%7B%22part%22%3A%5B%22id%22%5D%2C%22forUsername%22%3A%22MongoDB%22%7D) |
| `GOOGLE_CLIENT_ID` | Secret | Obtained from https://console.developers.google.com/apis/credentials by setting up a new application, and then adding an OAuth Client ID. Select "Web application", and add the webhook's URL as the "Authorized redirect URI" |
| `GOOGLE_CLIENT_SECRET` | Secret | See GOOGLE_CLIENT_ID |

## Upcoming Tasks

The webhook can be used to call YouTube API endpoints, as demonstrated at the end of the function code, but it hasn't been generalised yet. This has two stages:

## Make this YouTube OAuth flow useful to the app 
* Need a function within DREAM to check if appropriate auth is stored in the database, with a URL to redirect to if it isn't.
* The user should be redirected to the implemented endpoint with an ID to authenticate/authorize against. This step may involve them approving the app's access to their Google account. The auth information should be inserted into a collection, and then the user is redirected back to a page within DREAM. Now the appropriate auth will be available to the Realm app.

## Generalise the OAuth flow to work with other OAuth providers, such as Twitter

* This webhook should be configured by documents in a collection, instead of Realm Values & Secrets. That means we can authenticate & authorize many users across a bunch of platforms.

None of this is actually _too_ hard with MongoDb (I :heart: MongoDB), it just needs to be thought through and implemented.
