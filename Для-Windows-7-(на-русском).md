# Активация Windows 7
## Активировать этим способом возможно только Профессиональную (Professional) и Корпоративную (Enterprise) редакцию Windows 7!

Открываем powershell от имени администратора:

![powershell](https://github.com/user-attachments/assets/477b397f-6ed8-47c1-8bee-5928bb7e50e3)

Выполняем команды:
```powershell
Set-Location $env:SystemRoot\System32
cscript //nologo slmgr.vbs /ckms > $null
cscript //nologo slmgr.vbs /upk > $null
cscript //nologo slmgr.vbs /cpky > $null
cscript //nologo slmgr.vbs /ipk FJ82H-XT6CR-J8D7P-XQJJ2-GPDD4 > $null # 7 Professional
cscript //nologo slmgr.vbs /ipk 33PXH-7Y6KF-2VJC9-XBBR8-HVTHH > $null # 7 Enterprise
cscript //nologo slmgr.vbs /skms kms.loli.best > $null
cscript //nologo slmgr.vbs /ato
```

# Активация Office 2010 на Windows 7
1. Скачиваем архив https://github.com/ImMALWARE/MalwTool/raw/main/files/Office_2010_Library.zip
2. Распаковываем его в какую-нибудь папку
3. Копируем путь к папке, куда были распакованы файлы из архива

![Nk9nQJW](https://github.com/user-attachments/assets/b9bc08c3-aaea-4aa7-b2ea-710f474aa0cd)

4. Открываем cmd от имени администратора

![9VVHadE](https://github.com/user-attachments/assets/5a373c5d-c37e-42e6-a4ed-07fc8e188510)

5. Пишем `cd`, пробел, вставляем скопированный путь и нажимаем Enter. В моём случае получается так:
```bat
cd "C:\Users\vboxuser\Desktop\library"
```
![SFBZFg5-1](https://github.com/user-attachments/assets/c9a1d2fe-46d6-481c-bb2e-8fe74a95dbe1)

6. Выполняем остальные команды:
```bat
if exist "C:\Program Files\Microsoft Office\Office14\ospp.vbs" (set "folder=C:\Program Files\Microsoft Office\Office14")
if exist "C:\Program Files (x86)\Microsoft Office\Office14\ospp.vbs" (set "folder=C:\Program Files (x86)\Microsoft Office\Office14")
for /f %x in ('dir /b *') do cscript //nologo "%folder%\ospp.vbs" /inslic:%x
cscript //nologo "%folder%\ospp.vbs" /inpkey:VYBBJ-TRJPB-QFQRF-QFT4D-H3GVB >nul
cscript //nologo "%folder%\ospp.vbs" /sethst:kms8.msguides.com >nul
cscript //nologo "%folder%\ospp.vbs" /setprt:1688 >nul
cscript //nologo "%folder%\ospp.vbs" /act
```

# Активация Office 2013 на Windows 7
1. Скачиваем архив https://github.com/ImMALWARE/MalwTool/raw/main/files/Office_2013_Library.zip
2. Распаковываем его в какую-нибудь папку
3. Копируем путь к папке, куда были распакованы файлы из архива

![Nk9nQJW](https://github.com/user-attachments/assets/b9bc08c3-aaea-4aa7-b2ea-710f474aa0cd)

4. Открываем cmd от имени администратора

![9VVHadE](https://github.com/user-attachments/assets/5a373c5d-c37e-42e6-a4ed-07fc8e188510)

5. Пишем `cd`, пробел, вставляем скопированный путь и нажимаем Enter. В моём случае получается так:
```bat
cd "C:\Users\vboxuser\Desktop\library"
```
![SFBZFg5-1](https://github.com/user-attachments/assets/c9a1d2fe-46d6-481c-bb2e-8fe74a95dbe1)

6. Выполняем остальные команды:
```bat
if exist "C:\Program Files\Microsoft Office\Office15\ospp.vbs" (set "folder=C:\Program Files\Microsoft Office\Office15")
if exist "C:\Program Files (x86)\Microsoft Office\Office15\ospp.vbs" (set "folder=C:\Program Files (x86)\Microsoft Office\Office15")
for /f %x in ('dir /b *') do cscript //nologo "%folder%\ospp.vbs" /inslic:%x
cscript //nologo "%folder%\ospp.vbs" /inpkey:YC7DK-G2NP3-2QQC3-J6H88-GVGXT >nul
cscript //nologo "%folder%\ospp.vbs" /sethst:kms8.msguides.com >nul
cscript //nologo "%folder%\ospp.vbs" /setprt:1688 >nul
cscript //nologo "%folder%\ospp.vbs" /act
```

# Активация Office 2016 на Windows 7
1. Открываем cmd от имени администратора

![9VVHadE](https://github.com/user-attachments/assets/5a373c5d-c37e-42e6-a4ed-07fc8e188510)

2. Выполняем команды
```bat
if exist "C:\Program Files\Microsoft Office\Office16\ospp.vbs" (set "folder=C:\Program Files\Microsoft Office\Office16")
if exist "C:\Program Files (x86)\Microsoft Office\Office16\ospp.vbs" (set "folder=C:\Program Files (x86)\Microsoft Office\Office16")
cd %folder%
for /f %x in ('dir /b ..\root\Licenses16\proplusvl_kms*.xrm-ms') do cscript ospp.vbs /inslic:"..\root\Licenses16\%x" >nul
cscript //nologo "%folder%\ospp.vbs" /inpkey:XQNVK-8JYDB-WJ9W3-YJ8YR-WFG99 >nul
cscript //nologo "%folder%\ospp.vbs" /sethst:kms8.msguides.com >nul
cscript //nologo "%folder%\ospp.vbs" /setprt:1688 >nul
cscript //nologo "%folder%\ospp.vbs" /act
```