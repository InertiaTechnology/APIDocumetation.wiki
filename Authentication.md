Different API functions have different authentication requirements depending on the nature of the function and the access required. All most functions require an API key, which is specific for each version of the API (this will be provided for you when you register with us).

For functions requiring authentication for access, you must first use the authentication function to obtain an access key. You do this by logging in with your username and password. The system will then return an authentication key for your particular session, which (along with your username and the API key), will be used to authenticate your permission from that point on.

## API Key

The API key is a 40-character hash string.

## Username and Password

Your username is unique to yourself, and is what you used to register with us. In most cases, it will be your email address.

Your password is an 8 to 32-character string that you have defined. It's requirements are:
* 8 to 32 characters in length
* At least one number
* At least one character

The variation of characters is limited because password entropy actually increases most based on length, not apparent randomness of characters. We encourage you to make long passwords, and if you are connecting to us through your own software where the password is stored in the system, use a hash string with a full 32 characters.

## Sessions

A total of four (4) simultaneous sessions can exist for one username/password combination. When attempting to log in with more than this amount, you will receive an error and be required to close other connections before logging in. See the auth/close function for more information on closing sessions.

## Expiration

By default, sessions expire after a period of non-user.