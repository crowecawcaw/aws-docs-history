

# Get console access to a customer account

To use the AWS Management Console in a customer account, first get temporary credentials for the account through AWS IAM Cross Organization Delegation and Access (IAM CODA). Then generate a sign-in URL from those credentials.

The following procedure uses a Python script that calls the AWS sign-in federation endpoint, which is described in [Enable custom identity broker access to the AWS console](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_enable-console-custom-url.html) in the *IAM User Guide*.

**Tip**  
To stay signed in to your service provider account in the same browser, turn on multi-session support in the console before you open the sign-in URL. For more information, see [Signing in to multiple accounts](https://docs.aws.amazon.com/awsconsolehelpdocs/latest/gsg/multisession.html) in the *AWS Management Console Getting Started Guide*.

1. Save the following Python 3 script in a file named `console_url.py`.

   ```python
   import argparse
   import json
   import os
   import sys
   import urllib.error
   import urllib.parse
   import urllib.request
   
   
   FEDERATION_ENDPOINT = "https://signin.aws.amazon.com/federation"
   
   
   def report_error(status, body, credentials):
       # Scrub each credential from the body: raw, URL-encoded, and as JSON.
       redactions = {
           text
           for value in credentials.values()
           for text in (
               value,
               json.dumps(value)[1:-1],
               urllib.parse.quote(value, safe=""),
               urllib.parse.quote_plus(value),
           )
       }
       for text in sorted(redactions, key=len, reverse=True):
           body = body.replace(text, "[REDACTED]")
       print(
           f"Federation request failed (HTTP {status}). Response body:\n{body}",
           file=sys.stderr,
       )
       return 1
   
   
   def main():
       parser = argparse.ArgumentParser(
           description=(
               "Generate an AWS Management Console sign-in URL using temporary "
               "AWS credentials from environment variables."
           ),
           epilog=(
               "The sign-in URL is valid for 15 minutes after the sign-in token is "
               "issued. Treat it as a secret: it grants console access."
           ),
       )
       parser.add_argument(
           "--destination",
           default="https://console.aws.amazon.com/",
           help="console destination URL (default: %(default)s)",
       )
       parser.add_argument(
           "--issuer",
           default="aws-console-url-script",
           help="issuer identifier (default: %(default)s)",
       )
       parser.add_argument(
           "--duration",
           type=int,
           metavar="SECONDS",
           help=(
               "console session duration, 900-3599 seconds. Do not use this option "
               "if you assumed the role from another role session. When omitted, "
               "the console session lasts as long as the temporary credentials."
           ),
       )
       args = parser.parse_args()
       if args.duration is not None and not 900 <= args.duration <= 3599:
           parser.error("--duration must be between 900 and 3599 seconds")
   
       # Environment variables supply the credentials; there is no other input.
       credentials = {
           "sessionId": os.environ.get("AWS_ACCESS_KEY_ID", ""),
           "sessionKey": os.environ.get("AWS_SECRET_ACCESS_KEY", ""),
           "sessionToken": os.environ.get("AWS_SESSION_TOKEN", ""),
       }
       if not all(credentials.values()):
           print(
               "Temporary AWS credentials (for example, from assume-role) are "
               "required. Set nonempty AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, "
               "and AWS_SESSION_TOKEN environment variables.",
               file=sys.stderr,
           )
           return 1
   
       # Your credentials go only to the federation endpoint; nothing prints yet.
       params = {"Action": "getSigninToken", "Session": json.dumps(credentials)}
       if args.duration is not None:
           params["SessionDuration"] = args.duration
       request = urllib.request.Request(
           FEDERATION_ENDPOINT,
           data=urllib.parse.urlencode(params).encode("ascii"),
           method="POST",
       )
       try:
           try:
               response = urllib.request.urlopen(request, timeout=30)
           except urllib.error.HTTPError as error:
               response = error
           with response:
               status = response.getcode()
               body = response.read().decode("utf-8", errors="replace")
       except Exception:
           # Exceptions can hold request details: keep them out of output.
           print("Could not read the AWS federation response.", file=sys.stderr)
           return 1
   
       # Only a 200 response leads to a sign-in URL.
       if status != 200:
           return report_error(status, body, credentials)
       # No token, no URL: the token must be a string and nonempty.
       try:
           token = json.loads(body)["SigninToken"]
           if not isinstance(token, str) or not token:
               raise ValueError("Missing or empty SigninToken")
       except (ValueError, KeyError, TypeError):
           return report_error(status, body, credentials)
   
       # Generate the sign-in URL for the issuer and destination given.
       login_params = {
           "Action": "login",
           "Issuer": args.issuer,
           "Destination": args.destination,
           "SigninToken": token,
       }
       print(FEDERATION_ENDPOINT + "?" + urllib.parse.urlencode(login_params))
       return 0
   
   
   if __name__ == "__main__":
       sys.exit(main())
   ```

1. Get temporary credentials for the customer account. For instructions, and for what to do if the request to assume the role fails, see [Get programmatic access to a customer account](operator-programmatic-access.md).

1. Set the `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `AWS_SESSION_TOKEN` environment variables. If you copied the credentials in the AWS Identity and Access Management (IAM) console, paste the commands into the shell where you run the script. If you used the AWS Command Line Interface (AWS CLI), set the variables to the `Credentials.AccessKeyId`, `Credentials.SecretAccessKey`, and `Credentials.SessionToken` values in the output of the `assume-role` command.

1. Run the script. The script prints a sign-in URL. Anyone who opens the URL signs in to the customer account with your session, so don't share the URL or log it.

   ```bash
   python3 console_url.py
   ```

   To set the length of the console session, add `--duration` with a value from 900 to 3599 seconds, for example `--duration 1800`. Don't use `--duration` if you used an IAM role, and not an IAM user, to assume the customer's role. In that case, the request fails. Without `--duration`, the console session lasts as long as the temporary credentials.

1. Open the URL in a browser within 15 minutes. If the script fails or the URL doesn't work, see [Getting a sign-in URL fails](operator-troubleshooting.md#operator-troubleshooting-console-url).