# My Authorization Code Flow

![AuthorizationCodeFlowImage](https://docs.microsoft.com/en-us/azure/active-directory/develop/media/v2-oauth2-auth-code-flow/convergence-scenarios-native.svg)

[Official Microsoft Source](https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-auth-code-flow)

ID Tokens should be used to validate that a user is who they claim to be and get additional useful information about them - it shouldn't be used for authorization in place of an access token.

## Authentification vs Authorization

[Microsoft Guide](https://docs.microsoft.com/en-us/azure/active-directory/develop/authentication-vs-authorization)

## How to use MSAL library with Redux ?

[Adrian Hall - Tutorial I followed](https://adrianhall.github.io/javascript/react/2020/03/06/msal-react-redux/)

[Microsoft Doc on SPA Configuration](https://docs.microsoft.com/en-us/azure/active-directory/develop/scenario-spa-app-configuration?tabs=javascript)

[Microsoft Official Tutorial for SPA and MSAL Library](https://docs.microsoft.com/en-us/azure/developer/javascript/tutorial/single-page-application-azure-login-button-sdk-msal)

[Another very important Tutorial on how to protect Azure Functions](https://cmatskas.com/create-an-azure-ad-protected-api-that-calls-into-cosmosdb-with-azure-functions-and-net-core-3-1/)

It highlights a very important config to do manually on Azure :

You'll also need to update the AccessTokenAcceptedVersion to 2 (i.e. AAD v2) or otherwise the token validation process will fail later in our Functions code.

## How to retrieve the client identity ?

[Microsoft Doc](https://docs.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger?tabs=csharp#working-with-client-identities)

## What is PKCE (prononced pixy) ?

Une surcouche pour la sécurisation de l'Autorisation Code Flow.

[More details - in french](https://blogs.infinitesquare.com/posts/web/open-id-connect-et-oauth-les-differents-flow-de-connexion)
