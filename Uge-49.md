Uge 49
  
# Mandag- Projektarbejde  
### Sted:  Grupperum bygning 44.               
### Tidspunkt: 10.00       
### Tilstede: Patrick, Benjamin og Mathias. Sebastian har meldt sig syg. Anders har ikke givet lyd.        

## Forberedelse: Intet  

## Dagsorden:  
- Udpege refent og ordstyrer.  
- GUI med implementering af funktionalitet.  
- Uploade billeder til GUI på fælles G-drev.  
- Indsætte rumbilleder i spillet.  

## Referat:  
- Vi brugte 30 min. på at finde et lokale. Derefter brugte vi lidt tid på at lave en dagsorden, udpege referent og ordstyrer til tirsdagsmødet.  
- Benjamin meldte sig som ordstyrer til tirsdagsvejledermødet. Mathias melder sig som referent fur uge 49.  
- Tirsdagens vejledermøe må blive flyttet pga. undervisningsmodul på ordinært vejledertidspunkt.  
- OneTimeUse forsøges at implementeres, så de skal aktivt bruges af spilleren og påvirker spillerens damage-effekt i en kamp spilleren selv vælger.  
- Når man vinder eller taber spillet, kommer der et vindue op og fortæller spilleren udfaldet. Man dog fortsætte spillet efter man har vundet eller tabt.  
- Rettede fejlen med at man kan fortsætte spillet, efter man har tabt spillet. Teknisk set bliver skærmen med spillet bare skjult.  
- OneTimeUse blev implementeret ud fra Multiplayer-branch.  
5-0:  
- Produktivitet: 3,66  
- Fremmøde: 3,33  
- Fysiske rammer: 2,66  
- Teknologi: 3,66  
- Motivation: 4  

# Tirsdag - Projektarbejde  
### Sted: Samme som altid.               
### Tidspunkt: 10.00       
### Tilstede: Patrick, Benjamin og Mathias. Sebastian har meldt sig syg. Anders har ikke givet lyd.        

## Forberedelse: Intet  

## Dagsorden:  
- Implementere billeder i GUI.  
- Spille Munchkin.  
- Evt. merge multiplayer med GUI.  

## Referat:  
- Vi fik implementeret billeder i de første par rum. Vi overvejer, hvordan vi skal implementere monstre, curse og items-billeder, så vi ændrede lidt i Scene Builder, for at kunne indsætte disse kort overi et rum-billedet.  
- Der blev koblet billeder til alle rum.  
- Vi snakkede om, hvornår vi vil starte på rapporten. Hvis stort set alt GUI er på plads på fredag, kan vi bruge den kommende uge til at arbejde på rapporten.  
- Der blev indsat en kompasrose som billedfil ved knapperne. Efter lang tids tilretning i hhv. photoshop og SceneBuilder blev resultatet som ønsket.  
- Når man spiller spillet, er monstre-kort synlige. Når monstre er besejret vises det item man kan loote. Når man kommer til et rum med curses, placeres det forbandede item sig i inventory. Når man forlader et rum med et besejret monster, eller curse, er de væk når man kommer tilbage.  
5-0:  
- Produktivitet: 4,66  
- Fremmøde: 3,33  
- Fysiske rammer: 5   
- Teknologi: 5  
- Motivation: 3,66  
    

# Tirsdag - Vejledermøde  

### Sted: Det sædvanlige lokale.           
### Tidspunkt: 13.30-14-15.  
### Tilstede: Benjamin, Patrick, Mathias og Jeppe. Sebastian havde meldt sig syg og Anders har ikke givet lyd.          

## Forberedelse: Intet.  

## Dagsorden:  
1. Kan der komme for meget logik ind i FXMLController-klassen?  
2. I hvor stor udstrækning skal vi bruge interface?  
## Referat:  
1. Med udgangspunkt i, hvor meget logik vores controller har, er det intet problem. Hvis controlleren arbejder med en masse logik, som ikke ligger i klassen, skal man overveje at placere logikken i controller-klassen. Sålænge controllerne håndterer logikken ens, er det ikke noget problem, at det en "lang".  
2. Interfaces bruges a la en opskrift / eller template, på større projekter, med flere projektmedlemmer. I vores tilfælde behøver vi ikke at anvende interface og vi vil ikke få hug for det.  
3. Spørgsmål fra Jeppe:
- Hvordan ser det ud med tidsplanen? Vi er med og regner med at være færdige med GUI på fredag.  
- Hvordan går det med multiplayer-funktionen. Vi har noget funktionalitet i multiplayer, men det er ikke afballanceret.  
- Hvordan går det med jeres probelmformuleringen og rapporten? Vi skal overveje, hvornår spillet er færdigt nok til, at vi kan besvare underspørgsmål og hovedspørgsmål. KOM I GANG!  
# 5-O
Teknologi: 5  
Feedback: 4  
Produktivitet: 5  
Ordstyring: 4,66  
  

