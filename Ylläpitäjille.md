# Tietokantapalvelin 
Tietokanta asennetaan samaan koneeseen hallintaohjelman kanssa tai tarvittaessa erilliselle tietokantapalvelimelle. Sovellus on toteutettu `PostgreSQL 16` -version avulla. Palvelimen asennuspaketti saadaan osoitteesta: https://www.enterprisedb.com/downloads/postgres-postgresql-downloads

Jos palvelin asennetaan Linux-alustalle, tarvitaan jakelukohtainen asennus. Esim. `Debian 12`-ohje löytyy osoitteesta: https://docs.vultr.com/how-to-install-postgresql-on-debian-12

## Käyttäjätunnukset
Sovelluksen käyttämistä varten palvelimelle luodaan käyttäjätunnus autolainaus. Sen asetukset ovat seuraavat:
```
-- Role: autolainaus
-- DROP ROLE IF EXISTS autolainaus;

CREATE ROLE autolainaus WITH
  LOGIN
  NOSUPERUSER
  INHERIT
  NOCREATEDB
  NOCREATEROLE
  NOREPLICATION
  NOBYPASSRLS
  ENCRYPTED PASSWORD 'SCRAM-SHA-256$4096:0JY39AHn8pwXaXnPhxVUbA==$qBn13pM483HGKj0BrnPkF30GFXxQ0zrMLqv5I5kNtLo=:TtsBWtolGCLajBPMxh528jXpBHGt73MyPnajf0dXFUY=';

COMMENT ON ROLE autolainaus IS 'Autolainaus-sovellusten käyttäjätunnus autolainaus-tietokantaan.';
```
🎗️ Esimerkissä näkyy salakirjoitettu salasana. Tunnukselle määritellään jokin salasana, joka annetaan myöhemmin hallintaohjelman asetukset valikosta itse sovellukselle, joka tallentaa sen `settings.json`-tiedostoon salattuna. Salausavain on kovakoodattuna sovelluksessa.

## Tietokannan luominen
```
-- Database: autolainaus

-- DROP DATABASE IF EXISTS autolainaus;

CREATE DATABASE autolainaus
    WITH
    OWNER = postgres
    ENCODING = 'WIN1252'
    LC_COLLATE = 'Finnish_Finland.1252'
    LC_CTYPE = 'Finnish_Finland.1252'
    LOCALE_PROVIDER = 'libc'
    TABLESPACE = pg_default
    CONNECTION LIMIT = -1
    IS_TEMPLATE = False;

COMMENT ON DATABASE autolainaus
    IS 'Rasekon auto-osaston ajopäiväkirjasovellus';
```
## Taulujen luominen
Taulujen luominen pitää tehdä käsitemallin mukaissa järjestyksessä. Seuraavat skriptit noudattavat tätä järjestystä.

### Ryhma-taulu
```
-- Table: public.ryhma

-- DROP TABLE IF EXISTS public.ryhma;

CREATE TABLE IF NOT EXISTS public.ryhma
(
    ryhma character varying(50) COLLATE pg_catalog."default" NOT NULL,
    vastuuhenkilo character varying(50) COLLATE pg_catalog."default",
    CONSTRAINT ryhma_pk PRIMARY KEY (ryhma)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS public.ryhma
    OWNER to postgres;

REVOKE ALL ON TABLE public.ryhma FROM autolainaus;

GRANT INSERT, DELETE, UPDATE, SELECT ON TABLE public.ryhma TO autolainaus;

GRANT ALL ON TABLE public.ryhma TO postgres;

COMMENT ON TABLE public.ryhma
    IS 'Opiskelijan luokka';

COMMENT ON COLUMN public.ryhma.ryhma
    IS 'Ryhmän nimi, esim. auto22B tai henkilökunta';

COMMENT ON COLUMN public.ryhma.vastuuhenkilo
    IS 'Vastuuopettaja tai lähiesimies';
```
