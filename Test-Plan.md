# Hva skal testes?
## Add Person
**Valider input**

Krav:
* Sjekk at det er lagt ved et bilde (AddPersonActivity)
* Sjekk at det er gyldig navn (AddPersonActivity)

Forventet resultat:
* Feilmelding hvis det ikke er lagt ved bilde og/eller hvis det ikke er skrevet inn et gyldig navn. (AddPersonActivity)
* Godkjent hvis all informasjonen er korrekt. (AddPersonActivity)

**Se at listen i NameListActivity blir oppdatert hvis man legger inn en ny person**

Krav:
* Personer blir lagt til hvis all info er korrekt (NameListActivity)

Forventet resultat:
* Den nye personen blir lagt til listen (NameListActivity)


## Name List
**Se at listen har de korrekte navnene ved oppstart**

Krav:
* Det må være en liste som blir initialisert ved oppstart (NameListActivity)

Forventet resultat:
* Listen inneholder alle navn som blir lastet inn automatisk. (NameListActivity)

## Main menu
**Se at knappene fører til forventet aktivitet**

Krav:
* Knappene skal lede til aktiviteten som man forventer å komme til (MainActivity->NameListActivity,ImageGalleryActivity,LearningModeActivity)

Forventet resultat:
* Man kommer til riktig aktivitet (MainActivity->NameListActivity,ImageGalleryActivity,LearningModeActivity)

## Learning Mode
**Se at score blir riktig**

Krav (LearningModeActivity):
* Riktig gjettet medfører 1 poeng og økning av antall besvarte spørsmål
* Feil gjettet medfører ingen poeng men økning av antall besvarte spørsmål

Forventet resultat (LearningModeActivity):
* Poengene blir riktig beregnet