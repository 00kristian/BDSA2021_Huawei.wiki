### Mikkel questions 

**Review 12/11**

# SDD:
* Subsystem Decomposition (SDD ch. 3.2)
  * Hvordan? Diagrammer?
  * Hvordan afgrænser vi?
  * Er database et subsystem? 

Logiske gruppering
Subsystem der håndterer kommunikationen mellem databasen og resten
Databasen
Business logikken

En maskine der anbefaler de rigtige projekter

Servicelaget = repository

Vi binder metoder til HTML

* Hardware/Software Mapping (SSD ch. 3.3)
  * what? Skema?
  * Er vi ude i noget med docker?
Skriv fordi det her system er en vertical slice, så kører alt i en docker container. 

Dataen kommer fra hardwaren her til systemet her. EF Core og Docker, database provider

Docker er et krav, skal kunne køre som en eller flere docker container. 
En container til databasen
En container til C#
En container til at starte de to. 

* Boundary Conditions (SSD ch. 3.7)
  * Boundary Conditions??

Projektets lifecycle, hvordan ville det se ud, hvis noget var deployet?
Docker containers på server. 


# RAD:
* Reliability (RAD ch.3)
- Hold det afsnit kort, der er et enkelt enstans af programmet, og hvis det går i stykker, så crasher det. 
1 til 2 krav med reliability


Andet:
* Hvordan/Hvor starter vi med at programmere?


## Noget med Client:
Usability requirement: ift. at registrerer en bruger -> de er tilknyttet til et uni, så derfor har de en bruger SSO. Vi kan godt lades som om, at vores system kommunikerer et eller andet eksternt. 
- Eventuelt hardcode det med et ekstern database, som vi har lavet, som lader som om den er microsoft. 

Vi ligger alle komplete projekter over i en eller anden queue -> som et eksternt system kan arkiverer dem, i et eksternt sted. 

Hvordan spiller vores program sammen med andre ting?
Som det første, få sat tingene op.
Få lavet en database, få lavet et blazer projekt, få lavet en API
- Få det hele til at kunne snakke sammen. 
Få kan man tilføje sine entities og sine DTOs, kør nogle migrations. 
Mere spciy ting på life cycle, forskel på igangværende projekt, fremfor andet. 

Den det op i små bider
Så hurtigt så muligt, få sat infrastrukturen, tænk system design arkitektur. 

# RAD:

Usecases: med scenarios, usecases og diagrammer, så går vi efter kvalitet over kvantitet. Så lav nogle gode usecases istedet for rigtig mange ikke så store. Lav færre kvalitetsdiagrammer

Supportability: extendable & modular = selvsagt -> behøves ikke skrives som et nf requirement. Alternativt: "Efter vores vertical slice er lavet, så skal det være muligt med en som samme baggrund, som os at kunne udvide/kode resten af programmet/tilføje supervisordelen."

NF7: den slags functional requirement ville også kunne komme under usability. 
- Det kan bindes ind i objective and success criteria.
- Koble success criteria med i usability. 

Det virker mærkeligt, at det mere detaljerede kommer i scope of the system, når vores requirements er så generelle. Vi skal være mere specifikke. 

Til næste gang:
- SDD
- ODD
- Test dreven development
- Der skal kodes noget
- Der skal skrives en masse FUCKING test