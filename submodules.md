https://codingkilledthecat.wordpress.com/2012/04/28/why-your-company-shouldnt-use-git-submodules/ 
https://www.philosophicalhacker.com/post/using-git-submodules-effectively/

### What I have learned:

Submodule might be a good thing when it is about `separation`.

Basically I mean the production code and test separation.

---

The flow of `pull request` when we are using submodules would be strange:
1. pull request in submodule with tests
2. merge
3. pull request in main repo
4. merge

Since we have travis and coveralls only in the main repo and considering this strange flow above; this just doesn't make sense.

#### Conclusion:

Submodules might be good, but not for us. Not for `regionalizer`.
...and it doesn't make sense to use submodules just because we want to be `cool guys`