- [What are Branch Deep Links?](#what-are-branch-deep-links)
- [What does the Branch SDK do?](#what-does-the-branch-sdk-do)
- [Branch Metrics iOS SDK Reference at Github](https://github.com/BranchMetrics/ios-branch-deep-linking/blob/master/README.md)
- [Branch Metrics iOS Reference at Branch](https://dev.branch.io/getting-started/sdk-integration-guide/guide/ios/)
- [The SDK Beta Project](https://github.com/BranchMetrics/ios-branch-deep-linking/wiki/The-Branch-SDK-Beta-Project)

## What are Branch Deep Links?

Branch deep links provide deferred and contextual mobile deep linking.

A deferred deep link is a URL-type link that has an end goal -- like opening a specific view in an app -- but may require intermediate steps before reaching that goal.  The intermediate steps might be steps like directing a user to download the app from the app store first, or viewing an informational or marketing web page, before opening the linked view in the app.

Branch links helps mobile apps grow with smart deep links.  Links that power referral systems, links that are shared through email or SMS, or links with app invites.

Branch links retain full attribution and analytics through each stage of a link's lifecycle.
 
Learn more about how to use deferred deep links at [Branch.io](https://branch.io/)

## What Does the Branch SDK Do?

The Branch SDK is a small shim that helps your app handle deferred deep links.

More specifically, the SDK helps coordinate the interaction between your deep links, the Branch back-end ecosystem of link tools, and your app.
