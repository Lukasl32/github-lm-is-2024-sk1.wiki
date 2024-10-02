## Základní příkazy
- `git clone`
- `git fetch`
- `git branch`
- `git pull`
- `git push`

## Identifikace na Gitu (uživatelské nastavení a přihlášení)
### Ověření aktuálního nastavení
- `git config user.name`
- `git config user.email`

### Nastavení identifikace pro commity na školních počítačích (úrovně repozitáře)
- `git config user.name "jméno příjmení"`
- `git config user.email "e-mail"`

### Nastavení identifikace pro commity na domácích počítačích (úrovně systému)
- `git config --global user.name "jméno příjmení"`
- `git config --global user.email "e-mail"`

### Zrušení identifikace pro commity na počítači (úrovně systému)
- `git config --global --unset user.name`
- `git config --global --unset user.email`

### Konfigurace pro školní počítače (copy paste)
- `git config --global --unset user.name`
- `git config --global --unset user.email`
- `git config user.name "Lukas Moravec"`
- `git config user.email "lukas.moravec@tul.cz"`
- `git config user.name`
- `git config user.email`

## Git cheet sheet
https://education.github.com/git-cheat-sheet-education.pdf
