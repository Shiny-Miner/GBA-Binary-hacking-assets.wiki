# basically this is gonna be an visual + text tutorial very much helpful!
You know right, all of graphical injections i port from decomps are based on this, https://github.com/Acimut/Pokemon-GBA-hack-template
this is what we call acimut's code insertion template. To compile these type of codes we need GNU make,armips, devkitarm and pret-preproc and gbagfx.
## Let's start
### Pre-requisties:
- Winrar
#### Step 1: 
- Download this folder : https://www.mediafire.com/file/ms8k8rbbuugej5w/Tools+install+pack.rar/file
- unzip/extract it using winrar
This is how it looks from inside
![image](https://github.com/user-attachments/assets/33919797-3b52-4f83-aac4-c13fa3f84528)

#### Step 2: Now we install the VC_redist.x86.exe
- This is how the screen pops
![image](https://github.com/user-attachments/assets/27b7467e-a3f9-46db-bf81-c3b0dc112bb9)
- Agree and click install and it will take 5 minutes to install.
- After its installed move to step 3.
#### Step 3: Now we install make-3.81.exe, this is what is called GNU make or makefile.
- this is how the screen pops
![image](https://github.com/user-attachments/assets/154560db-060e-4fb1-b5c0-a3792c1a1eb9)
- Click next
![image](https://github.com/user-attachments/assets/a456a847-e206-4ce5-8673-d3daca4e86a4)
- Accept and next again.
![image](https://github.com/user-attachments/assets/66153970-53a3-4b50-b6e7-0aeda12e16a9)
- Remember the path where it is being stored or save that address somewhere ( we need it in end, by default its C\Program files (x86)\GNU) and click next again1
- Let the binaries and documentation be selectd and click next.
![image](https://github.com/user-attachments/assets/55620d86-9278-4fc2-8cb7-015495544b3c)
- Let the "don't create start menu folder" be ticked and click next
![image](https://github.com/user-attachments/assets/e374cf15-d08e-41a1-adb8-5379bc36569e)
- Leave this one as it is and click next
![image](https://github.com/user-attachments/assets/1e2cdd7c-200f-4605-8ef3-830c22f587ed)
- Now we finally get the install page, just click install and let it finish. Close it after it finishes.
![image](https://github.com/user-attachments/assets/e8e9d8b5-8900-4181-b86d-b5b6b28005c4)
- now it will get installed and move to step 4.
#### Step 4: Install the devkitProUpdater-3.0.3.exe (Its our devkitpro + devkitarm)
- This is how the screen pops
![image](https://github.com/user-attachments/assets/addd5596-1cd9-4d5e-98b6-81fb3d87eee3)
- Click next
- Select "Keep downloaded files" and click next
![image](https://github.com/user-attachments/assets/0a3e9198-8610-450b-9e79-ac2e34c6feb1)
- Unselect everything else and just let the GBA development be selected here and click next again.
![image](https://github.com/user-attachments/assets/a0075710-7b78-4f51-9b58-a3f2236af90b)
- Let the installation process be complete. Its a very time taking one. Be patient and wait until it finishes (takes about 1 GB xD)
![image](https://github.com/user-attachments/assets/85f186ca-97d6-421b-b4f9-ab154323ba81)
Click next and we're done just click finish and move to step 5.
#### Step 5: Copy paste the "armips" named folder to local disk C.
- copy the armips folder
![image](https://github.com/user-attachments/assets/1c06f4c5-3515-4c3d-b939-a40dd498f6f8)
- goto local disk C and paste it
![image](https://github.com/user-attachments/assets/7dd5d997-9fc9-43df-93ce-64095c989344)
- move to step 6.
#### Step 6: This is very crutial step, we're going to give path variables to the system so that these tools are executable by cmd.exe or powershell.
- Go to this pc
![image](https://github.com/user-attachments/assets/a44908d9-b565-43bf-97fe-83695168c2d5)
- Right click and select properties
![image](https://github.com/user-attachments/assets/ca81f69f-90d5-4129-9b9b-f24207dd70fb)
- Go to advanced system settings
![image](https://github.com/user-attachments/assets/63bce88c-ab9e-4e90-add2-63b89e2535ba)
- Click enviroment variables
![image](https://github.com/user-attachments/assets/d61bdf98-3d91-4e03-921b-87d615e30be8)
- Under system variables scroll a bit down and select PATH
![image](https://github.com/user-attachments/assets/df062056-1314-4bdf-b97d-fe8e7d430983)
- Click edit
![image](https://github.com/user-attachments/assets/a60055c3-309e-4bd0-9624-2631fcc4347d)
![image](https://github.com/user-attachments/assets/595a1a29-41fb-4ae5-9576-cf14e778fddc)
- Now we start adding our variables one by one (giving Path to our tool's bin folder)
- Click new and start adding, our first tool is GNU make
![Untitled](https://github.com/user-attachments/assets/2499d445-d67b-40fb-abcf-d4952ffd1329)
- Write the path that i said to keep safe somewhere mine is : 
##### C:\Program Files (x86)\Gnu\bin  
- copy paste this one if its same (remember we give path to the bin folder as it contains our needed part)
- do same, click new and add path 
##### C:\armips
- no need to add \bin here as there is no folder like that
- lastly we give path for devkitarm so click new and paste the path where you devitarm's bin folder is, probably it is:
##### C:\Users\admn\Downloads\Ray\devkitPro\devkitARM\bin
- by default, so you can try pasting it.
- Here are mine
![image](https://github.com/user-attachments/assets/4669c3b2-1052-4931-932e-84a5847039d7)
- now we click Ok, ok to the two boxes and restart our pc, it is important.
- Now move to step 7 which is our testing step.
#### Step 7: Testing the tools after restart
- Let's download any C injction, for testing i download my Main Menu HGSS one
link : https://github.com/Shiny-Miner/C-injections-FR/tree/Main-Menu-HGSS
- we download it like this (just click th download zip)
![image](https://github.com/user-attachments/assets/18e6d384-e2ad-4b3c-9b70-e4cf386a87fe)
- Now extract the folder and put a rom named BPRE0.gba in it.
![image](https://github.com/user-attachments/assets/4ae900a7-6979-4e76-af13-12a019700d8e)
- Now press shift and right click at the same time to see a menu like this
![image](https://github.com/user-attachments/assets/71bb7bdf-352f-400b-82cb-6aff15c9403d)
- Click 'open powershell window here' and this opens up
![image](https://github.com/user-attachments/assets/f5649b8d-4f47-4ca2-ba1c-a820885676ab)
- First we check if our tools are there working/path given correctly or not
- write "gbagfx" in the powershell window and the output should be this:
![image](https://github.com/user-attachments/assets/d9082d08-91bd-4e3c-90f9-892af865bfda)
- if the output is this then your gbagfx is working fine and if this is not the output (somelthing like "The term 'gbagx' is not recognized as the name of a cmdlet, function, script file, or operable program. Check
the spelling of the name, or if a path was included, verify that the path is correct and try again.
At line:1 char:1") then you need to retry step 5 or contact me on discord.
- now wriite "preproc" and the output should be this
![image](https://github.com/user-attachments/assets/bfe241a7-932f-4c1e-b907-247cb72b6dba)
- do same as above if the output is an error
- use armips and the output should be this
![image](https://github.com/user-attachments/assets/be83947f-c15e-44d9-b2dc-8a1a7ffedb70)
- do same as above mentioned if this not works
- now we finally type "make" and click enter (if this command does not work then your GNU make path is different)
### NOTE : Everytime you need you compile injections after this tutorial you'll need to follow the open powershell step , put a BPRE0.gba step and write "make" only 
![image](https://github.com/user-attachments/assets/f87b6ff4-17e5-4ece-ae7c-d3b17319fa4f)
- Yay our injection compiled. Let's test it (wee open the test.gba in build folder to test it)
![image](https://github.com/user-attachments/assets/4445fe1e-b720-4166-a06f-e8dce6872d3f)
- So this is it.
# Everytime you need to compile these type of C injections, You need to open th powershell window using shift and right click, put a BPRE0.gba and just type make and then enter. That's it. Thanks to anybody who followed this tutorial. For help refer me on discord.

#### 8. Fix if you get some error (-definelabel missing) like this :

![image](https://github.com/user-attachments/assets/cc99accc-e010-4a78-a8a8-669fb5482c05)

Probably to fix this you need to add armips.exe as a variable under system variables.
We open the eviroment variable like how the last time we opened, then under system we add the following path clicking new in it (not in Path variable this time)
- Name it ARMIPS
- In value add this: (Or wherever your armips is, if you're following this tutorial then this path is correct)
```C:\armips\armips.exe```
Click ok!

This is how it looks:

![image](https://github.com/user-attachments/assets/7d7e0d95-5576-41c0-ae1d-e985c34ba849)

Just that it, now click ok and try compiling the code. If it still didn't compile then restarting the pc will compile it!!
Thanks another time! 


