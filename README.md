\# Kodutöö



\## Veebiserver ja rakendusserver



Veebiserver võtab vastu HTTP-päringuid ja edastab veebilehe faile, näiteks HTML-i, pilte ja CSS-faile. Rakendusserver täidab rakenduse loogikat ja töötleb andmeid. Need rollid võivad mõnikord olla samas süsteemis.



\## 404 ja 502 veateated



\*\*404 Not Found\*\* tähendab, et soovitud lehte või faili ei leitud.



\*\*502 Bad Gateway\*\* tähendab, et lüüsi- või puhverserver sai teiselt serverilt vigase vastuse või ei saanud sobivat vastust.

## Ülesanne 3 – GitHub Actions automaatne deploy

Rakenduse automaatne paigaldamine serverisse on seadistatud GitHub Actions abil.

- Rakendus asub GitHubi `app` kaustas.
- GitHub Actions laadib rakenduse serverisse üles.
- Pärast failide üleslaadimist taaskäivitatakse rakendus.
- Pärast deploy'd tehakse API tervisekontroll.

**Rakenduse aadress:** http://polina.193.40.160.3.sslip.io

**Tervisekontroll:** http://polina.193.40.160.3.sslip.io/api/health

Tervisekontrolli tulemus: `{"status":"ok"}`

GitHub Actions töövoog lõppes edukalt.
