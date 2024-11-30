# Best Practices
* [Building with Meta Quest 3](https://developers.meta.com/horizon/blog/start-developing-Meta-Quest-3-tips-performance-mixed-reality/)

# Getting Unity ready
1.  Create Unity ID
2.  Unlock **Unity Student** 
3.  Download Unity 
4.  Activate your license key
5.  Install Editor Version  **[2022.3.50f1 LTS/Long Time Support]**
# Restliches Setup
1. [Before You Begin](https://developers.meta.com/horizon/documentation/unity/unity-before-you-begin)

> 1.1 Meta Developer Account Erstellen [Facebook account nötig] <br>
> 1.2 Meta Horizon App installieren [IOS/Android]<br>
> 1.3 Unity Hub öffnen → Auf das Einstellung Symbol von Editor Version drauf → **Add modules:** Install Android Build Support, OpenJDK, 
and Android SDK & NDK Tools.<br>
> 1.4 Create Project<br>

2. [Meta XR-Pakete importieren](https://developers.meta.com/horizon/documentation/unity/unity-package-manager)
> 2.1  Herunterladen und importieren der Packages von dem Unity Asset Store: [meta-xr-all-in-one-sdk](https://assetstore.unity.com/packages/tools/integration/meta-xr-all-in-one-sdk-269657) ; <br> folge den Schritten hier: [Pakete aus dem Unity Asset Store herunterladen und importieren](https://developers.meta.com/horizon/documentation/unity/unity-package-manager#download-and-import-packages-from-the-unity-asset-store)

3. [Set Up Unity For XR Development](https://developers.meta.com/horizon/documentation/unity/unity-project-setup)
> 3.1 Wichtiger Schritt 1: [Configure project with the Project Setup Tool ](https://developers.meta.com/horizon/documentation/unity/unity-project-setup#configure-project-with-the-project-setup-tool) <br>
> 3.2 Wichtiger Schritt 2: [Install the Oculus XR Plugin ](https://developers.meta.com/horizon/documentation/unity/unity-project-setup#install-the-oculus-xr-plugin)<br>
> 3.3 Wichtiger Schritt 3:[ Set target platform ](https://developers.meta.com/horizon/documentation/unity/unity-project-setup#set-target-platform) <br>
> * **HINWEIS** ZU 'SET TARGET PLATFORM': "Wähle Development Build (Entwicklungs-Build) aus, um die App zu testen und zu debuggen. _**Wenn du bereit für den abschließenden Build bist, leere den Abschnitt, da er sich auf die App-Leistung auswirken könnte**_." ' <br>

> 3.4 Weitere Settings anpassbar, aber erstmal nicht nötig  


4. [Set Up Your Device](https://developers.meta.com/horizon/documentation/unity/unity-env-device-setup)
5. [Set Up Meta Quest Developer Hub](https://developers.meta.com/horizon/documentation/unity/unity-quickstart-mqdh)
> "Der Meta Quest Developer Hub (MQDH) ist ein Desktop-Begleittool, das die App-Entwicklung für Meta Quest-Headsets optimiert."


# GIT - LFS
"Git LFS, or Git large file storage, is an open source Git extension used to manage large files and binary files in a separate ”LFS store.” Git large file storage keeps Git repositories at a manageable size."
1. Remote zum lokalen Repo hinzufügen:<br>
`git lfs install` <br>
2. .gitatrributes erstellen:<br>
`git lfs track “*.psd”`
3. Alle Dateitypen hinzufügen: [.gitattributes for Unity3D with git-lfs](https://gist.github.com/Srfigie/77b5c15bc5eb61733a74d34d10b3ed87)

# Learn how to use MetaXR Package:
* [How to Interact in XR - Meta Interaction SDK Part 1](https://www.youtube.com/watch?v=4kGD8q5kEx8&t=1s)
* [How to Interact in XR - Meta Interaction SDK Part 2](https://www.youtube.com/watch?v=OaPQPY_wuzk)

### How To Import Sample Scenes: 
* Select one of the sub packages, such as Meta XR Interaction SDK. 
* Go to Samlpes 
* Import the Samples
![image](https://github.com/user-attachments/assets/6bbea77b-b757-4676-8bce-a1a40d54cd64)


