**OnWP: native iOS app for WordPress - https://patcell.com/**

**Document guide for using OnWP template**

_**Prepare**_
- Update the latest XCode 
- Create App & Bundle Id at AppstoreConnect: https://appstoreconnect.apple.com 
- Extract the downloaded file
- Open OnWP.xcworkspace (_do not open OnWP.xcodeproj_) 

--------
**Following these steps to make your own app**
--------
_**1. Application Settings**_

_**1.1. Change app's Bundle ID**_
- Update your Bundle Id like this
![](https://github.com/Patcell/onwp_ios/blob/master/app_bundle_id.png)

_**1.2. Change theme color**_
- Go to the app > project > Others > GlobalConstant.swift
- Edit this line: _var THEMECOLOR = UIColor().hexStringToUIColor(hex: "1cb2e9")_
- Choose HEX Color

_**2. Edit URL**_
- Go to the app > project > Others > WebserviceManager.swift
- Edit this line: _var BASEURL = "http://datafy.xyz/"_ --> Input your URL

_**3. Hide category**_
- Go to the app > project > Others > GlobalConstant.swift
- Edit this line: _var listCategoryNotShow = ["featured","uncategorized","politics","test1","test2","test3","test4","test5","test6"]_
- Choose category you want to hide

_**4. Config Admob banner**_
- Go to the app > project > Others > GlobalConstant.swift
- Edit this line: _var ADBOTTOMBANNER = "ca-app-pub-2974739507750700/2026082674"_

_**5. Config Admob Native Ads**_
- Go to the app > project > Others > GlobalConstant.swift
- Edit this line: _var ADNATIVE = "ca-app-pub-2974739507750700/3422924822"_
- Edit this line: _var NUMBER_NEWS_SHOW_ADS = 5_ 
- Change number 5 to X: The app will show native ads after every X posts

_**6. Change Navigation Title**_
- Go to the app > project > Others > GlobalConstant.swift
- Edit this line: _var navigationTitle = "OnWP"_

_**7. Enable REST API on your WordPress**_

- If get 404 when browse to http://yoursitename.com/wp-json/wp/v2/posts
- Go to admin, settings, permalinks, choose "Post Name"
- Click "Save Changes"
- Browse to http://yoursitename.com/wp-json/wp/v2/posts

--> success. page displays JSON response

For more info, please check here: https://stackoverflow.com/questions/34670533/wordpress-rest-api-wp-api-404-error

_**8. Setup User for mobile app only**_

**Prepare**
- If you want to protect your site from anonymous, you should disable the WP REST API for visitors not logged into WordPress. Install this plugin for your WordPress: Disable WP REST API
- To allow mobile app using Rest API, install this plugin for your WordPress: Application Passwords
![](https://github.com/Patcell/multi-sync/raw/master/App.png)

--> Go to WordPress Admin Area: Menu > Users > All Users

--> Choose Edit from 1 admin user, scroll at bottom of the page, you will se an area named "Application Passwords"

--> Input "New Application Password Name": ex: ios

--> Click "Add New", save the generated password. It's similar to "r0NW vqP1 H1Ci tB7P 4Z0r vD5U". Be sure to save this in a safe location. You will not be able to retrieve it.

**Config**
- Go to the app > project > Others > GlobalConstant.swift
- Edit this line: _var user = "...."_    --> Replace "...." by your WordPress user's name
- Edit this line: _var pass = "...."_    --> Replace "...." by your generated password

--------
**Everything is OK now. You are ready to earn money!!**
--------
_**9. Config OneSignal**_
- Follow link to create an iOS APNs Certificate https://support.magplus.com/hc/en-us/articles/203808718-iOS-Creating-a-Push-Notification-Certificate​
- Follow this link to configure one-signal in your app https://documentation.onesignal.com/docs/ios-sdk-setup
- You can using this tool to setup automatically: https://onesignal.com/provisionator
- Go to the app > project > Others > GlobalConstant.swift
- Edit this line: _var ONESIGNALAPPID = "62328da5-2f3a-4dc3-8c41-909ab469d635"_

_**9.1 If you already have OneSignal**_
- Update your App Bundle ID as this image: 
![](https://github.com/Patcell/onwp_ios/blob/master/BundleID_OneSignal.png)
- Get file GoogleService-Info.plist from Firebase --> Go to OnWP folder, replace your file

_**10. Send Notifications**_
- Login to One Signal
- Choose your app > Open menu "Messages"
- Choose "NEW PUSH"
- Input Title, Message
- Input LAUNCH URL: xxx://398629   --> Replace "398629" by your Post Id (WordPress). Follow this link to know how to get Post Id: https://kinsta.com/knowledgebase/wordpress-get-post-id/

_**11. Add Icons to use in Left Menu**_
- Open Assets.xcassets in XCode
- Drag & drop icon files from Finder to it

_**12. Choose icons image for menu items**_
- Go to the app > project > Others > GlobalConstant.swift
- Edit this line: _var listIcon = [ModelImage(linkImage: "headphones",name: "Entertainment"), ModelImage(linkImage: "computer",name: "Technology"), ModelImage(linkImage: "running",name: "Sports")]_

Where is
- linkImage: name of image in Assets.xcassets folder
- name: menu name

If you want to use default icon for menu items
- Go to the app > project > Others > GlobalConstant.swift
- Comment out line 43: _var listIcon = [ModelImage(linkImage: "icon_search",name: "Music"), ModelImage(linkImage: "icon_googleplus",name: "Google"), ModelImage(linkImage: "icon_twitter",name: "Mobile")]_
- Remove comment at line 40: _var listIcon = [] as [ModelImage]_

_**13. Change Application Logo**_
- Create a logo: png file with size: 1024x1024
- Go to this link: https://appicon.co/
- Drag logo file and choose options (iPhone, iPad, Android)
- Click to generate and get a zip file AppIcons.zip
- Extract zip file
- Replace folder AppIcon.appiconset: OnWP > Assets.xcassets > AppIcon.appiconset 

_**14. Update Application Logo to Menu**_
- Create a 3 png logo files with size: 512x512, 340x340, 170x170
- Go to folder AppIcon.appiconset: OnWP > Assets.xcassets > Icon > 512_trans.imageset
- Replace these logo

_**15. Update default image for every post**_
- Create a 3 png files with size: 441x225
- Go to folder AppIcon.appiconset: OnWP > Assets.xcassets > Image > default.imageset
- Replace these files

_**16. Update Splash screen**_
- Create a 3 png files with size: 300x300
- Go to folder AppIcon.appiconset: OnWP > Assets.xcassets > Icon > app_ico.imageset
- Replace these files

_Note: Before Run or Build app on XCode, please Clean Build Folder: Go to menu Product > Clean Build Folder_  


--------
**Localize the app**
--------

_**1. Change Settings screen**_
- Search "Settings" in XCode
- Select "Settings" item in Main.storyboard
- Edit text of the items on design Screen
![](https://github.com/Patcell/onwp_ios/blob/master/settings_screen.png)

_**2. Change Home menu text**_
- Open HomeVC.swift
- Edit this line: _self.listCategory.insert(NewsNameData(id:0, name: "Home", parent: 0, isSelect: false, subCat: "", slug: "Home", isHaveSub: false), at: 0)_
            _self.listCategoryParent.insert(NewsNameData(id:0, name: "Home", parent: 0, isSelect: false, subCat: "", slug: "Home", isHaveSub: false), at: 0)_
- Change _name: "Home"_ to _name: "My Text"_ 

_**3. Change Settings menu text**_

**Open HomeVC.swift**
- Edit this line: _self.listCategoryParent.insert(NewsNameData(id:0, name: "Settings", parent: 0, isSelect: false, subCat: "", slug: "Settings", isHaveSub: false), at: self.listCategoryParent.count)_
- Change "Settings" to the text you want 

**Open MenuNewViewController.swift**
- Edit this line: _} else if(listCategotyParent[section].name == "Settings"){_
            _let disController = self.storyboard?.instantiateViewController(withIdentifier:_
- Change "Settings" to the text you want 

**Open MenuNewViewController.swift**
- Edit this line: _} else if(listCategotyParent[section].name == "Test Settings"){_
            _sectionHeader.imgHome.image = UIImage(named: "icon_settings")_
- Change "Settings" to the text you want 

_**4. Change "About Us" screen**_
- Open SettingsVC.swift
- Edit this line: _AboutUsVC.viewTitle = "About Us"_
- Change "About Us" to the text you want

_**5. Change "About Us" URL**_
- Open SettingsVC.swift
- Edit this line: _let url = URL (string: "https://patcell.com/")_
- Change URL as you want
- Note: If you change title "About Us", you need to change this line also: _if viewTitle == "About Us" {_

--------
**Other customizations**
--------

_**1. Completely remove Native Ads**_

You can use 1 of 2 below methods. _**Recommend to using method 1.**_

**Method 1**
- Open GlobalConstant.swift
- Edit this line: _var NUMBER_NEWS_SHOW_ADS = 5"_
- Change the number to 500 like this: _var NUMBER_NEWS_SHOW_ADS = 500"_
 
**Method 2**

_**Open Open NewsVC.swift**_
- Go to function: _func tableView(_ tableView: UITableView, heightForFooterInSection section: Int)_
- Update this line: _return 140_
- Change to this: _return 0.001_ 

_**Open Open NewsVC.swift**_
- Go to function: _func tableView(_ tableView: UITableView, viewForFooterInSection section: Int) -> UIView?_
- Delete all code on this function
- Add this code: _return nil_

_**2. Add URL to Left Menu**_
- Go to the app > project > Others > GlobalConstant.swift
- Edit this line: _var listMenuAdd = [NewsNameData(name: "Google", linkUrl: "http://www.google.com",position: 2), NewsNameData(name: "Youtube", linkUrl: "https://www.youtube.com",position: 4)]_

Where is
- name: menu name
- url: link
- position: menu position on Left Menu

If you don't want to add any url to menu
- Go to the app > project > Others > GlobalConstant.swift
- Comment out line 37: _var listMenuAdd = [NewsNameData(name: "Google", linkUrl: "http://www.google.com",position: 2), NewsNameData(name: "Youtube", linkUrl: "https://www.youtube.com",position: 4)]_
- Remove comment at line 34: _var listMenuAdd = [] as [NewsNameData]_

_**3. Force RLT, no need changing device language**_
- Go to the app > project > Others > GlobalConstant.swift
- Edit this line: _var FORCE_RTL = false_
- Change from "false" to "true"

--------
**Next Release**
--------

_**1. Show WebView in App**_
- Go to the app > project > Others > GlobalConstant.swift
- Edit this line: _var isShowWebViewInApp = false_
