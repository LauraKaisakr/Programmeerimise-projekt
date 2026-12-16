## Tehisaru
Nii nagu ka alfaversiooni puhul, kasutasime projekti lõppversiooni valmistamisel tehisaru:
1. koodi veakohtade kontrolliks, st võttes arvesse programmi eesmärki, lasime keelemudelil (Gemini, ChatGPT ja Claude) hinnata, kas kusagil on puuduseid või võimalikke valukohti (nt soovitas TI split-i asemel rsplit-i kasutada ning raskemate funktsioonide puhul viga leida);
2. keerukamate käskude leidmiseks ja kasutama õppimiseks väljendasime tehisarule oma eesmärki ning ta andis käsu ja näite, kuidas seda kasutada. Tehisarult õpitud käsud olid: datetime (ja sellega seoses strptime), Path, quote, days atribuut ning rsplit. Lisaks aitas TI mõista, kuidas webbrowser-it ja sellega seostuvaid vahendeid kasutada;
3. graafilise kasutajaliidese (tkinter) loomiseks ja kasutama õppimiseks. Tehisaru aitas kavandada akna väljanägemise ning selgitada, kuidas olemasolevad funktsioonid nuppude ja nimekirjaga siduda.

Parandamine ja muutmine: Tehisaru andis meile algse versiooni sellest, kuidas graafiline kasutajaliides (tkinter) võiks välja näha. Kuna enne kasutajaliidese teket töötas kogu programm meil Pythoni käsurea väljundis erinevate menüüvalikutega, korrigeerisime ja täiendasime pakutud koodi ise vastavalt sellele, mida me seal veel näha tahtsime, lisasime puudunud algsed funktsioonid ja väljundid.
