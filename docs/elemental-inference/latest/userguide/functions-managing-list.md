

# Listing and viewing functions

In the following commands, replace `{{us-west-2}}` with your AWS Region, and `{{function-id}}` with the ID of the function.

```
aws elementalinference list-functions \
  --region {{us-west-2}} \
  --max-results 50

aws elementalinference get-function \
  --region {{us-west-2}} \
  --id {{function-id}}
```

`list-functions` is paginated: pass up to 100 in `maxResults`, and pass the `nextToken` from the response to get the next page. With the AWS CLI, attach the token to the option with an equals sign, as in `--next-token={{token}}`: a token can begin with a hyphen, and the AWS CLI reads a separate value that begins with a hyphen as another option. If you omit `--max-results`, the AWS CLI gets every page for you. Each summary includes the name, status, target, and `contextTypes`, so you can find the functions that use a particular kind of context without calling `get-function` for each one.