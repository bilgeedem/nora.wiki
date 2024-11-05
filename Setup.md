# Best Practices
* [Building with Meta Quest 3](https://developers.meta.com/horizon/blog/start-developing-Meta-Quest-3-tips-performance-mixed-reality/)

# Getting Unity ready
1.  Create Unity ID
2.  Unlock **Unity Student** 
3.  Download Unity 
4.  Activate your license key
5.  Install Editor Version  [2022.3.50f1 LTS/Long Time Support]

# GIT - LFS
"Git LFS, or Git large file storage, is an open source Git extension used to manage large files and binary files in a separate ”LFS store.” Git large file storage keeps Git repositories at a manageable size."
1. Remote zum lokalen Repo hinzufügen:<br>
`git lfs install` <br>
2. .gitatrributes erstellen:<br>
`git lfs track “*.psd”`
3. Alle Dateitypen hinzufügen: [.gitattributes for Unity3D with git-lfs](https://gist.github.com/Srfigie/77b5c15bc5eb61733a74d34d10b3ed87)