
# Wiki-sivut koodin dokumentointiin
Sivut tehdään Markdown sivunkuvauskielellä. Niiden tietotyyppi `.md`. Kieli perustuu erikoismerkkien käyttämiseen tekstin muotoiluun. Tärkeimmät tagit ilmenevät seuraavasta taulukosta:

| Tagi | Käyttötarkoitus | Näppäinkomento | Suomi | Englanti |
|---|---|---|---|---|
`#` | Otsikko | `VAIHTO` + `3` | Risuaita | Hash
`*` | Ranskalainen viiva (luettelomerkki)| `VAIHTO` + `'` | Asteriski | Star
`**` | Lihavointi| `VAIHTO` + `'`, VAIHTO` + `'` |  |  |
`_` | Kursivointi | `VAIHTO` + `-` | Alaviiva | Underline
`>` | Kursivointi | `VAIHTO` + `<` | Oikea kulmasulku | Right angle bracket
`:` | Emoji| `VAIHTO` + `.` | Kaksoispiste | Colon
` | Koodi | `VAIHTO` + `´`, `VÄLI`| Grav | Back tick

Kun tarvitaan pidempi koodilohko se tehdään kirjoittamalla 3 back tick -merkkiä ja niiden perään ohjelmointikielen nimi. Kun koodilohko päättyy, sen perään tulee taas 3 back tick -merkkiä. Seuraavassa esimerkissä on Python-koodia:

```python
# Näytetään videokuvaa niin kauan kuin sitä tulee 
    while capture.isOpened():
        ret, frame = capture.read()
        
        # Kun striimi loppuu, poistutaan silmukasta
        if not ret:
            print("Can't receive frames. Exiting ...")
            break
    
        # Määritellään poistumisnäppäin q 
        cv2.imshow(windowName, frame)
        if cv2.waitKey(1) == ord('q'):
            break
    
    # Vapautetaan lopuksi muisti ja tuhotaan ikkuna
    capture.release()
    cv2.destroyAllWindows()

```