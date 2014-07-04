1. CocoaPods now has [authentication](http://guides.cocoapods.org/making/getting-setup-with-trunk)
2. If you would like access, register on CocoaPods trunk and send @jpsim an email requesting access
3. Existing CocoaPods specs versions can no longer be overwritten. A new spec with new version must be pushed. So we must limit modifications to new releases.
4. Please edit the podspec [here](http://github.com/realm/realm-cocoa), its latest version will be used every time there is a new release. Most of the time, this won't be necessary, since it automatically detects the version.
5. Build `realm-ios-#{version}.zip`
6. Upload `realm-ios-#{version}.zip` to `static.realm.io/downloads/ios/`
7. Update `static.realm.io/downloads/ios/latest` to redirect to the new zip
8. Build and push the docs to `static.realm.io`
9. Publish the spec by running `pod trunk push Realm.podspec`
10. Celebrate! :balloon: :tada: :beers: