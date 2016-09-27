[authcode link](http://localhost:3000/oauth2/authorize?client_id=123&response_type=code&redirect_uri=http://localhost:3000)

### fetching access token:

    http --auth 123:456 http://localhost:3000/oauth2/token code=uOAhLt4tsrfzD65L grant_type=authorization_code redirect_uri=http://localhost:3000
