**Planning meeting for 0.3.0 release**

18-10-2017
attendees: 
 - JaroslawWiosna
 - kermit10000000

---

start 17:30

---
It looks like we have kanban :)
What is our `Definition of done` for 0.3.0 release
 - everything from the ... should be done.
 
 
~~Potential~~ features for 0.3.0
 - doxygen comments (!) 
 - #46 and TODOs and FIXME
 - semi-brute-force for two regions and three regions.
 - random search for best capitals for two and three regions.
 - internationalization for:
    - polish
	- sweden
	- german
   ... the code so the "translation collaborators" could finally be a part of the project. impact on project... 
   (two parts: a) adjust the code so the po file could be a part of the legacy code, b) then translators could finally work)
 - help.txt should be dropped from the code.
   - There is a potental collaborator who could help us.
 - What is the closest city that is bigger than the specified one?
 - divide/separate methods to the smaller ones.
   - TBD
 - unittest for every function (if possible)
 - population map in gnuplot as animated gif image
 - #39 - fixed, will be added when better CI will be introduced
 - Github files (code of conduct and so on)
 - calling java methods from c++ code
   - prepare test
 
 Research task:
 - the size of City dots in `population map` should be proportionally big to their population (looks simillar that show heights)
 - machine learning - prepare knowledge base in wiki
 - `bash completion` for opt
 - covarall failure analisys
 - common documentation (big picture)
 - Polish letters in modern c++
 - clang in travis
 - auto review (for spaces indentiation)
 - calling java methods from c++ code
 - mysql databse
 
18:04

---

Jaroslaw:

 - internationalization for:
    - polish
	- sweden
	- german
   ... the code so the "translation collaborators" could finally be a part of the project. impact on project... 
   (two parts: a) adjust the code so the po file could be a part of the legacy code, b) then translators could finally work)   
 - population map in gnuplot as animated gif image
 - semi-brute-force for two regions and three regions.
 - tutorial for `newcomers` new contributors about forks
 - machine learning - prepare knowledge base in wiki

Wojciech:

 - unittesting fun for at least one class.
   - at least 
 - What is the closest city that is bigger than the specified one?
 - auto review (for spaces indentiation) script
 - Github files (code of conduct and so on)
 - calling java methods from c++ code
   - build knowledge

Newcommer:

 - help.txt should be dropped from the code.
   - There is a potental collaborator who could help us.
   
Potential new contributor:
 
 - clang in travis
 - machine learning - prepare knowledge base in wiki

---

for 0.4.0

 - random search for best capitals for two and three regions.
 
18:21 - end of meeting

---