# Onsdag - Projektarbejde  
### Sted: Vi mødes foran forelæsningslokalet efter forelæsningen.             
### Tidspunkt: 12.00       
### Tilstede: Mathias, Patrick, Benjamin og Sebastian. Anders har ikke givet lyd.    

## Forberedelse: Intet  

## Dagsorden:  
- Slavearbejde med GUI.  
- Få vist attack-level og karakter-level.  
- Tilpasse output-tekst i textField.  
- Udarbejde spørgeskema og sende det ud.  
## Referat:  
- Vi startede ud med en frokostpause på 30 min.  
- Vi ønskede at få et større GUI output, altså en større skærm, men det voldte store problemer i forhold til placeringen af de øvrige knapper, da de blev flyttet rundt. Vi løste problemet ved at åbne et nyt vindue med hhv.  monstre, curse og items. Vi implementerede close window-knapper i Help og de kort, som bliver forstørret op i et nyt vindue.  
- Vi mergede OneTimeUse, Multiplyer og Test af GUI til én branch, der forsat hedder TestafGUI.  
- GUI og OneTimeUse er blevet implementeret.  
- De resterende kort er blevet lavet grafisk, men stort set alle kort mangler at blive kodet ind i spillet.  
- Level og attacklevel er blevet implementeret i GUI.  
5-0:  
- Produktivitet: 3,25  
- Fremmøde: 4,25  
- Fysiske rammer: 3,5  
- Teknologi: 4,5    
- Motivation: 2,5  

# Torsdag- Projektarbejde  

### Sted: Efter forelæsning / bygning 44                
### Tidspunkt: 14-16           
### Tilstede: Patrick, Benjamin, Sebastian og Mathias. Ingen lyd fra Anders.              

## Forberedelse:  
- Evt. Mathias designer terningebilleder.  
- Evt. Benjamin lægge kort ind i koden.  
## Dagsorden:  
- GUI-terning  
- Få inventory til at virke.  
- Test  
- GUI-monster, curse og itemkort.
- Evt. multiplayer.  
## Referat:  
- Benjamin har lavet som hjemmearbejde indskrevet de sidste monstre, curse og itemkort ind i koden.  
- Mathias har lavet grafiske billeder af terningen, alle seks versioner.  
- Mathias har lavet vinduet til al inventory og click-and-close-funktion for alle vinduer. Men funktionaliteten i at vise billedet er ikke implementeret.  
- Der blev arbejdet på at få vist inventory kort som store kort, når der klikkes på disse. Dette voldte nogle problemer, som blev løst. Undervejs blev der taget beslutning om, lave nogle blanke kort, som udfylder pladsen på items der ikke er indsamlet endnu.  
- Der blev lavet defeault-kort til inventory.  
- Der blev lavet startmenu til spillet.  
- Problem med at få vist terningebilledet. Som løsning kan man lave et nyt vindue, der åbner terningebilledet, for at teste vores if else-statement.  

5-0:  
- Produktivitet: 4,5  
- Fremmøde: 4,0  
- Fysiske rammer: 3,5  
- Teknologi: 5    
- Motivation: 3,5    
  
# Fredag - Projektarbejde  

### Sted: Samme lokale som altid.                
### Tidspunkt: Kl. 8.00 for Benjamin og gerne flere. Ellers kl. 10.00 for resten, der ikke møder op kl. 8.00            
### Tilstede: Benjamin, Patrick og Mathias. Anders Sebastian har ikke givet lyd og Sebastian mødte senere op.  

## Forberedelse:  
- Mathias havde fået funktionaliteten til roll die som pop windue med click and close-funktion. Der blev tilføjet lidt i Help window-teksten, samt rettet lidt i layout-teksten så skriftfarve og skrifttype matcher hinanden.  

## Dagsorden:  
  
## Referat:  
- Patrick forsøgte sig med at lave en delay på dice roll-vinduet med en auto-close-funktion, men kunne ikke få det til at virke. Så det blev udeladt. Patrick opdagede et problem med, at man altid kunne kalde flee-funktionen og få vist en terning, også udenfor kamp. Dette blev rettet.  
- Benjamin og Sebastian kørte test på programmet, samt dokumentation for test.  
- Mathias arbejdede med layoutet for knapper, deres farve og font.   

5-0:  
- Produktivitet: 4,75  
- Fremmøde: 4    
- Fysiske rammer: 4,75  
- Teknologi: 5  
- Motivation: 4  