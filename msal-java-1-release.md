# MSAL Java 1.0.0 Released

## Overview

We are excited to announce the public preview release of [MSAL Java v1.0.0](https://github.com/AzureAD/microsoft-authentication-library-for-java/releases/tag/v1.0.0). MSAL Java is the recommended authentication library for Java applications to implement client side authentication flows using the [Microsoft identity platform](https://aka.ms/aaddevv2). It allows you to sign in users or apps with Microsoft identities (Azure AD, Microsoft accounts and Azure AD B2C accounts) and obtain tokens to call Microsoft APIs such as [Microsoft Graph](https://graph.microsoft.io/) or your own APIs registered with the Microsoft identity platform.

With the 1.0.0 release, MSAL Java achieves feature parity with the previous [ADAL Java](https://github.com/AzureAD/azure-activedirectory-library-for-java) library for Azure AD authentication scenarios. Additionally, MSAL Java allows your application to integrate with [Azure AD B2C](https://docs.microsoft.com/en-us/azure/active-directory-b2c/active-directory-b2c-overview#identity-providers).
The 1.0.0 version also marks the release of a production supported library with a stable API surface. We encourage you to try out [the latest msal4j](https://mvnrepository.com/artifact/com.microsoft.azure/msal4j/1.0.0) and [update your existing applications](https://docs.microsoft.com/en-us/azure/active-directory/develop/migrate-adal-msal-java) to use MSAL Java.

## Key highlights

Here are the great features you get with **MSAL Java 1.0.0**:

- A production supported library. MSAL Java is in public preview; however, the library is now stable and production ready. We will soon be making a GA release.
- An updated API using the Builder pattern. The current API has conceptual consistency with the other MSAL SDKs. The API in v1.0.0 is stable and any future breaking changes will only be made in a Major version following [Semantic Versioning](https://semver.org/).
- Integration with the [Microsoft identity platform](https://aka.ms/aaddevv2) allows authentication with Azure AD, MSA and Azure AD B2C accounts. You can find the list of [supported application types and scenarios here](https://docs.microsoft.com/en-us/azure/active-directory/develop/authentication-flows-app-scenarios#scenarios-and-supported-platforms-and-languages).
- Feature parity with ADAL Java for Azure AD scenarios.  Refer to this [migration guide](https://docs.microsoft.com/en-us/azure/active-directory/develop/migrate-adal-msal-java) to update your applications from ADAL to MSAL. (Note: You can authenticate with ADFS federated through Azure AD, but direct ADFS authentication is not yet available. Read more about [ADFS support](https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-java-adfs-support))
- Support for sharing the [token cache](https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-java-token-cache-serialization) with applications using other MSALs such as MSAL Python and MSAL .NET.
- [Developer samples](https://github.com/AzureAD/microsoft-authentication-library-for-java/tree/dev/src/samples) for different scenarios supported by MSAL Java.  

You can find more details in the [Release notes](https://github.com/AzureAD/microsoft-authentication-library-for-java/releases).

## Get started

You can get started with MSAL Java by following this [quickstart sample for a web app](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-v2-java-webapp).
To learn more visit the [MSAL Java wiki](https://github.com/AzureAD/microsoft-authentication-library-for-java/wiki).
