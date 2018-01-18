If you want to make some changes please read this manual.

# Entry point in Unity3D

1. Assets/WebView.cs
2. Assets/Plugins/Android & Assets/Plugins/iOS

# iOS

1. Go to Assets/Plugins/iOS
2. Open WebView.mm file
3. Modify it as you want

# Android

1. Get Android webview plugin from following link, https://github.com/Wizcorp/WebviewAndroidPlugin
2. Open and modify it
3. Build android project with android studio
- By clicking hammer button on the top menu bar (WebView:app [exportjar])
[[https://github.com/Wizcorp/WebViewForUnity3D/blob/master/MarkdownImages/Image04.png]]

4. Go to project folder > builds > intermediates > bundles > debug
[[https://github.com/Wizcorp/WebViewForUnity3D/blob/master/MarkdownImages/Image05.png]]

5. Find a classes.jar file and place the file into Unity3D > Plugins > Android
[[https://github.com/Wizcorp/WebViewForUnity3D/blob/master/MarkdownImages/Image06.png]]

6. Build apk file with Unity3D
<img src="https://github.com/Wizcorp/WebViewForUnity3D/blob/master/MarkdownImages/Image07.png" height="400" />

7. Test (Use AVD or real android device)