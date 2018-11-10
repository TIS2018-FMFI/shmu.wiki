# Zápisnica zo stretnutia 10.11.2018

## Prítomní: Martin Bernát, Filip Pavlove, Dávid Šuba, Veronika Miženková 

Agenda bola nasledovná: 
1. Zhodnotenie vykonanej práce a splnených úloh od predchádzajúceho stretnutia tímu
* začatie návrhu
* veronika - podrobná špecifikácia vonkajších interfejsov - ak aplikácia komunikuje s inými aplikáciami, súbormi, zariadeniami - tieto musia byť jasne a podrobne definované verzia1 **nezačaté (zdravotné problémy)**
* filip - podrobný dátový model perzistentných údajov, formátov súborov, komunikačných protokolov. verzia1 **ok**
* martin - návrh používateľského rozhrania (ak projekt má GUI) - nakreslené a popísané všetky dialógy, okná a stránky,      ktorými aplikácia komunikuje s používateľom - túto časť treba konzultovať so zadávateľom. verzia1 **ok**
* dávid - Zrozumiteľný a jednoznačný návrh implementácie, podľa ktorého sa dá aplikácia vyvinúť a ktorý bude obsahovať: UML component diagram, UML class diagram, a aspoň jeden z dvojice UML state a UML sequence diagram, zrozumiteľne vysvetlenú architektúru, rozdelenie na časti (moduly) a ich interfejsy, využité technológie, cieľové prostredie nasadenia do prevádzky.verzia1 **ok**

Konštatovanie: Spravilo sa takmer všetko, čo sa dohodlo, nevyriešili sme iné možnosti generovania rástra .

2. Diskusia ohľadom návrhu implementácie 
   v návrhu boli menšie nepresnosti takže budú musieť byť opravené. 
   implementácia: čo sa týka zmeny farebnej škály, zmeníme ju z ľubovolných dvoch farieb skombinovaných dokopy, na ponuku už knižnicou vytvorených farieb .Ďalej sa rieši ako budeme postupovať pri načítavaní a generovaní mapy.
pokúsime sa zistiť či nedokážeme vytvoriť iný spôsob generovania rástrovej vrsvy.

3. Naplánovanie práce do ďalšieho stretnutia
* dokončiť a upraviť návrh, každý svoju časť. niektoré veci pravdepodobne nebudú korektné vzľadom na nejednoznačnosť niektorých postupov implementácie. to znamená že upraviť hlavne čo vieme že je zle a čo vieme že už sa meniť nebude.
* vytvoriť listbox s farebnými škálami ktoré budú meniť ráster (martin)
* zistiť iné možnosti generovania rástra (david) pokračovanie 
* zistiť od vyučujúceho na stretnutí či je nutné v návrhu spraviť časť A
* zistiť a opísať použité technológie, časť záverečnej správy
* pokúsiť sa vytvoriť pomocný modul na lepšie čítanie csv súborov







 