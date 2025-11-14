# Virtuaalikoneiden hallinta **PowerShell**-skriptien avulla

VMWare-pohjaisten virtuaalikoneiden hallintaan voi käyttää Powershell-moduulia `vmx-toolkit`. Sen tiedot selviävät [Githubista](https://github.com/bottkars/vmxtoolkit/wiki).

Moduuli ladataan seuraavalla komennolla:

```powershell
install-Module vmxtoolkit
```
Latauksen jälkeen moduuli otetaan käyttöön komennolla:

```powershell
Import-Module vmxtoolkit
```
> :bulb: Työasemissa allekirjoittamattomien Powershell-skriptien suoritusta ei ole oletuksen sallittu. Jos asennus valittaa suorituskykyoikeuksista, ne voi muuttaa komennolla `Set-ExecutionPolicy RemoteSigned` ja kuitata muutoksen graafisesta kkäyttöliittymästä `yes`painikkeella.

Asennuksen jälkeen ISE-editorin moduulit pitää päivittää `Refresh`painikkeella. Tämän jälkeen voi valita `vmxtoolkit`-moduulin ja tarkastella sen sisältämiä komentosovelmia (commandlet).

```sql
set "vm_name=osTicket-testi"
set "vm_path=%homepath%\Documents\Virtual Machines\%vm_name%\%vm_name%.vmx"

set "vmrun=%programfiles(x86)%\VMware\VMware Workstation\vmrun.exe" 

"%vmrun%" stop "%vm_path%"

rem backup tähän ja varmaan jotain errorlevel-tsekkejä

"%vmrun%" start "%vm_path%"
 ```