Pașii pentru a începe:

1. Faceți **un fork** al repository-ului principal
2. Faceți o clonă a repositoryului vostru pe sitemul local
3. Adăugați pe lângă repository-ul vostru și repository-ul principal (cu nume master) ca sursa în git (git remote)
4. Verificați dacă aveți instalat composer (rulați comanda composer în Powershell / bash); instalați composer dacă nu aveți - https://getcomposer.org/download/
5. Verificați dacă aveți toate dependițele cu `symfony check:requirements`
6. Dacă nu este recunoscută comanda "symfony", instalați symofny_cli (binar cu unele și server local) de aici: https://symfony.com/download
7. Repetați punctul 5, instalați pachetele lipsă 
8. Rulați `composer install` din folderul de proiect (creat în urma punctului 3)
9. Rulați `symfony server:start` din folderul de proiect