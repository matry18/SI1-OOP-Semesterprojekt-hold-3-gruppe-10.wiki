# Tirsdag - Projektarbejde  
### Sted: Ø29-507-2             
### Tidspunkt: 10:00-16:00       
### Tilstede: Patrick, Sebastian, Mathias og Benjamin.        

## Forberedelse:  
Intet  
## Dagsorden:  
Programmering iforhold til tidsplanen. Snakke omkring projektrapport og arbejdsfordelingen.  
- Oprettelse af karakter-class og item-class.  
- Oprette forbindelser mellem monstre og items de giver, når man vinder i kamp.  
- Oprettelse af kamp-mulighed og flygtemulighed (heriblandt importering af en Random Number Geneator forkortet RNG).  
## Referat:  
 - Folk kom dryppende frem til kl. 10.15, selvom mødetidspunktet var aftalt til 10.00.  
- Fordeling af arbejdsopgaver: Patrick og Mathias arbejder med kode. Sebastian retter grammatik til i spillet. Benjamin starter på projektrapporten.
- Efter lidt par-kodning stoppede Mathias og begynde at beskrive de items, der skal bruges i spillet.
- Sebastian og Benjamin gik sammen om projektrapporten. Der blev opsat formalia med punkter.	
- Mathias fik færdigbeskrevet items. Og fortsatte med negative modifiers (curses), som påvirkede items. Patrick committede item-branch og derefter testede det igennem. Sebastian og Benjamin oprettede en battle-branch, med fight og flee-function. Vi forsøgte at pushe en ny udgave af branchen item-character, hvilke voldte problemer, så Mathias og Patrick gennemgik manuelt koden og rettede til, indtil den ønskede kode kunne uploades til GutHub.
- Rettelse items kobles til rum, i stedet for monstre.  
- Der blev merget item-branch og fight/flee-branch.  
- Benjamin arbejder måske videre med flee-funktion der hjemme. Mathias arbejder måske videre med item til monstre-funktion.  
5-O på:  
Produktivitet: 5  
Teknik: 3,25  
Motivation: 3,75  
Fremmøde: 4,25  
Fysisk ramme: 5  
# Tirsdag - Vejledermøde  

### Sted: Ø29-507-2             
### Tidspunkt: 12:30-13:15        
### Tilstede: Patrick, Jeppe, Sebastian, Benjamin og Mathias        

## Forberedelse:     

## Dagsorden:  
1. udkast af projektrapporten (processrapport), revurdering af projektgrundlag  
## Referat:  
   - Første udkast af projektrapporten (hvor meget fyld)?  
Lav så meget af en projektrapport over iteration 1 der kan laves. Den skal videst muligt afspejle en rigtig rapport med fuldt indheld/punkter.  
Vi skal ikke overdrive indholdet, men gerne tage så meget indhold med som muligt, i forhold til at kunne få konstruktiv feedback.  
Resume skal med, men det skal ikke være målrettet en virksomhed.  
- Processrapport  
Der skal der ikke bruges meget krudt på en procesevaluering til 1. iteration.  
- Revurdering af projektgrundlag  
Underspørgsmålet (det første) Om der findes et tabletopspil kan slettes. ALternativ: Vil den ung gentage spiloplevelse, hvis man har prøvet det én gang? (Kan man fastholde den positive oplevelse?)
- Krav til 1. iteration?  
Alle krav behøver ikke at være opfyldt til 1. iteration, men kan implementeres senere.  
- Persona / use cases: Disse kan vi selv definere, vi behøver ikke at lave en undersøgelse af emnet. I vores spil har man samme brugeroplevelse. Det er ikke noget vi skal bekymre os om. Hvis vi får implementeret klasser, vil der indtræffe forskellige spiloplevelser.   
- Jeppe spørger ind til projektrapporten og hvornår den skrives?  
En disponering blev præsenteret. Test kan ligge efter afleveringen af koden og inden afleveringen af rapporten. I rapporten ligger der en masse af test-arbejde og arbejde med videreudvikling af spillet.
Foreløbig dato for eksamen er 22. januar, men det er et STORT HVIS!!!  
Formålet med faget er at skrive en rapport over, hvordan det er at lave en spil.  
Teknologi: 5  
Feedback: 4,25  
Produktivitet: 4,75  
Ordstyring: 4,75  

# Torsdag - Projektarbejde  

### Sted: Ø28-508a-2                
### Tidspunkt: 09.00             
### Tilstede: Patrick, Benjamin, Sebastian og Mathias            

## Forberedelse:  
- Mathias havde arbejdet lidt med items, så disse let kunne implementeres i spillet.  
- Benjamin havde arbejdet med implementering af flee-funktionen og i battle-mode.  
## Dagsorden:  
- Patrick arbejder med kode til spillet (itemsfunktion).      
- Sebastian, Benjamin og Mathias arbejder på projektrapporten.  
## Referat:  
- Mens vi ventede på at alle kom blev der rodet lidt med koden til spillet.  
- Gruppemedlemmerne ankom drypvis fra kl. 09.00-09.20.
- Da alle var ankommet lagde vi en disponering for dagen.  
- Patrick arbejdede med kode til spillet for  at kunne samle items op og smide disse.  
- Benjamin, Sebastian og Mathias arbejdede med projektrapporten.  
- Patrick uploadede koden til GitHub og vi fik merget dagens kode sammen med den igangværende branch.  
  
# Fredag - Projektarbejde  
### Sted: Ø29-507-2  
### Tidspunkt: 09.00             
### Tilstede: Patrick, Benjamin og Mathias.  
## Forberedelse:  
Ingen.  
## Dagsorden:  
Winning- og loosing condition, stige i level, få loot til at virke, få items til at virke, få curses til at virke. Lave test og debugging.  
## Referat:  
FREDAGREFERAT:
- Sebastian meldte afbud pga. sygdom.  
- Mathias gav en update på de ændringer der var tilføjet siden programmeringscaféen.  
- Det blev besluttede at udelade OneTimeUse-funktionen pga. tidsmangel. Bad stuff fik ændret funktionalitet, for at kunne nå at implementere det inden for tidsrammen. Curse-funktionen blev også redigeret i forhold til en realistisk tidsplan.  
- Vi blev i tvivl om, hvorvidt vi skulle have vejledermøde på tirsdag, når vi også skal fremlægge senere på dagen.  
- Patrick arbejdede lidt på rapporten.  
- Mathias og Benjamin par-kodede og efter noget tid joinede Patrick. Der blev arbejdet med winning-conditon og visuelle consol-rettelser.  
- Der blev oprettet en commando der udskriver karakter stats.  
- Losing condition blev formuleret og implementeret.  
- Fight og flee-funktion blev rettet til, så kommandoerne kun kan kaldes, når det er ralevant.  
- Kommando for regler blev implementeret, så brugeren ved, hvornår man vinder eller taber spillet.  
- I spillet mangler der følgende funktionalitet: Curse-funktion, roll-funktion, øget brugervenlighed ved kommandoer, item der påvirker flee-funktion.  
- F-O:  
Fremmøde: 4  
Fysiske rammer: 5  
Teknologi: 4,3  
Motivation: 4,3  
Produktivitet: 5  