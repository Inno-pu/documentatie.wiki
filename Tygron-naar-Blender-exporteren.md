Voor deze instructie zijn de volgende programma's/instellingen gebruikt:
-	Een Tygron-licentie verstrekt door Hogeschool Utrecht, geldig binnen een straal van 1 bij 1 kilometer in Tygron. In dit voorbeeld is een deel van de Cartesiusdriehoek gebruikt, maar deze handleiding is van toepassing op heel Utrecht.

-	Blender 3.6, waarbij de add on Blender gis van domlysz wordt gebruikt.
Nadat je jouw Tygron-project hebt aangemaakt, ga je naar het tabblad "File". Hier selecteer je bij het detail "Export CRS ESPG CODE:" de Select knop.

![image](https://github.com/Inno-pu/documentatie/assets/129980394/4bb37848-8687-4386-bba4-4218870afbb3)





 

Je krijgt het scherm zoals hieronder weergegeven te zien (zonder dat het filter al is ingevuld met Amersfoort). Vul nu zelf "Amersfoort" in het filter in en het kan even duren voordat je resultaten krijgt. Klik vervolgens op "Amersfoort/RD New" met de EPSG-code 28992 bij de resultaten.
- Klik op "OK" om het tabblad te sluiten.

![image](https://github.com/Inno-pu/documentatie/assets/129980394/0cf0ae3b-e88a-4224-832b-76db3dc45472)









 
Controleer of er nu bij “ Export CRS ESPG Code” de juist value staat.

![image](https://github.com/Inno-pu/documentatie/assets/129980394/2e1a01ca-156d-4483-b1e7-01457235f8b3)























 
Nadat je hebt gecontroleerd dat de exportinstellingen correct zijn ingesteld, kun je de gewenste overlay inschakelen in Tygron. In dit voorbeeld gebruik ik verkeersuitstoot, maar overlay's zoals hitte stress en verkeersgeluid zijn ook getest.
- Schakel dus de gewenste overlay in en laat Tygron even de berekening overwegen.

![image](https://github.com/Inno-pu/documentatie/assets/129980394/6d0dd7c7-836b-4091-a914-04a322f954c3)





Nadat de overlay is ingeladen zal het er ongeveer zo uit zien liggende aan de gekozen overlay en locatie. 

- Klik nu rechts onderin op “ Export Grid Data”.

![image](https://github.com/Inno-pu/documentatie/assets/129980394/ea435fc3-0219-4f57-a9f8-f444b46b8ffe)







Nadat je “ Export Grid Data” hebt aangeklikt zal je het volgende scherm zien.

- Bij Format en Scale moet je “ A SCII with square CELL SIZE in Meters (accurate) gebruiken.

- Controleer ook nog een laatste keer of bij CRS de juiste EPSG code staat zoals eerder behandeld.

- Klik daarna op Export File.

![image](https://github.com/Inno-pu/documentatie/assets/129980394/ecf84688-ae7a-4407-b030-af5c5ca09033)

























Sla het bestand op de gewilde locatie op als .asc bestand (Dit format wordt automatisch al zo ingesteld)

![image](https://github.com/Inno-pu/documentatie/assets/129980394/1c744635-a85e-4f72-ae94-804b717aebcd)


Open nu je blender applicatie

- Open een nieuw of bestaand project en ga naar edit en daarna preferences.

![image](https://github.com/Inno-pu/documentatie/assets/129980394/5c490b79-70e9-4cfb-bee3-68e2fc20e3ad)


- Ga in het menu links naar Add-ons en klik rechtsboven op install.

![image](https://github.com/Inno-pu/documentatie/assets/129980394/1cc687bf-72b2-4f2d-865e-240bdb21b065)





 
- Nadat je op install hebt geklikt selecteer je de blendergis.zip en ga je in het menu naar Community 
en vink “3D View: BlenderGIS aan zoals hieronder te zien is.

![image](https://github.com/Inno-pu/documentatie/assets/129980394/f225f546-d2fa-48e0-b5fd-1da2d13961e4)

















- Ga naar import en klik op “ ESRI ASCII GRD (.asc) “ 

![image](https://github.com/Inno-pu/documentatie/assets/129980394/d03d9f3a-50a4-4fc6-91e6-d9654d765d53)



 
Selecteer nu je .asc bestand en geef de CRS opties rechts in het menu aan dat je Amersfoort wil gebruiken.

![image](https://github.com/Inno-pu/documentatie/assets/129980394/909722fe-d14c-4e36-98c4-10612e5c4035)



Na het inladen zou je een plaat van de gekozen tygron overlay op je origin point in blender moeten hebben.

Hou er rekening mee dat wanneer lijnen zoals hieronder te zien zijn opeens extreem hoog de lucht inschieten dit een bug vanuit tygron kan zijn.

![image](https://github.com/Inno-pu/documentatie/assets/129980394/53a271d8-40a3-46e9-b927-d222ef362aae)


