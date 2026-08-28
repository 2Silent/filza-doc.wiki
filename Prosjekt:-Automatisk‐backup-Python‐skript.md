

(

Prosjekt: Automatisk-backup Python-skript
!
<img width="367" height="202" alt="image" src="https://github.com/user-attachments/assets/71f8610e-7730-417d-a515-90dab869c3e3" />


Dette prosjektet er et enkelt Python-verktøy designet for å ta automatisk sikkerhetskopi av valgte mapper på en lokal server.

Funksjoner og krav
Følgende funksjoner er inkludert i nåværende versjon:

Automatisk komprimering via [Python zipfile-biblioteket](https://docs.python.org/3/library/zipfile.html)
Loggføring av alle handlinger til en tekstfil
Varsling på e-post dersom en feil oppstår

Installasjon og oppstart
Følg disse trinnene for å sette opp prosjektet:

1 Klon kildekoden fra GitHub
2 Installer nødvendige avhengigheter
3 Kjør skriptet fra terminalen

#### Eksempel på kjøring
Bruk følgende kommando i terminalen for å starte backupen manuelt:


python backup.py --source /data --target /backup