# Release {VERSION}

The next planned release VERSION is MONTH YEAR.  The target dates are as follows:
- Kick off held DATE.
- Hand off to Technical Writers by DATE.
- Release by DATE.

## Release Checklist

### Prepare New Release

- [ ] Check the [Jenkins dashboard](https://jenkins.conjur.net/view/OSS%20Suite%20Components/) to ensure
      builds are green.
- [ ] If any builds have recently _not_ been green, review the project and determine whether updates are
     required pre-release.

     Components requiring updates pre-suite release (with issue links):
     - [ ] 
- [ ] Review the [unreleased changes](https://github.com/cyberark/conjur-oss-suite-release/wiki/Unreleased-Changes) in
     the wiki. Determine whether any additional releases will be required before creating a new suite release.

     Components requiring releases pre-suite release (with issue links):
     - [ ] 
- [ ] Create a [docs issue](https://github.com/cyberark/conjur-docs/issues/new?assignees=&labels=doc%2FReleaseNotes%2C+doc%2FWhatsNew&template=release-notes-update.md&title=)
     to add a new OSS suite release.

     Docs issue: [cyberark/conjur-docs#ISSUE_NO](https://github.com/cyberark/conjur-docs/issues/ISSUE_NO)
- [ ] Create a PR to update the [suite.yml](https://github.com/cyberark/conjur-oss-suite-release/blob/master/suite.yml)
     to include updated versions. Include a draft of the markdown release notes by running the following
     command in your release branch:

     ```
     summon -p keyring.py \
       --yaml 'GITHUB_TOKEN: !var github/api_token' \
       ./parse-changelogs \
       -v {suite release version} \
       -t release \
       -o RELEASE_NOTES.md
     ```

     PR link: [cyberark/conjur-oss-suite-release#PR_NO](https://github.com/cyberark/conjur-oss-suite-release/pull/PR_NO)

### Definition of Done & Release Notes

- [ ] Conjur product owner reviews and approves the PR.  All changes are:
   - [ ] Complete and usable by users
   - [ ] Documented
- [ ] Conjur product manager reviews the PR and adds "What's new" text in a comment.
- [ ] PR is updated to include "What's new" text.
- [ ] Conjur maintainer reviews and approves the PR, ensuring the PR checklist is complete for a release.
- [ ] Conjur maintainer merges the PR and [creates a tag](https://github.com/cyberark/community/blob/master/Conjur/CONTRIBUTING.md#tagging).
- [ ] Conjur maintainer copies the HTML release notes from the draft release to the docs issue.

### Finalize Release

- [ ] Technical writers publish the release notes.
- [ ] Conjur maintainer publishes the draft GitHub release.