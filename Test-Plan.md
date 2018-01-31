# Hva skal testes?
## Add Person
**Valider input**

Krav:
* Sjekk at det er lagt ved et bilde
* Sjekk at det er gyldig navn

Forventet resultat:
* Feilmelding hvis det ikke er lagt ved bilde og/eller hvis det ikke er skrevet inn et gyldig navn. 
* Godkjent hvis all informasjonen er korrekt.

**Se at listen i NameListActivity blir oppdatert hvis man legger inn en ny person**

Krav:
* Personer blir lagt til hvis all info er korrekt

Forventet resultat:
* Den nye personen blir lagt til listen


## Name List
**Se at listen har de korrekte navnene ved oppstart**

Krav:
* Det må være en liste som initialiserer appen ved oppstart

Forventet resultat:
* Listen inneholder alle navn som blir lastet inn automatisk.

## Main menu
**Se at knappene fører til forventet aktivitet**

Krav:
* Knappene skal lede til aktiviteten som man forventer å komme til
* Tilbakeknappen fører til hovedmenyen

Forventet resultat:
* Man kommer til riktig aktivitet
* Tilbakeknappen fører til hovedmenyen