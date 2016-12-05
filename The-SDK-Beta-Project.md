We are starting an SDK beta test program at Branch.

We would love to get new features to developers quicker but we can't disrupt the majority of Branch developers who depend on the Branch SDK to simply work.

New features and fixes inevitably break things.  The Beta project is for developers who want features and fixes quicker, are aware that some things may break, and are generous enough with their time to do extra testing, report problems, send feedback and make suggestions.

If you want to beta test the Branch SDK, simply use the Github BranchMetrics/ios-branch-deep-linking 'beta' branch:

```
git clone ssh://git@github.com/BranchMetrics/ios-branch-deep-linking.git
cd ios-branch-deep-linking
git checkout beta
```

If you use Cocoapods, in your `Podfile`, update your Branch pod line  to look like this:

```
target "TestBed-Swift" do
  pod 'Branch', :git => 'https://github.com/BranchMetrics/ios-branch-deep-linking.git', :branch => 'beta'
end
```

We want to move faster and better.  We can do it, with your help.

Please send us your crashes, bugs, and gripes.  The beta project is all about feedback.  

Let's get better code out faster!
Ed
