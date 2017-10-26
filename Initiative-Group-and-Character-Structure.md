> Characters in an encounter are represented as members of an initiative group. The specific data for all of the characters is stored in the Encounter Component, specifically in the CharData Array.

The following list describes the current elements associated with each Init Group and how they are structured/displayed for quick reference: 

* InitGroup  
+stores the following props:
++CharData
++onAddHp
++editHp
++onEditInit:
++bound editInit()
++onEditName:
++bound editName()
++target:
+stores the following states: 
++ Char
