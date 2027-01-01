# Persoonlijke Doelen

Webapp om persoonlijke doelen bij te houden met een puntensysteem en perioden (week, maand, jaar). Gebouwd voor gebruik op een telefoon, maar werkt ook prima op een tablet of computer.

- **Perioden**: bovenaan staan de **weekdoelen**, daaronder de **maanddoelen**, daaronder de **jaardoelen**. Elk doel krijgt bij het aanmaken een periode via een keuzemenu (Week/Maand/Jaar); in Beheer is dit later nog te wijzigen.
- **Doelen**: kaarten met naam, voortgangsbalk en punten-teller (`5 ⭐`). Tik op *+1 stap* telkens je vordering maakt; bij 100% wordt de teller omgezet in punten en staat het doel weer klaar voor een nieuwe ronde — het doel verdwijnt nooit.
- **Tempo-indicatie (jaardoelen)**: bij een jaardoel zie je hoeveel er nog moeten en hoevel per maand er gemiddeld bij moet om het doel op tijd te halen. Voorbeeld: jaardoel "12 boeken lezen", in november 2 gelezen → "Nog 10 stappen — gemiddeld 5 per maand om op tijd te halen". Achter op schema? De kaart krijgt een rode markering.
- **Niet behaald = blijft staan**: een week-, maand- of jaardoel dat niet behaald is, verdwijnt nergens — je ziet alleen dat het nog niet af is.
- **Punten**: totaal en deze week bovenaan; bij elke behaalde ronde komt het aantal behaalde stappen als punten bij het doel.
- **Terugkijken**: verdiende punten per ronde op een rij, per week in een grafiek, plus tellers voor totaal, deze maand en je beste doel.
- **Beheer** (pincode van 4 cijfers): doelen toevoegen met periode, kleur en aantal stappen; naam aanpassen, periode wijzigen, verwijderen; pincode wijzigen.
- **Back-up**: alle gegevens staan lokaal in de browser van het apparaat. Via Beheer kun je een back-up downloaden en op een ander apparaat terugzetten. Oude back-ups (v1/v2) worden automatisch omgezet: elke behaalde stap telt mee als punten.
- Donkere modus, grote tikdoelen (44px+) en een navigatiebalk onderaan voor op de telefoon.

De hele app is één bestand: `index.html`. Hosten kan met GitHub Pages (Settings → Pages → Deploy from a branch → `main`).