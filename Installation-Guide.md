
## CocoaPods

Use `pod init` command in Terminal to create a file named "Podfile" if there's no such file in your Xcode project directory. If pod is not installed on your mac, use `sudo gem install cocoapods` command to install it.

Podfile's content is like this, add `pod 'SDEDownloadManager'` to it. Don't use TextEdit to edit Podfile, Xcode is a good choice:

    platform :ios, '8.0'
    use_frameworks!

    target 'App' do
      pod 'SDEDownloadManager'
      pod 'AFNetworking', '~> 2.6'
      pod 'ORStackView', '~> 3.0'
      pod 'SwiftyJSON', '~> 2.3'
    end
    
Then, run the following command:
 
    $ pod install
    
The latest `SDEDownloadManager` will be integrated into your project.
Then, open "App.xcworkspace" instead of "App.xcodeproj" when building your project.
    
If there are other branches in the future, here is the syntax to specify branch, it will download latest commit in that branch:
 
    pod 'SDEDownloadManager', :git => 'https://github.com/seedante/SDEDownloadManager.git', :branch => 'BranchName'

Maybe you want to specify library version, here is the syntax to specify version with tag:

    pod 'SDEDownloadManager', '0.9.0'

pod also support to specify library version with commit id. More details about specifying library version in pod: [Specifying pod versions](https://guides.cocoapods.org/using/the-podfile.html#specifying-pod-versions). 

Maybe you want to specify library version by combining branch with, one of tag or commit, that's meaningless. If you do it, pod always download latest commit in that branch, tag or commit is ignored. Just specify one of branch, tag and commit.

## Carthage

CocoaPods does everything for you but it changes project structure, try Carthage if you don't want that. Carthage just fetch binary framework file for you, and leave you to integrate the framework file into your project.

### Step 0

If carthage is not installed in your mac, you could use [Homebrew](https://brew.sh) to install it:

    $ brew install carthage
    
If Homebrew isn't installed on your mac neither, you could download and run the latest installer file of [Carthage](https://github.com/Carthage/Carthage/releases).

### Step 1

Create a file named "Cartfile" in your Xcode project directory and add the following content:

    github "seedante/SDEDownloadManager"
    
Then, run the following command in Terminal to build the latest SDEDownloadManager framework:

    $ carthage update

If there are other branches in the future, here is syntax to specify branch, it will download the latest commit in the branch:

    github "seedante/SDEDownloadManager" "BranchName"
    
Maybe you want to specify library version, here is the syntax to specify version with tag:

    github "seedante/SDEDownloadManager" == 0.9.0
    
Guide to specify library version with tag in Carthage: [Version requirement](https://github.com/Carthage/Carthage/blob/master/Documentation/Artifacts.md#version-requirement). 

Although it's not mentioned in the document, Carthage also support to specify library version with commit id like this:

    github "seedante/SDEDownloadManager" "5b0d194" 

Like pod, just use one of branch, tag, and commit.

### Step 2

The bulided framework file is in "Carthage/Build" folder in your project directory now, then integrate it into your project manually:

Find your application target's "Build Phases" tab, click "+" icon and choose "New Run Script Phase". Create a Run Script with the following content:
       
    /usr/local/bin/carthage copy-frameworks

Add the path to the framework under "Input Files":

    $(SRCROOT)/Carthage/Build/iOS/SDEDownloadManager.framework
    
The following is optional: add the path to the framework under "Output Files", which is to optimize build process:

    $(BUILT_PRODUCTS_DIR)/$(FRAMEWORKS_FOLDER_PATH)/SDEDownloadManager.framework
 
## Manual Install

CocoaPods or Carthage have many advantages, but, anyway, you just want to add this framework manually. A regular way is adding SDEDownloadManager as embedded framework. 

What you need to do is getting the same name folder "SDEDownloadManager" in the [repo](https://github.com/seedante/SDEDownloadManager) and adding the folder to your project. Download the whole repo and add the folder to your project, or add the repo as a submodule(this way can't choose branch) in your project by git:

    $ git submodule add https://github.com/seedante/SDEDownloadManager.git 

In the file navigator of your project, add "SDEDownloadManager.xcodeproj" in "SDEDownloadManager" folder just like usual file.

In TARGETS-General Tab, find "Embedded Binaries", click "+" button, then choose "SDEDownloadManager.framework" file(there are two, any one) to add. 

Done.

What in the "SDEDownloadManager" folder is a working standalone framework created by Xcode. How to create such a framework, I recommend [Creating and Distributing iOS Frameworks](https://www.raywenderlich.com/126365/ios-frameworks-tutorial).

## Next

After installation, import the framework into files which you want to use it.

    // In Swift file
    import SDEDownloadManager
    // In Objective-C file
    @import SDEDownloadManager;

Where to go then? [Cheat Sheet](https://github.com/seedante/SDEDownloadManager/wiki/Cheat-Sheet) or [API Reference](https://seedante.github.io/SDEDownloadManager/).