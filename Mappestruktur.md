# HUSK: FILNAVN INKL. MAPPER BRUKER snake_case

| Rot        | L1                | L2                   | L3                    | L4                      | Notat |
| :--------- | :---------------- | :------------------- | :-------------------  | :-----------------      | -: |
| **res://** |                   |                      |                       |                         |  Hovedmappa til godot-prosjektet
| ╟───────   | **assets/**       |                      |                       |                         | Alle ressurser legges i mapper her
| ║          | ├───────          | **fonter/**          |                       |                         | Font-filer legges her
| ║          | │                 | └───────             | _[font.otf]_          |                         | 
| ║          | ├───────          | **grafikk/**         |                       |                         | Grafikk-filer legges i mapper her
| ║          | │                 | ├───────             | **sprites/**          |                         | Sprites (objekter og karakterer) legges her
| ║          | │                 | │                    |   └───────            | _[sprite.png]_          |
| ║          | │                 | ├───────             | **bakgrunner/**       |                         | Bakgrunner (fullskjermsbilder) legges her
| ║          | │                 | │                    |   └───────            | _[bakgrunn.png]_        |
| ║          | │                 | ├───────             | **tilesett/**         |                         | Tilesett for å sette sammen kart legges her
| ║          | │                 | │                    |   └───────            | _[tileset.png]_         |
| ║          | │                 | └───────             | **ui_grafikk/**       |                         | UI-objekter som knapper legges her
| ║          | │                 |                      |   └───────            | _[ui-element.png]_      |
| ║          | └───────          | **lyd/**             |                       |                         | Lyd-assets legges i mapper her
| ║          |                   | ├───────             | **lydeffekt/**        |                         | Lydeffekter for handlinger
| ║          |                   | │                    |    └───────           | _[effekt.mp3]_          |
| ║          |                   | ├───────             | **tale/**             |                         | Lydeffekter for tale
| ║          |                   | │                    |    └───────           | _[talespor.mp3]_        |
| ║          |                   | └───────             | **musikk/**           |                         | Bakgrunnsmusikk og ambiens
| ║          |                   |                      |    └───────           | _[sang.mp3]_            |
| ╟───────   | **scener/**       |                      |                       |                         | Gården og minispill *hoved*noder legges her.
| ║          | ├───────          | _[bondegard.tscn]_   |                       |                         |          
| ║          | └───────          | _[minispill_a.tscn]_ |                       |                         |          
| ╟───────   | **noder/**        |                      |                       |                         | Alle spillobjekt-noder legges i mapper her
| ║          | ├───────          | **minispill_a/**     |                       |                         | Eksempelmapper for diverse minispill
| ║          | │                 |    ├───────          | **a_scripts/**        |                         | Scripts som tilhører objektene i egen mappe 
| ║          | │                 |    │                 |    └───────           | _[script_a.gd]_         |          
| ║          | │                 |    └───────          | _[objekt_a.tscn]_     |                         |          
| ║          | ├───────          | **minispill_b/**     |                       |                         |          
| ║          | │                 |    ├───────          | **b_scripts/**        |                         |          
| ║          | │                 |    │                 |    └───────           | _[script_b.gd]_         |          
| ║          | │                 |    └───────          | _[objekt_b.tscn]_     |                         |          
| ║          | ├───────          | **minispill_c/**     |                       |                         |          
| ║          | │                 |    ├───────          | **c_scripts/**        |                         |          
| ║          | │                 |    │                 |    └───────           | _[script_c.gd]_         |          
| ║          | │                 |    └───────          | _[objekt_c.tscn]_     |                         |          
| ║          | ├───────          | **bondegard/**       |                       |                         | Spillobjekter til selve bondegården
| ║          | │                 |    ├───────          | **gard_scripts/**     |                         | Scripts til overworlden
| ║          | │                 |    │                 |    └───────           | _[script_gard.gd]_      |          
| ║          | │                 |    └───────          | _[gardsobjekt.tscn]_  |                         |          
| ║          | ├───────          | **karakterer/**       |                      |                         | Spillobjekter for karakterene
| ║          | │                 |    ├───────          | **karakter_scripts/** |                         | Scripts for karakterene
| ║          | │                 |    │                 |    └───────           | _[script_karakterA.gd]_ |          
| ║          | │                 |    └───────          | _[gardsobjekt.tscn]_  |                         |   
| ║          | └───────          | **ui_objekter/**     |                       |                         | UI spill-objekter legges her
| ║          |                   |    ├───────          | **ui_script/**        |                         | Scripts for UI-objekter her
| ║          |                   |    │                 |    └───────           | _[ui_script.gd]_        |
| ║          |                   |    └───────          | _[ui_node.tscn]_      |                         |
| ╙───────   | _[project.godot]_ |                      |                       |                         | Godot prosjektfila - synlig i filutforsker


Mappestrukturen vi bruker er noe lik, men ikke identisk til, [denne](https://pythonforengineers.com/blog/how-to-structure-your-godot-project-so-you-dont-get-confused/index.html). Dette blogginlegget har gode tips for strukturering både for mappestrukturen og innad i spillobjekter (scener/noder).