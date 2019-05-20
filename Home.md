MSAL4J (Microsoft Authentication Library for Java) is an authentication library which enables you to acquire tokens from Azure AD, to access protected Web APIs (Microsoft APIs or applications registered with Azure Active Directory).
<br/><br/>
## Overview

1. [Why use MSAL4J?](https://github.com/AzureAD/microsoft-authentication-library-for-java/wiki/Why-use-MSAL4J-%3F).

2. **Pre-requisite**: Before using MSAL4J you will have to [register your applications with Azure AD](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-integrating-applications).

3. Instantiate and configure the [Client Application](https://github.com/AzureAD/microsoft-authentication-library-for-java/wiki/Client-Applications).

4. Learn more about the ways to [acquire a token](https://github.com/AzureAD/azure-activedirectory-library-for-java/wiki/Acquire-tokens) using MSAL4J. This returns an [AuthenticationResult](https://github.com/AzureAD/azure-activedirectory-library-for-java/wiki/AuthenticationResult).

5. Follow [best practices for a robust enterprise ready application](https://github.com/AzureAD/microsoft-authentication-library-for-java/wiki/Best-Practices-for-a-robust-enterprise-ready-application).

6. Refer [FAQ](https://github.com/AzureAD/microsoft-authentication-library-for-java/wiki/FAQs) for common issues and known bugs.
<br/><br/>
## Roadmap
Date | Release | Blog post| Main features
------| ------- | ---------| ---------
*(Not Started)* | *MSAL vFuture* |  | TBA
*(Not Started)* | *MSAL vNearFuture* |  | ADFS 2019, B2C support, FOCI support
*(In progress)* | *MSAL 0.0.x |  | Aligning API to MSAL API, Builders, E2E Tests, Telemetry, Cache, Authority Aliases
*January 2019* | 0.0.1 |  | ADAL parity
