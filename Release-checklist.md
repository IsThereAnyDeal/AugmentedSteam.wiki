To allow checkboxes, run in console (and don't refresh page!)
```
document.querySelectorAll(".task-list-item-checkbox").forEach(node => node.disabled = false);
```

# Preparation
- [ ] Bump version in `Info` class
- [ ] Bump version in manifest
- [ ] Update `changelog.txt`
- [ ] Update `changelog_new.html`
- [ ] Merge to `master`

## Chrome
- [ ] Copy extension to release folder
- [ ] Remove firefox specific stylesheets (css/*-firefox.css)
- [ ] Verify manifest, is correct, not containing Firefox info (`browser_specific_settings` field)
- [ ] *Verify extension from the release folder!*

## Firefox
- [ ] Merge `master` to `firefox-master`
- [ ] Verify manifest, is correct, containing `browser_specific_settings` field
- [ ] Ensure we're using correct DOMPurify version - hash must match with the official release
- [ ] *Verify extension from the release folder!*

# Submission

- [ ] Upload to [Addons.Mozilla.org](https://addons.mozilla.org/en-US/firefox/)
- [ ] Upload to [Google](https://chrome.google.com/webstore/developer/dashboard)

# After submission

## Github
- [ ] Create release tag
- [ ] Push release tag to GitHub repo
- [ ] Create release on GitHub

## Discord
- [ ] Publish news about new release