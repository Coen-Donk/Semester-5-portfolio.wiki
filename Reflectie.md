Hieronder benoem ik een aantal momenten waar ik op heb gereflecteerd en van heb geleert.

## Byte grote van een variable heb ik fout ingevoerd. 

Dit is geen grote fout geweest, maar ik heb er wel van geleert. Ik had in het begin voor de strain generator gebruik gemaakt van een CodeVersion wat een Code[20] was. De CodeVersion in de strain tabel daarintegen was een Code[10]. Dit betekende dat er mogelijk een overflow zou kunnen ontstaan in het aanmaken van de strain. 

Ik heb hier geleert dat ik beter moet kijken naar wat ik maak. Op school maakte ik in de vorige semesters applicaties die niet super groot waren, en ook niet daadwerkelijk in een bedrijf werden gebruikt. Er werd dus niet gecontroleerd of zo'n fout in de code stond, en de applicatie zou de fout ook niet tegenkomen wegens de kleine schaal. In het bedrijf is dit niet zo. In de code die ik daarna heb geschreven ga ik altijd na of dat wat ik gebruik ook overeenkomt met hoe het gebruikt moet worden. 

## Naming Conventions

Als ik een procedure, of variabel, aanmaak moet ik beter nadenken over hoe ik deze benoem. Als ik bijvoorbeeld een functie heb die de database vult met alle data (en dus niet alleen items), en deze dan GetItems noem is dat niet logisch. Ik moet beter nadenken over de context waarbinnen mijn code gebruikt wordt. 

## Duplicatie code 

Ik moest voor een taak een installation code unit maken. hierin moest een lege database gevult worden met informatie die uit een remote database wordt gehaalt. Hiervoor is al code aanwezig, alleen stond deze op een andere locatie en was het geschreven in een pagina. Oftewel, ik kon er niet zo maar bij. Ik heb daarom de code gecopy pasted naar de installation code unit en het daar op mijn manier aan de praat gekregen.

Dit was een methode waarvan ik achteraf dacht dat het niet slim was. Ik had hier moeten communiceren met mijn stagebegeleider of PO dat ik een aanpassing moest maken op een andere app en die aanpassing moeten verrichten. Op die manier is de app verbeterd en kan ik bij mijn code. 

Ik heb het uiteindelijk ook op deze manier op gelost. Maar vind alsnog jammer dat ik er niet eerder aan heb gedacht. 