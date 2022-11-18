Practice Making Packages and Classes
11/18/22 Research Friday Morning
---

File names and purposes:
1. Made the repository, "TrackingPractice," because the repository should be tracking all the changes in Practice
2. Made folders arbitContainer, docuContainer, and commandContainer. They're not in order of importance
2. a. arbitContainer should hold code, arbitrarily separated into files as necessary for organization, that will be called elsewhere
2. b. docuContainer should hold stuff like the readme
2. c. commandContainer should hold everything calling stuff from arbitContainer, ie if arbitContainer is holding blocks of instructions, commandContainer is using the instructions

Items created:
1.  arbitContainer has 2 files, arbitCode and arbitCode2, just put them in there to type in but didn't end up using arbitCode2
2.  created a package "arbitContainer" with class "addends" with variables "first" and "second," when run it should print first + second


How to use the package created:
![image](https://user-images.githubusercontent.com/115193012/202748383-e8373322-73f7-4f24-9547-5a9106fa937d.png)
0. Save file- save as .java, by default it will try to save as .txt
1. "Compiling the file" - note it says "...\TrackingPractice\arbitContainer> ...," arbitContainer is the correct location in this case, but when you open the terminal it may not be open to the right spot, & you may have to navigate there. I believe arbitContainer is the correct location because that's where I saved arbitCode.java in step 0
2. "Compiling the package" 
3. Calling it. arbitContainer is the package, addends is the class.
4. Output- 3+4

Commit error:
1. Couldn't use package in commandCode, assumed it was because the changes in arbitCode weren't committed.
2. Went to commit arbitCode, ran into error saying I needed to add my username and email to git
3. Email used: gideonbauer999@gmail.com, Username used: gBau99
4. Committed, didn't have time to retry package

Sources:
Using packages
https://www.w3schools.com/java/java_packages.asp#:~:text=A%20package%20in%20Java%20is,write%20a%20better%20maintainable%20code.

Fixing Git error:
https://www.theserverside.com/blog/Coffee-Talk-Java-News-Stories-and-Opinions/How-set-git-config-username-and-email-fields-in-global-and-local-configuration-files