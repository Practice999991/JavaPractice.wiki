Practice Making Packages and Classes
11/18/22 Research Friday Morning
---
- Made the repository, "TrackingPractice," because the repository should be tracking all the changes in Practice
- Made folders arbitContainer, docuContainer, and commandContainer. They're not in order of importance
>         - arbitContainer should hold code, arbitrarily separated into files as necessary for organization, that will be called elsewhere
>         - docuContainer should hold stuff like the readme
>         - commandContainer should hold everything calling stuff from arbitContainer, ie if arbitContainer is holding blocks of instructions, commandContainer is using the instructions

- arbitContainer has 2 files, arbitCode and arbitCode2, just put them in there to type in but didn't end up using arbitCode2
- created a package "arbitContainer" with class "addends" with variables "first" and "second," when run it should print first + second
       
![image](https://user-images.githubusercontent.com/115193012/202748383-e8373322-73f7-4f24-9547-5a9106fa937d.png)
0. Save file- save as .java, by default it will try to save as .txt
1. "Compiling the file" - note it says "...\TrackingPractice\arbitContainer> ...," arbitContainer is the correct location in this case, but when you open the terminal it may not be open to the right spot, & you may have to navigate there. I believe arbitContainer is the correct location because that's where I saved arbitCode.java in step 0
2. "Compiling the package" 
3. Calling it. arbitContainer is the package, addends is the class.
4. Output- 3+4