# OAuth in Github

* Settings > Developer Settings > OAuth App
* Set Homepage URL to https://<public IP of server>:5000
* Set Callback to https://<public IP of server>/callback:5000
* Make note of client secret

# Creating Flask WebApp
* Install packages
```
apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev
apt install python3.10-venv
```
* Install venv
```
pip3 install virtualenvwrapper
```
* Make oauth directory
* Create creds.json
```
{
    "client_id":"potato",
    "client_secret":"carrot",
    "authorization_base_url":"https://github.com/login/oauth/authorize",
    "token_url":"https://github.com/login/oauth/access_token"
}
```
* create webapp.py, run on all IPs
```
from requests_oauthlib import OAuth2Session
from flask import Flask, request, redirect, session, url_for
from flask.json import jsonify
import os

app = Flask(__name__)


# This information is obtained upon registration of a new GitHub OAuth
# application here: https://github.com/settings/applications/new
client_id = "<your client key>"
client_secret = "<your client secret>"
authorization_base_url = 'https://github.com/login/oauth/authorize'
token_url = 'https://github.com/login/oauth/access_token'


@app.route("/")
def demo():
    """Step 1: User Authorization.

    Redirect the user/resource owner to the OAuth provider (i.e. Github)
    using an URL with a few key OAuth parameters.
    """
    github = OAuth2Session(client_id)
    authorization_url, state = github.authorization_url(authorization_base_url)

    # State is used to prevent CSRF, keep this for later.
    session['oauth_state'] = state
    return redirect(authorization_url)


# Step 2: User authorization, this happens on the provider.

@app.route("/callback", methods=["GET"])
def callback():
    """ Step 3: Retrieving an access token.

    The user has been redirected back from the provider to your registered
    callback URL. With this redirection comes an authorization code included
    in the redirect URL. We will use that to obtain an access token.
    """

    github = OAuth2Session(client_id, state=session['oauth_state'])
    token = github.fetch_token(token_url, client_secret=client_secret,
                               authorization_response=request.url)

    # At this point you can fetch protected resources but lets save
    # the token and show how this is done from a persisted token
    # in /profile.
    session['oauth_token'] = token

    return redirect(url_for('.profile'))


@app.route("/profile", methods=["GET"])
def profile():
    """Fetching a protected resource using an OAuth 2 token.
    """
    github = OAuth2Session(client_id, token=session['oauth_token'])
    return jsonify(github.get('https://api.github.com/user').json())


if __name__ == "__main__":
    # This allows us to use a plain HTTP callback
    os.environ['OAUTHLIB_INSECURE_TRANSPORT'] = "1"

    app.secret_key = os.urandom(24)
    app.run(debug=True)
```
* add `import json` to top
* Read in creds.json
```
fileObject = open("creds.json", "r")
jsoncontent = fileObject.read()
creds = json.loads(jsoncontent) 
```
* Change variables to use values from creds.json
```
client_id = creds['client_id']
```
* Change last block to use SSL
```
if __name__ == "__main__":
    # This allows us to use a plain HTTP callback
    os.environ['OAUTHLIB_INSECURE_TRANSPORT'] = "1"


    app.secret_key = os.urandom(24)
    # app.run(debug=True)
    app.run(host=”0.0.0.0”, port=”5000”,ssl_context="adhoc")
```
## Create and use venv
```
python3 -m venv venv
source venv/bin/activate
```
* Install wheel
```
pip3 install wheel
```
* Install requirements
```
pip3 install Flask
pip3 install pyOpenSSL
pip3 install requests_oathlib
```
* Run the app
```
python3 webapp.py
```
* Browse to https://<public IP of server>:5000

# Reflection

This lab went relatively smoothly, with some hiccups. I find that implementing an OAuth application using Amazon EC2 in the way we did may not be entirely practical. This is mainly because the public DNS and IP are subject to change, and thus in order to access the OAuth application the end-user must always have the current DNS/IP. One issue I had was that I used the wrong IP addresses when creating my PROD OAuth app, but this was easily alleviated. By completing this lab, I can see the usefulness that OAuth can provide to an application, and the benefits that it provides to an end-user.