## Spørgsmål til Mikkel
* Isas computer fungerer ikke hjælp (den fungerer nok nu)
* Hvilken vej skal pilen pege ift nedarvning
* Mikkel min dreng hvad er dependency injection?
* Hvornår ville det være smart at starte på security? Ville du anbefale at vi sad sammen og lavet det i dag? 
  * Er det under API'en vi skal tilføje vores security stuff? (ja det skal) 
* Hvordan får man adgang til Microsoft Azure?

* Hvordan søren laver vi et klassediagram?
- Lav en component diagram med alle vores components
- Lav klasse diagrammer for de forskellige klasse diagram

- Vi ved ikke om databasen kører med HTTP

Model: business logikken 
View: markuppen
ViewModel: det der binder dem sammen
- Vi har en view model til hver view, som vi har. Vores view model er en "mellemmand/interface", som udelukkende kontrollerer det, der passer til det specifikke view. 
- I stedet for en overordnet controller, som styrer al ting, så har en viewmodel, som styrer for hver view. 
Anbefaling: blazer train YT channel.


MVC vs. MVVC
MVC: One controller to many views
MVC: one view to one viewmodel

Hver view kan være en side, som man klikker rundt på.
- De skal have en view model hver, som kommunikerer til ens repository.

Hver razor page, skal have en view model.

dotnet watch run = hot reload.  


Dependency injection:
- Det er stedet for at have en constructor til en repository klasse. 

I stedet for at inden i den, at lave en ny DBContext, så giver vi den med på runtime, som depender på et interface. 
- Vi injecter den i kontruktøren. 