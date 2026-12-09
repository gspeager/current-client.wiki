# Push Preview

A push shows what it sends before it goes: the commits, files and tags, where they go, and anything worth a second look. It's read from the repository on your computer, as of the last fetch, and nothing is contacted.

## When it shows

**Push**, **Commit and push**, a branch's first push, **Force-push (with lease)…** and **Push tags** each show the preview first. Its button, such as **Push**, sends it. **Cancel** sends nothing, and after **Commit and push** leaves the commit made.

To see it less often, turn off **Preview every push** in [Settings → Network](Settings-and-Preferences#network). It then shows only for a force-push, a new branch, tags, a push that runs a pre-push hook, or something worth a second look.

Some pushes have no preview: one tag's **Push tag**, a stack's **Push all**, and the pushes that the **Create pull request** and **Publish release** forms make.

## What it shows

- **Where it goes:** the branch, the branch on the remote and the address Git pushes to, with **New branch** or **Force** when it is one. A password or token in the address is masked.
- **Commits:** drawn on the commit graph, from `HEAD` down to the commits marked **On remote** that they build on. Each has the email it carries, in amber when that isn't the one expected for the remote. A commit with a secret in it is marked **Secret**.
- **Files**, and the five **Largest files**, with their sizes. They aren't read for more than 2,000 commits.
- **Tags** that go along.
- **Runs first:** the pre-push hooks Git runs before it sends anything, with the tool that wrote one, such as Husky. **Open Hooks** closes the preview and lists them, to [switch one off](Settings-and-Preferences#git-hooks). A hook that's off isn't listed, and finding them runs none.

## Worth a second look

At the top, the preview says when:

- **The push will be refused,** because the remote branch has commits yours doesn't.
- **Commits carry another email** than your Git `user.email`, or than the [identity rule](Committing-Changes#the-right-email-for-each-remote) the remote matches. It names the first three and counts the rest.
- **A file is 50 MB or more.** Many hosts refuse or warn about one that large.
- **The host protects the branch,** with host integration on. See [Protected branches](Host-Integration#protected-branches).
- **It goes somewhere other than you fetch from,** because of the remote's `pushurl` or a `pushInsteadOf` rule, or to more than one address.
- **It isn't private on the way:** an `http://` address sends the push and any sign-in unencrypted, and with `http.sslVerify` off, Git doesn't check the server's certificate.
- **The address holds a password or token,** which Git keeps in its config file in plain text.

These only warn. You can push anyway.

## Secrets

The preview looks for secret-looking strings, such as API keys and tokens, in every commit the push sends, and lists each with its commit, file and line. It includes one a later commit removed, since the commit that added it goes too.

Click a commit to open it in History, or choose **Tidy up history** to take the secret out before you push; see [Tidy up history](History-and-the-Commit-Graph#tidy-up-history). Nothing is looked up online. The rules, and the switch that turns them off, are the same as for [what's staged](Committing-Changes#staged-changes-report). More than 500 commits aren't checked.

## Before a force-push

A force-push also shows the commits it takes off the remote, as of your last fetch, in a lane of their own, outlined and struck through. Each is marked:

- **Replaced:** your branch has the same change under another commit, as after a rebase.
- **No match:** your branch has no commit with that change, so the push loses it.
- **Merge:** a merge commit, which can't be matched and isn't counted as lost.
- **Other author:** someone else wrote it. Losing one is called out at the top.

**Already on the remote** lists secrets in those commits. They were published already, and rewriting history doesn't take them back: replace each one where it was issued.

The preview says when the remote branch last changed here. The force-push goes ahead only if the remote branch is still at the commit the preview showed, so a background fetch while it's open can't let it overwrite something you haven't seen. The commits it overwrites stay in [Recover](Undo-and-Recovering-Work#recover-discarded-work).
