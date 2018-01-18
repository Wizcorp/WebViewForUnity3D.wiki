# How to build a plugin for iOS

## Premise

You've opened this project with Unity3D ver. 2017.1 or above.

## Step by Step

1. Set platform as iOS and build

<img src="https://github.com/Wizcorp/WebViewForUnity3D/blob/master/MarkdownImages/Image01.png" height="400"/>

2. Open Xcode project you just built
- Unity3D will automatically open the folder which you just built. Open Xcodeproj file inside of the folder.

3. Go to general tab and change signing category
- You need a Apple develop ID & password
<img src="https://github.com/Wizcorp/WebViewForUnity3D/blob/master/MarkdownImages/Image02.png" height="400"/>

4. Scroll down the page and add Webkit.framework
- This is needed since we are using WKWebView
<img src="https://github.com/Wizcorp/WebViewForUnity3D/blob/master/MarkdownImages/Image03.png" height="400"/>

5. Build Project & Test with a iOS device
- Press play button on the top menu bar

# How to build a plugin for Android

1. Set platform as Android and build.
2. Test with your device