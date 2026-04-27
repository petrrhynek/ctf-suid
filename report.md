Využil jsem SUID binárku `/usr/bin/syscheck`, která spouští příkaz `date` pomocí funkce system().
Zranitelnost spočívala v závislosti na proměnné PATH, což umožnilo útok typu PATH hijacking.
Vytvořil jsem vlastní binární soubor `date` v uživatelském adresáři a upravil proměnnou PATH tak, aby byl tento adresář prioritní.
Díky SUID bitu se tento falešný příkaz spustil s EUID root a umožnil přečtení souboru `/home/spravce/.flag`.
Oprava spočívá v používání absolutních cest, sanitizaci PATH a omezení použití system() v privilegovaných programech.
