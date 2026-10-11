# Pedagog Asistent

**Pedagog Asistent** je desktop aplikacija napravljena u Pythonu i Tkinteru za vođenje dnevnika rada školskog pedagoga. Omogućava jednostavno evidentiranje aktivnosti, organizaciju obaveza i izradu izvještaja.

## Mogućnosti
- Dodavanje, izmjena i brisanje aktivnosti
- Pregled dnevnika po danu, sedmici, mjesecu ili svim unosima
- Pretraga aktivnosti i izvještaj po osobi
- Kreiranje PDF izvještaja
- Podsjetnici za važne obaveze
- Čuvanje zakona i pravilnika uz mogućnost pretrage
- Kanta za smeće sa mogućnošću vraćanja unosa
- Backup i vraćanje podataka

## Tehnologije
- Python 3
- Tkinter / ttk
- JSON
- ReportLab
- pypdf

Podaci se čuvaju lokalno na računaru, bez potrebe za online serverom ili SQL bazom podataka.

## Pokretanje

Potrebna je instalacija Python-a 3.10 ili novijeg.

```bash
pip install reportlab pypdf
python pedagog_asistent_backup_verzija.py
```

## Privatnost

Aplikacija je namijenjena lokalnom radu. Preporučuje se redovno pravljenje sigurnosnih kopija i pažljivo čuvanje podataka, posebno kada sadrže informacije o učenicima.

## Autor

**Pedagog Asistent** – jednostavan alat za lakšu organizaciju i evidenciju
