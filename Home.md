# Welcome to the XSession wiki!

***
***

# **Plugin installation**

> First, install the **``XSession``** plugin for your Unreal Engine version. You can download it in the **``Epic Games Launcher``**. If you downloaded the plugin from another source, place it in the **``Plugins``** folder inside your project. The path will look like this: **``YourProject/Plugins/XSession``**.

> Open your project and enable the **``XSession``** plugin. After enabling, **``Unreal Engine``** must be restarted!

> > <img width="436" height="387" alt="image" src="https://github.com/user-attachments/assets/661a6ceb-4eee-42fb-9ab9-4e4f15698c46" />

> > <img width="921" height="311" alt="image" src="https://github.com/user-attachments/assets/238bb4a8-ca6a-4467-9cbe-8c40500b3e5b" />

***
***

# **Create Session**

> To create a session, call the XSessionCreate function.

> > <img width="430" height="736" alt="image" src="https://github.com/user-attachments/assets/c2643621-5b05-416c-883d-1053669ab5a3" />

***

> You can add various attributes (settings) for your session.

> > <img width="908" height="701" alt="image" src="https://github.com/user-attachments/assets/1c860c08-5d95-4eb0-bc8b-3f0626bf675f" />

***

> You can disable **``bAutoStart``** in the **``XSessionCreate``** function, and then if the session was created successfully, manually decide whether to start the session or end it using the **``XSessionStart``** or **``XSessionEnd``** functions.

> > <img width="827" height="375" alt="image" src="https://github.com/user-attachments/assets/787c69c6-eb61-4b89-b5dc-91e3a2e058ad" />

***
***


# **Find Session**

> You can find sessions using the XSessionFind function.

> > <img width="339" height="499" alt="image" src="https://github.com/user-attachments/assets/3e3b6395-ddf4-472f-aa0e-72b7d2282547" />

***

> You can add search conditions based on the attributes that are set during XSessionCreate.

> > <img width="887" height="624" alt="image" src="https://github.com/user-attachments/assets/7fcb3975-e9a8-4833-9e1e-91d7f51c1d74" />

***

> Several sorting functions.

> > <img width="725" height="566" alt="image" src="https://github.com/user-attachments/assets/6204c693-6bab-4f7c-9406-86556bf835d9" />

***

> Functions for parsing the results.

> > <img width="601" height="789" alt="image" src="https://github.com/user-attachments/assets/ee7a06f2-1c5f-46ac-8a03-45dc98ac46f7" />

***

> Functions for filtering the results.

> > <img width="607" height="770" alt="image" src="https://github.com/user-attachments/assets/77492cea-1664-4fca-8c96-37b5b31cd090" />

***

> Functions for finding attributes.

> > <img width="832" height="732" alt="image" src="https://github.com/user-attachments/assets/ef330e51-bc06-4bdd-8b5d-6aff20da73a1" />

***

> You can cancel the session search using the **``XSessionCancelFind``** function.

> > <img width="269" height="205" alt="image" src="https://github.com/user-attachments/assets/463df5c0-2ff9-4845-b2ba-5f8a58c95f47" />

***

> You can also find a session by a specific **``Id``** using the **``FindSessionById``** function. For example, if you are using Steam, this will be the player's SteamId.

> > <img width="797" height="561" alt="image" src="https://github.com/user-attachments/assets/d8d5439e-d297-4d61-bbb2-37d277ac4daf" />


***
***

# **Join Session**

> You can connect to a session using the **``XSessionJoin``** function. You can pass an **``Option``** that will be available in the **``GameMode``** during connection. This is usually done using **``?``**, for example **``?SkinID=100?Name=DEXIED``**

> > <img width="288" height="229" alt="image" src="https://github.com/user-attachments/assets/2c725503-e170-4125-a427-911ebc0f4feb" />

***
***

# **Destroy Session**

> You can destroy a session using **``XSessionDestroy``**.

> > <img width="210" height="163" alt="image" src="https://github.com/user-attachments/assets/bc5543e5-9004-40f4-a3ae-45096bd46aae" />

***
***

# Other

> You can find many other functions by searching for XSession in the Blueprint graph.

> > <img width="411" height="410" alt="image" src="https://github.com/user-attachments/assets/ffbc22ff-e89c-407b-bb91-9cf370d4eca3" />


