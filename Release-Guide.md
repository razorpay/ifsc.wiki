Hi there, just follow this guide step by step to do a new release for the razorpay/ifsc and other packages.

1. Create a new branch. The branch name must be `release/x.y.z`. Start with a patch version bump unless you are making code level changes, in which case you can use a minor/major version bump.
2. Grep for the current version in the codebase. Change it everywhere except for `package-lock.json`
3. Commit this as `[release] x.y.z` and create a new Pull Request with this branch
4. Wait for the build. Visit the `build` step on wercker for this commit and download the `artifacts.tar` file
5. Extract the artifacts, and copy the `banks.json`, `sublet.json`