* README
    * Combine & Rewrite the two README files
    * README should include instructions to generate the docs
* Release notes
    * release_notes.md should be renamed to CHANGELOG.md
    * remove template part in the beginning of the file
* move from Makefile instructions to xcodebuild commands (keep build.sh though)
* move src/objc/* to Realm/, delete src/
* Tests
    * move all tests to RealmTests/
    * test should run from xcodebuild or xctool
* use one top-level .gitignore
* Add (cocoapod) Podspec to repo at the root (source, will contribute to the CocoaPods’ public Specs repo later)
* Example apps
    * should be under their own directory under examples/
    * their name (folder + XCode project name) should begin with Realm and end in …Example, i.e. RealmStocksExample, RealmPerformanceExample, etc.
    * their classes should not be prefixed (e.g. TableViewController.m)
    * each example should not include its own framework. Each README should include instructions on how to add the framework in 2 ways: manual build AND cocoapod
    * each example app should have a Podfile requiring Realm (from the root directory of the tightdb_objc repo, not from a global URL)
    * example apps should not link to a Realm.Framework
    * move the following external projects under examples/ and update them to the latest API once stable:
        * Stocks (to be rename RealmStocksExample)
        * FiveSquare (to be renamed RealmMapExample)
        * PerformanceTest (under the tightdb-examples repo right now, to be rename RealmPerformenceExample)
    * delete test-iphone/ folder
    * delete tightdb-examples repo (nothing there )
    * rename RLMDemo to RealmTableViewExample.
    * each example should have its own README at the root of its folder
    * there should be no README directly under examples/
    * update CI to run all examples in the examples/ folderJenkins should build each example app separately by adding the .Framework, link it in XCode, and remove the Podfile
* doc/ should be rename to docs/ and include a README explaining only articles are in this folder, and most reference docs are as comments in the code. Remove everything from doc/ except index.md and realm.png (more articles will be added later)