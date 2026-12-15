# plk-planner

Planer ordinacija — jedan fajl (`index.html`) koji radi u pregledaču.

## Informacije (dugme ⓘ pored „Lekari“)

Sve stavke su u folderu **`info`**. Svaki `.txt` fajl je jedna stavka:

- **ime fajla** je naslov u spisku levo
- **tekst u fajlu** se prikazuje desno

Nova stavka: otvori folder `info` → **Add file → Create new file** → upiši ime, npr. `2 Laboratorija.txt` → nalepi tekst → **Commit changes**. Stavka se pojavi u planeru posle ponovnog otvaranja prozora ⓘ.

Redosled: broj na početku imena fajla određuje redosled (`1 …`, `2 …`, `10 …`) i ne prikazuje se u naslovu.

### Pravila za tekst

| Napišeš | Dobiješ |
|---|---|
| `# Naslov` | naslov unutar teksta |
| `- stavka` | stavka u spisku (bullet) |
| `**reč**` | **podebljana reč** |

Prazan red odvaja pasuse i završava spisak.

> Repozitorijum je javan: u `info` idu samo opšte informacije (laboratorije, procedure, brojevi ustanova). Nikad imena pacijenata ni privatni brojevi telefona.
