Welcome to the SwiftCompactCalendar wiki!

### Updating the Cocoapods version

After you merge your PR with your changes, you'll need to push it up so that everyone can have access to it. In order to do this, ensure that you're registered. To register, in terminal run `$ pod trunk register EMAIL [YOUR_NAME]`.

Next, you'll need to create a tag for it. You can do it either through github or running the commands in terminal:
```
$ git tag '0.0.1'
$ git push --tags
```

Last, you can push it up by running
`pod trunk push CompactCalendar.podspec`


### Troubleshooting

If you run into this error `Netrc::Error - Permission bits for '/Users/<yourUsername>/.netrc' should be 0600, but are 644`, you'll need to run `chmod 0600 ~/.netrc` in order to fix it 