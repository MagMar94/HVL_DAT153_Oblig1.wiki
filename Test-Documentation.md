Test Casene kan finnes i _app/src/androidTest/java/dat153/hvl/no/thenameapp/_

Testene kan kjøres fra Android Studio ved å høyre-klikke på mappen, en test-klasse eller en spesifikk test. Velg **"Run '<valgt test/testgruppe>'"**. 

**OBS**: I vårt tilfelle vil testene feile hvis hele mappen kjøres på en gang. Det er fordi appen ikke nullstilles mellom hver test, og derfor blir det liggende navn applikasjonen som ble opprettet av forrige test. Testene sjekker hvor mange navn det er i listen, og feiler derfor hvis en annen test har lagt inn et navn.

Testene avslørte ingen bugs, men brukes for å se at koden fortsatt fungerer etter vi endrer og/eller legger til kode.

**UPDATE**: Testen som sjekker Learning Mode feiler, fordi bildene nå kommer i en annen rekkefølge. Usikkert hvorfor rekkefølgen plutselig er endret.