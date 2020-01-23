# Handle SameSite cookie changes in Chrome browser

## What is SameSite?

SameSite is a property that can be set in HTTP cookies to prevent Cross Site Request Forgery(CSRF) attacks in web applications.
When SameSite is set to **Lax**, the cookie is sent in requests within the same site and in GET requests from other sites. A value of **Strict** ensures that the cookie is sent in requests only within the same site. By default, the SameSite value is NOT set in browsers and therefore there are no restrictions on cookies being sent in requests. An application would need to opt-in to the CSRF protection by setting Lax or Strict per their requirements.

## SameSite changes and impact on authentication

Recent [updates to the standards on SameSite](https://tools.ietf.org/html/draft-west-cookie-incrementalism-00) propose protecting apps by making the default behavior of SameSite when no value is set to Lax. This means cookies will be restricted on HTTP requests except GET made from other sites. Additionally, a value of **None** is introduced to remove restrictions on cookies being sent. These updates will soon be released in an upcoming version of the Chrome browser.

When web apps authenticate with Azure AD using OpenID Connect auth code flow, Azure AD makes an HTTP form_post request to send the auth code. This request also contains cookies with authentication state. With the new updates to the default behavior of SameSite in Chrome browser, the cookies will be restricted, thereby resulting in authentication failures.

## Mitigation and samples

To overcome the authentication failures, web apps authenticating with Azure AD can set the SameSite property to None when running on the Chrome browser. Note that other browsers do not have these updates yet and are following the previous behavior of SameSite. Therefore, to support authentication on multiple browsers web apps will have to set the SameSite value to None only on Chrome and leave the value empty on other browsers. Application developers are also advised to implement other CSRF protections when setting SameSite to None since the default CSRF protection offered by SameSite is disabled.
This approach is demonstrated in our code samples below:
https://github.com/Azure-Samples/ms-identity-java-webapp  
https://github.com/Azure-Samples/ms-identity-java-webapi

## References

[ASP.NET Blog on SameSite issue](https://devblogs.microsoft.com/aspnet/upcoming-samesite-cookie-changes-in-asp-net-and-asp-net-core/)
