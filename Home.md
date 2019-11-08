MSAL4J (Microsoft Authentication Library for Java) is an authentication library which enables you to acquire tokens from Azure AD, to access protected Web APIs (Microsoft APIs or applications registered with Azure Active Directory).
<br/><br/>
## Overview

1. [Why use MSAL4J?](https://github.com/AzureAD/microsoft-authentication-library-for-java/wiki/Why-use-MSAL4J-%3F)

2. **Pre-requisite**: Before using MSAL4J you will have to [register your applications with Azure AD](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-integrating-applications).

3. Instantiate and configure the [client application](https://github.com/AzureAD/microsoft-authentication-library-for-java/wiki/Client-Applications).

4. Learn more about the ways to [acquire a token](https://github.com/AzureAD/microsoft-authentication-library-for-java/wiki/Acquiring-Tokens) using MSAL4J. This returns an [IAuthenticationResult](https://github.com/AzureAD/microsoft-authentication-library-for-java/wiki/IAuthenticationResult).

5. Follow [best practices for a robust enterprise ready application](https://github.com/AzureAD/microsoft-authentication-library-for-java/wiki/Best-Practices-for-a-robust-enterprise-ready-application).

6. Refer [FAQ](https://github.com/AzureAD/microsoft-authentication-library-for-java/wiki/FAQs) for common issues and known bugs.
<br/><br/>

## Roadmap
Date | Release | Main features 
-----| ------- | ---------|
Coming Soon| 1.1.0 | [Milestone 1.1.0 ](https://github.com/AzureAD/microsoft-authentication-library-for-java/milestone/4)
11/2019 | 1.0.0 | [Public Preview of MSAL Java](https://github.com/AzureAD/microsoft-authentication-library-for-java/wiki/msal-java-1-release)
10/2019 | 0.7.0-preview | [Milestone 0.7.0-preview](https://github.com/AzureAD/microsoft-authentication-library-for-java/milestone/3)
10/2019 | 0.6.0-preview | [Milestone 0.6.0-preview](https://github.com/AzureAD/microsoft-authentication-library-for-java/milestone/2)
07/2019 | 0.5.0-preview | Improved JavaDoc reference, Exceptions, added cache lookup to client credentials grant 
06/2019 | 0.4.0-preview | Exposed AcquireToken by refresh token 
05/2019 | 0.3.0-preview | FOCI support, Interfaces, Cache compatibility with MSAL .NET, Python  |
05/2019 | 0.2.0-preview | Support for B2C accounts | 
02/2019 | 0.1.0-preview | ADAL parity, builder pattern, telemetry, cache, authority aliases
