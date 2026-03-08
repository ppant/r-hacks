# r-hacks

A collection of common R programming hacks and examples.

## 1. GitHub OAuth Authentication

This example demonstrates how to use OAuth 2.0 for authenticating with the GitHub API in R. It uses the `httr` package to handle the OAuth flow and `jsonlite` for parsing the JSON response.

### Prerequisites

To run the example script, you need to have R installed along with the following packages:

- `httr`
- `httpuv`
- `jsonlite`

You can install them using R:

```R
install.packages(c("httr", "httpuv", "jsonlite"))
```

### Getting Started

1. **Register a GitHub OAuth Application**:
   - Go to [GitHub Developer Settings](https://github.com/settings/developers).
   - Click on "New OAuth App".
   - Set "Homepage URL" to `http://github.com` (or any other valid URL).
   - Set "Authorization callback URL" to `http://localhost:1410`.
   - Once registered, you will get a **Client ID** and a **Client Secret**.

2. **Configure the Script**:
   - Open `oauth2-github.R`.
   - Replace the `key` and `secret` in the `oauth_app` function with your own Client ID and Client Secret:

     ```R
     myapp <- oauth_app("github",
                        key = "YOUR_CLIENT_ID",
                        secret = "YOUR_CLIENT_SECRET")
     ```

### Usage

Run the `oauth2-github.R` script in your R environment:

```R
source("oauth2-github.R")
```

The script will:
1. Open a browser window for you to authorize the application.
2. Retrieve an OAuth token.
3. Fetch a list of repositories from the GitHub API.
4. Extract specific information (e.g., name and creation date) from the response.

*Note: The script is currently configured to fetch repositories for a specific user and access a specific index in the returned list. You may need to modify the URL and the indexing logic for your own use case.*

## Contributing

Feel free to contribute more R hacks by submitting a pull request!
