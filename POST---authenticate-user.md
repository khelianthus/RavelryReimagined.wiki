# POST / authenticate user
https://www.ravelry.com/oauth2/auth   

**Auth Type**: OAuth 2.0

## Current token
**Header Prefix**: Bearer

## Configure New Token
**Token Name**: access_token  
**Grant type**: Authorization Code  
**Callback URL**: https://oauth.pstmn.io/v1/callback   
[x] Authorize using browser  
**Auth URL**: https://www.ravelry.com/oauth2/auth  
**Access Token URL**: https://www.ravelry.com/oauth2/token  
**Client ID**: Your client ID from Ravelry PRO  
**Client Secret**: Your client Secret from Ravelry PRO  
**Scope**: profile-only  
**State**: requeststate  
**Client Authentication**: Send as Basic Auth header

