The Microsoft Authentication Library for Java (MSAL4J) enables applications to integrate with the [Microsoft identity platform](https://aka.ms/aaddevv2). It allows you to sign in users or apps with Microsoft identities (Azure AD, Microsoft accounts and Azure AD B2C accounts) and obtain tokens to call Microsoft APIs such as [Microsoft Graph](https://graph.microsoft.io/) or your own APIs registered with the Microsoft identity platform. It is built using industry standard OAuth2 and OpenID Connect protocols.
<br/><br/>

## Overview

1. [Why use MSAL4J?](Why-use-MSAL4J)

2. **Pre-requisite**: Before using MSAL4J you will have to [register your applications with Azure AD](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-integrating-applications).

3. Learn about the supported [scenarios](Scenarios).

4. To start using MSAL4J, instantiate and configure the [client application](https://github.com/AzureAD/microsoft-authentication-library-for-java/wiki/Client-Applications).

5. Learn about the ways to [acquire a token](https://github.com/AzureAD/microsoft-authentication-library-for-java/wiki/Acquiring-Tokens) using MSAL4J. This returns an [IAuthenticationResult](https://github.com/AzureAD/microsoft-authentication-library-for-java/wiki/IAuthenticationResult).

6. Follow [best practices for a robust enterprise ready application](https://github.com/AzureAD/microsoft-authentication-library-for-java/wiki/Best-Practices-for-a-robust-enterprise-ready-application).

7. Refer [FAQ](https://github.com/AzureAD/microsoft-authentication-library-for-java/wiki/FAQs) for common issues and known bugs.
<br/><br/>


## Roadmap
Date | Release | Main features
-----| ------- | ---------|
Mar 25 2022 | [1.11.3](https://github.com/AzureAD/microsoft-authentication-library-for-java/releases/tag/v1.11.3) | Allow client assertions as callbacks and as per-request parameters 
Feb 9 2022 | [1.11.2](https://github.com/AzureAD/microsoft-authentication-library-for-java/releases/tag/v1.11.2) | Updated oauth2-oidc-sdk version to address security vulnerability
Feb 3 2022 | [1.11.1](https://github.com/AzureAD/microsoft-authentication-library-for-java/releases/tag/v1.11.1) | Fixed Retrofit security vulnerabilities
Jul 6 2021| [1.11.0](https://github.com/AzureAD/microsoft-authentication-library-for-java/releases/tag/v1.11.0) | Adds ability to override authority in AcquireToken callsSupport for ADFS 2019 
12/2019| 1.1.0 | Support for custom HTTP client configuration
12/2019 | 1.0.0 | [GA of MSAL Java](https://developer.microsoft.com/en-us/identity/blogs/microsoft-authentication-libraries-for-java-and-python-are-now-generally-available/)
11/2019 | 1.0.0 | [Public Preview of MSAL Java](https://github.com/AzureAD/microsoft-authentication-library-for-java/wiki/msal-java-1-release)
10/2019 | 0.7.0-preview | [Milestone 0.7.0-preview](https://github.com/AzureAD/microsoft-authentication-library-for-java/milestone/3)
10/2019 | 0.6.0-preview | [Milestone 0.6.0-preview](https://github.com/AzureAD/microsoft-authentication-library-for-java/milestone/2)
07/2019 | 0.5.0-preview | Improved JavaDoc reference, Exceptions, added cache lookup to client credentials grant
06/2019 | 0.4.0-preview | Exposed AcquireToken by refresh token
05/2019 | 0.3.0-preview | FOCI support, Interfaces, Cache compatibility with MSAL .NET, Python  |
05/2019 | 0.2.0-preview | Support for B2C accounts |
02/2019 | 0.1.0-preview | ADAL parity, builder pattern, telemetry, cache, authority aliases
