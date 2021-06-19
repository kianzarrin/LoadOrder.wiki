The following instructions can help to bypass paradox launcher and steam popups:

# 1- Add CS to path

- type "environmental variables" in windows search box and open "Edit Environmental Variables"
- in the "User Variables" section edit `Path`
- add the path to your `Cities.exe` and then press OK

![image](https://user-images.githubusercontent.com/26344691/120455523-83982480-c39d-11eb-986b-5e0736afb9a9.png)

# 2- set steam launch options
open steam library -> right click on Cities Skylines -> click properties -> set launch options to (please replace the path above to path you YOUR Cities.exe):
```
"C:\Program Files (x86)\Steam\steamapps\common\Cities_Skylines\Cities.exe" %command%
```
![image](https://user-images.githubusercontent.com/26344691/122636461-118c4300-d0f2-11eb-861d-71a71aef4e04.png)