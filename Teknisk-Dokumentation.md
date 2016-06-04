Spelet är uppbyggt utav två olika scener, en för startmenyn och en för själva spelet, den som sköter spelet heter "_mainscene_". De flesta script är självförklarande då deras namn matchar vad de gör. Gamemanager sköter att höja score, generera bräde med mera.

Det finns totalt fyra stora namespaces för att separera de olika delarna , allt som har med UI:t att göra använder sig utan _UIText_ , allt som har med fiender att göra använder _Enemy_ , spelaren använder sig utav _Player_ och Boardmanager använder sig utav _Board_ , utöver dessa finns några mindre namespaces, bland annat _GameSetup_ som används av GameManager.
_UnityStandardAssets.CrossPlatformInput_ Används av Joystick.

All kod är C#, inga utomstående program och ramverk ska behövas installeras utan Unity ska vara tillräckligt.
När man skapar .apk filer för att testa spelet på en android enhet rekommenderar jag att följa denna guiden [Unity guide till Android](http://docs.unity3d.com/Manual/android-GettingStarted.html)

Guide hur man laddar upp .apk till gooogle play https://support.google.com/googleplay/android-developer/answer/113469?hl=en

Obs: en engångskostnad på c.a 200SEK tillkommer första gången för att låta ditt google konto ladda upp appar på playstore