There are 3 Realm secrets that you need to obtain and configure when deploying the Google OAuth stuff:

|Value Name|Type|Description|
|---|---|---|
| `GOOGLE_ACCOUNT_ID` | Plain text | This points to the account you wish to query, such as MongoDB. MongoDB's account ID is 'UCK_m2976Yvbx-TyDLw7n1WA', which was obtained [here](https://developers.google.com/youtube/v3/docs/channels/list?apix=true&apix_params=%7B%22part%22%3A%5B%22id%22%5D%2C%22forUsername%22%3A%22MongoDB%22%7D) |
| `GOOGLE_CLIENT_ID` | Secret | Obtained from https://console.developers.google.com/apis/credentials by setting up a new application, and then adding an OAuth Client ID. Select "Web application", and add the webhook's URL as the "Authorized redirect URI" |
| `GOOGLE_CLIENT_SECRET` | Secret | See GOOGLE_CLIENT_ID |