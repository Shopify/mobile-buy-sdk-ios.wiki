* update version numbers in project (`VERSION_NUMBER` - use semantic versioning)
	- Info.plist —> Bundle versions string, short
	- `CURRENT_PROJECT_VERSION`

* go over repo's `README.md` and make changes if new version changed anything
	- Also check for broken links

* update `CHANGELOG.md` to reflect changes made to the new version of the SDK
	- `#VERSION_NUMBER (RELEASE_DATE)`
	- Features, Bug Fixes, Refactor, Tasks, Build Settings
		- one line description of each PR that went into the version as well as the PR number

* verify CocoaPods and Carthage work
	- CocoaPods
		-  Testing
			- it's best to test if the pod can be added successfully to an Xcode project
				-  create a new Xcode project which contains a Podfile
					- `pod init` if your project doesn't have a Podfile
					- `pod 'Mobile-Buy-SDK', :git => 'https://github.com/Shopify/mobile-buy-sdk-ios.git', :branch => 'release/VERSION_NUMBER'`
				- run `pod install` or `pod update`
	- Carthage
		-  Testing

			- add `github "Shopify/mobile-buy-sdk-ios" "release/VERSION_NUMBER"` to your Cartfile
				- if your project doesn't have a Cartfile
					- `touch Cartfile`
					- `open -a Xcode Cartfile`
			- run `carthage update` 

* make sure all tests are running locally

* verify that all sample apps work

* Create a release branch (`RELEASE_BRANCH`)
	- (follow naming convention: `release/VERSION_NUMBER`)

* Create a pull request (`master` <— `RELEASE_BRANCH`)
	- Title: “Mobile Buy SDK Version `VERSION_NUMBER` Release”
	- Description
		- Shopify Mobile Buy SDK banner image
		- Motivation behind SDK update
		- List most significant external changes
			- List changes to APIs
		- List internal changes
		- How to configure the new version of the SDK (if setup has changed)
		- Reference `CHANGELOG.md`
		- Tag relevant people

* Review SDK Documentation on Shopify's Help Center (https://help.shopify.com/api/sdks/mobile-buy-sdk/ios)
 	- Might need to make changes to the documentation repo to reflect changes made in the new version of the SDK

* Create a pull request (`develop` <— `RELEASE_BRANCH`)
	- Title: “Shopify Mobile Buy SDK Version `VERSION_NUMBER` Release to Develop”
	- Description
		- Shopify Mobile Buy SDK banner image
		- Tag relevant people

(Reference for releases: http://nvie.com/posts/a-successful-git-branching-model/)

####  * Merge PR before continuing * 

- Create a SDK release on Github
	- Repo —> Releases
		- Draft a new release
		- Create new tag with `VERSION_NUMBER`
			- Use Terminal, SourceTree or any git client of your choice to create a tag
		- Set target to version RELEASE_BRANCH
		- Release Title: `VERSION_NUMBER`
		- Description: quick summary of CHANGELOG (same as PR)
		- Publishing the release will automatically generate `zip` and `tar.gz` files

- push update to CocoaPods
####  * you will need to be set up with Trunk in order to update the SDK pod * 
	- Release
		- `edit Mobile-Buy-SDK.podspec`
			-	set the new version to `VERSION_NUMBER`
			-	set the new tag to `VERSION_NUMBER`
		-	run `pod lib lint` to to test the syntax of the .podspec file
		-	`git add -A && git commit -m "Release VERSION_NUMBER."`
		-	`pod trunk push Mobile-Buy-SDK.podspec`