# How to build a plugin for iOS

1. Build iOS with Unity3D

[[https://github.com/Wizcorp/WebViewForUnity3D/blob/master/MarkdownImages/Image01.png|alt=octocat]]

2. When build process have been done then open xcodeproject which you just built

3. Go to General tab and change Signing category
- You need a Apple develop ID & password

[[https://github.com/Wizcorp/WebViewForUnity3D/blob/master/MarkdownImages/Image02.png|alt=octocat]]

4. Add Webkit.framework in the general tab

[[https://github.com/Wizcorp/WebViewForUnity3D/blob/master/MarkdownImages/Image03.png|alt=octocat]]

5. Build Project & Test with a iOS device
- Press play button on the top menu bar

# How to build a plugin for Android

To make it run in Unity3D with Java code needs compiled .jar or .arr file.

1. Get Android webview plugin from gitlab (https://gitlab.wizcorp.net/kjmin/webviewAndroidPlugin)
2. Build android project with android studio
- By clicking hammer button on the top menu bar (WebView:app [exportjar])
[[https://github.com/Wizcorp/WebViewForUnity3D/blob/master/MarkdownImages/Image04.png|alt=octocat]]

3. Go to project folder > builds > intermediates > bundles > debug
[[https://github.com/Wizcorp/WebViewForUnity3D/blob/master/MarkdownImages/Image05.png|alt=octocat]]

4. Find a classes.jar file and place the file into Unity3D > Plugins > Android
[[https://github.com/Wizcorp/WebViewForUnity3D/blob/master/MarkdownImages/Image06.png|alt=octocat]]

5. Build apk file with Unity3D

[[https://github.com/Wizcorp/WebViewForUnity3D/blob/master/MarkdownImages/Image07.png|alt=octocat]]

6. Test (Use AVD or real android device)