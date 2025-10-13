# HUSK: FILNAVN INKL. MAPPER BRUKER snake_case

| Rot | L1 | L2 | L3 | L4 |
| :- | :- | :- | :- | :- |
| res:// |        |   |   |   | 
| ╟─────── | fonter   |          |          |          |        
| ║        |      └─────── | [font.otf] |          |          |          
| ╟─────── | grafikk  |          |          |          |          |
| ║        |        ├─────── | sprites  |          |          |          |
| ║        |        │        |    └─────── | [sprite.png] |          |          
| ║        |        ├─────── | bakgrunner |          |          |          |
| ║        |        │        |    └─────── | [bakgrunn.png] |          |          
| ║        |        ├─────── | tilesett |          |          |          |
| ║        |        │        |    └─────── | [tileset.png] |          |          
| ║        |        └─────── | ui_grafikk |          |          |          |
| ║        |                 |    └─────── | [ui-element.png] |          |          
| ╟─────── | lyd |          |          |          |          
| ║        |        ├─────── | lydeffekt |          |          |          
| ║        |        │        |    └─────── | [effekt.mp3] |          |          
| ║        |        ├─────── | tale |          |          |          
| ║        |        │        |    └─────── | [talespor.mp3] |          |          
| ║        |        └─────── | musikk |          |          |          
| ║        |                 |    └─────── | [sang.mp3] |          |          
| ╟─────── | scener |          |          |          |          
| ║        |        ├─────── | [bondegard.tscn] |          |          |          
| ║        |        └─────── | [minispill_a.tscn] |          |          |          
| ╟─────── | noder |          |          |          |          
| ║        |        ├─────── | minispill_a |          |          |          
| ║        |        │        |    ├─────── | a_scripts |          |          
| ║        |        │        |    │        |    └─────── | [script_a.gd] |          
| ║        |        │        |    └─────── | [objekt_a.tscn] |          |          
| ║        |        ├─────── | minispill_b |          |          |          
| ║        |        │        |    ├─────── | b_scripts |          |          
| ║        |        │        |    │        |    └─────── | [script_b.gd] |          
| ║        |        │        |    └─────── | [objekt_b.tscn] |          |          
| ║        |        ├─────── | minispill_c |          |          |          
| ║        |        │        |    ├─────── | c_scripts |          |          
| ║        |        │        |    │        |    └─────── | [script_c.gd] |          
| ║        |        │        |    └─────── | [objekt_c.tscn] |          |          
| ║        |        ├─────── | bondegard |          |          |          
| ║        |        │        |    ├─────── | gard_scripts |          |          
| ║        |        │        |    │        |    └─────── | [script_gard.gd] |          
| ║        |        │        |    └─────── | [gardsobjekt.tscn] |          |          
| ║        |        └─────── | ui_objekter |          |          |          |          
| ║        |                 |      ├─────── | ui_script |          |          |          
| ║        |                 |      │        |    └─────── | [ui_script.gd] |          |          
| ║        |                 |      └─────── | [ui_node.tscn] |          |          |          
| ╙─────── | [project.godot] |          |          |          |          


Mappestrukturen vi bruker er noe lik, men ikke identisk til, [denne](https://pythonforengineers.com/blog/how-to-structure-your-godot-project-so-you-dont-get-confused/index.html). Dette blogginlegget har gode tips for strukturering både for mappestrukturen og innad i spillobjekter (scener/noder).