
Handleiding Blender exports naar Unity.

In deze handleiding behandelen we twee manieren van het exporteren van blender files naar unity:
- De standaard manier die werkt voor objects met textures.
- De manier die op dit moment door ons team wordt gebruikt om de 3d tiles te exporteren naar unity.

We beginnen hieronder met de standaard manier van exporteren naar unity.
![image](https://github.com/Inno-pu/documentatie/assets/129980394/a2607733-55c8-47e1-9111-f1e64c79fd72)

Dit zou moeten lijken op uw start situatie waarbij er een object of plane staat in de blender applicatie die naar unity geëxporteerd moet worden




Klik binnen uw project op file en ga daarna via Export naar FBX.
Wij kiezen hier voor FBX omdat deze extensie geaccepteerd is door unity.

![image](https://github.com/Inno-pu/documentatie/assets/129980394/0798361b-96c2-45c2-a7d0-953df008cb95)



Nadat je de stappen hierboven gevolgd hebt zal je bij het scherm komen zoals hieronder zichtbaar wij gaan hier rechts in het menu een aantal opties aanpassen.
![image](https://github.com/Inno-pu/documentatie/assets/129980394/9edb392a-49b5-450b-a510-284444c97527)



Pas nu bij pathmode de optie aan van auto naar copy.
Dit doen wij zodat bij de export de hele map wordt meegenomen en op deze manier geen objecten verloren gaan in het proces.
                                                                                                             
![image](https://github.com/Inno-pu/documentatie/assets/129980394/978a25d4-40e8-447c-93fd-30cae66da5cc)            

Klik daarna rechts van pathmode op het aangewezen icoon dit zorgt ervoor dat de textures embedded worden in de map en dus ook meekomen bij de export.



Export nu het bestand doormiddel van de knop onderin: Export FBX.

![image](https://github.com/Inno-pu/documentatie/assets/129980394/ecdd6ff3-41a8-4894-8f0e-7400db8683c7)


Open nu je unityhub omgeving en open een nieuw project.

Klik op uw rechtermuis knop en ga naar “Import new asset”
![image](https://github.com/Inno-pu/documentatie/assets/129980394/80325be1-15cd-437d-b8d6-2fa4f7271011)


Nadat het object of de object in unityhub staan klik onderin het menu op het geïmporteerde object.
![image](https://github.com/Inno-pu/documentatie/assets/129980394/62f5efca-993b-4d62-916c-3287c1c42af3)



Ga daarna in het menu rechts in het scherm naar materials and klik eerst Extract textures en daarna extract materials. 
![image](https://github.com/Inno-pu/documentatie/assets/129980394/9918c744-1eaf-4826-b4e6-f35279ce8824)

---------------------------------------------------------------------------------------------------------------------------------------------------------

De andere optie en de optie voor ons project is gebruiken van het script dat is gemaakt door Jippe Heijnen.
Hieronder is uitgelegd hoe je dit script hoort te gebruiken in betrekking tot google 3d tiles.

Het script is te vinden op de github van Jippe Heijnen download de code en extract de zip in de gewenste map.
Open daarna de map en ga naar blender kopieer hier de main.py en ga naar:
C:\Program Files\Blender Foundation\Blender 3.6\3.6\scripts en plak daar de main.py bij.

![image](https://github.com/Inno-pu/documentatie/assets/129980394/7f7f36f3-4b5b-4891-baaf-880616dbcec3)




Open nu Blender.
Open je gewenste project en ga daarna bovenin in het menu naar scripting en klik op open.
Zoek daar de extracted map en open de main.py 
![image](https://github.com/Inno-pu/documentatie/assets/129980394/2502a041-2659-4e83-a3f7-82bca8a0736a)


Zodra het main.py bestand is ingeladen kan je bovenin op de play knop klikken om het bestand te laten runnen. 
Als verificatie kan je linksonder de checkmark zien van blender dat het script is uitgevoerd.
![image](https://github.com/Inno-pu/documentatie/assets/129980394/6d0fc60d-b5c2-4d0a-bd6a-9b6ebb243cf7)



Selecteer nu alle of de gewilde objecten via het menu rechts in beeld.
Je kan objecten selecteren door het bovenste object aan te klikken en met shiftklik het onderste object in rijtje aan te klikken. 
Als je de juiste objecten hebt geselecteerd klik je bovenin met rechtermuis klik op object en kies je de optie Covert materials.
![image](https://github.com/Inno-pu/documentatie/assets/129980394/bb8d0bda-26c6-4fe0-9600-fa23d1156990)



Je zal waarschijnlijk de object al zien veranderen van kleur en misschien ook vorm maar voor een extra controle kan je de console openen.
Je opent de console door bovenin op window te klikken en dan toggle console.

![image](https://github.com/Inno-pu/documentatie/assets/129980394/ec2440a0-1ccb-4cd4-9c71-07fa5654c64d)


-- Sla nu eerst het document op als .blend file
Zodat de export goed verloopt is het belangrijk dat je via file -> External Data -> Unpack Resources aanklikt.

![image](https://github.com/Inno-pu/documentatie/assets/129980394/de84327a-ccc6-4071-8c82-46ed66b1f015)



 
Nadat je dezelfde export stappen hebt gevolgd zoals eerder aangegeven kanje terug naar Unity waar je in het menu bij assets een nieuwe map aanmaakt met de naam “Editor” let hierbij op de hoofdletter E.

![image](https://github.com/Inno-pu/documentatie/assets/129980394/f552a2f3-74e2-46b9-a0d7-ef87e4fe28ca)




In deze map plaats je de shardersfix.cs vanuit dezelfde github map als main.py alleen moet je dit keer naar de Unity map.

![image](https://github.com/Inno-pu/documentatie/assets/129980394/d37774c9-d7f9-4db6-9361-02bc301153b5)



Nadat je de blender tiles in Unity hebt staan en de materials en textures uitgepakt hebt en de shaderfix hebt toegevoegd kan je in de menubalk bovenin bij tools op fix shaders klikken.

![image](https://github.com/Inno-pu/documentatie/assets/129980394/7197a7d7-1be3-439b-adcb-23bd7d6bdb82)





