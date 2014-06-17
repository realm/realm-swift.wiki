* CocoaPods now has [authentication](http://guides.cocoapods.org/making/getting-setup-with-trunk)
* If you would like access, register on CocoaPods trunk and send @jpsim an email requesting access
* Existing CocoaPods specs versions can no longer be overwritten. A new spec with new version must be pushed. So we must limit modifications to new releases.
* Please edit the podspec [here](http://github.com/realm/realm-objc), its latest version will be used every time there is a new release
* Build `realm-ios-#{version}.zip`
* Upload `realm-ios-#{version}.zip` to `static.realm.io/downloads/ios/`
* Update `static.realm.io/downloads/ios/latest` to redirect to the new zip
* Build and push the docs to `static.realm.io`
* Publish the spec by running `pod trunk push Realm.podspec`
* Celebrate!