# Twinkle Tray, édition Blood

Fork natif Windows de Twinkle Tray, écrit en [Blood](https://github.com/anomalyco/blood), sans Electron.
L'application Electron d'origine (`../src`) n'est pas modifiée, hormis le logo passé en rouge.

## Compiler

Prérequis : Blood 0.0.28, LLVM (`clang`, `lld-link`), MSVC Build Tools et le SDK Windows.

```powershell
$env:Path += ";C:\Program Files\LLVM\bin"
blood test
blood build twinkle.main --release -o dist\TwinkleTrayBlood.exe
Copy-Item app.ico dist\
```

`app.ico` doit rester à côté de l'exécutable.

## Ce qui est repris

- Icône de tray, panneau (clic), menu (clic droit)
- Luminosité, contraste, volume des écrans DDC/CI ; luminosité de la dalle d'un portable
- Molette sur l'icône (luminosité de tous les écrans, pas de 2 %) et sur chaque curseur
- Lancement au démarrage, actualisation au branchement d'un écran et après la veille

## Ce qui n'est pas repris

Raccourcis clavier, horaires et position du soleil, détection d'inactivité, capteur de lumière, HDR,
réglages VCP personnalisés, noms et ordre des écrans, curseurs liés, écrans Apple Studio,
thème clair et mica, ligne de commande, mises à jour automatiques, langues autres que le français.
