# Installation
The first thing you’ll need is to have Unity installed. You will need version [2022.3.1](https://unity.com/releases/editor/archive) to be able to test in your sandbox space. 

- If you don’t yet have the Unity Hub installed, you will need to install it first (download [here](https://unity.com/download)). 
- Once you have Unity Hub, you can install Unity 2022.3.1 
    - Go to [this page](https://unity.com/releases/editor/archive) (tab “Unity 2022.X”)
    - Click the **“Unity Hub”** button next to 2022.3.1

Then Git must be installed on your computer. Go to https://git-scm.com/ and download the latest release for the correct platform.

![image](https://github.com/AnotheRealitySrl/Reflectis-SDK-CreatorKit/assets/11877743/8b906d54-9b95-4e8f-90e4-42ff965df58a)

_Note:_ Git must be downloaded while Unity and Unity Hub are **CLOSED** or the Unity system won’t read the new installed application. 
This application **MUST** be present in your PC for the SDK-creator’s kit package to work, or the package manager won’t be able to read the packages from the correct Github’s repositories.

# Starting a New Project
## Download the SDK 
1. Create a **new Unity project** with the **3D (URP) Template**
2. On the open Unity project, go to: Edit → Project Settings → Player → Settings for Windows → Other Settings → Configuration → API compatibility level → .NET Framework
3. Download DOTween (http://dotween.demigiant.com/download.php)

![image](https://github.com/AnotheRealitySrl/Reflectis-SDK-CreatorKit/assets/11877743/460cfb82-d55e-4315-9c70-bd353f8e29d6)

4. Add the non-zipped **DOTween folder** into the Unity project

![image](https://github.com/AnotheRealitySrl/Reflectis-SDK-CreatorKit/assets/11877743/bf9f13a2-02d5-48d8-95dd-2c13969073b2)

5. Click on “**Open DOTween utility Panel**” from the panel that appears automatically or follow the path: Tools → Demigiant → DOTween utility Panel

![image](https://github.com/AnotheRealitySrl/Reflectis-SDK-CreatorKit/assets/11877743/e4f3e1ee-d0ec-4706-a46b-356a3f65c982)
![image](https://github.com/AnotheRealitySrl/Reflectis-SDK-CreatorKit/assets/11877743/96d80c4a-dfcc-4e30-a6d4-283cdbba592f)

6. Click on “**Setup DOTween**”

![image](https://github.com/AnotheRealitySrl/Reflectis-SDK-CreatorKit/assets/11877743/aff02331-8c9c-4d45-8a92-5d025623cc6e)

7. Click on “**Apply**” once it has finished installing the packages automatically

![image](https://github.com/AnotheRealitySrl/Reflectis-SDK-CreatorKit/assets/11877743/8c1bf6e5-42b6-443a-af66-169c972ed04d)

8. Click on “**Create ASMDF**” and confirm the creation of the DOTween Modules

![image](https://github.com/AnotheRealitySrl/Reflectis-SDK-CreatorKit/assets/11877743/9e7b92cd-55f3-4b91-b304-0a2c34d4c7f3)

9. Import the packages from these links into the scene using the package manager, selecting the "**Add package from git URL**" option:
- [https://github.com/AnotheRealitySrl/Reflectis-SDK.git#develop](https://github.com/AnotheRealitySrl/Reflectis-SDK.git#feature/flow-refactor)
- https://github.com/AnotheRealitySrl/Reflectis-SDK-CreatorKit.git#develop.

![image](https://github.com/AnotheRealitySrl/Reflectis-SDK-CreatorKit/assets/11877743/441888d6-a4f7-4c1e-aa94-f62945c075b7)

Now the project has all the necessary packages to start using the** Reflectis SDK**. 
**Import 3D elements **into the scene and **give them new logic**!

