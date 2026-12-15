# Cartão Rio Grande ("Rio Grande com você") no seu PC

Esta pasta tem o projeto inteiro e funciona sem a nuvem.

## O que tem aqui
| Arquivo / pasta | Para que serve |
|---|---|
| `app.html` | **O app inteiro** (telas, mapa, notícias, agenda). É aqui que você mexe. |
| `sw.js`, `manifest.webmanifest`, `icon*` | Arquivos do app instalável (PWA). |
| `data/` | Casas de festa (`venues.json`), festas (`festas.json`), Embaixador, rede simulada. |
| `vendor/` | Biblioteca do mapa (Leaflet), já incluída. |
| `build.sh` | Gera a pasta `dist/` a partir do `app.html`. |
| `dist/` | Versão pronta do app, que vai para dentro do APK. |
| `apk/` | Projeto Android (Capacitor) que gera o APK. |
| `server/` | Servidor opcional (Node), sem dependências. |
| `RioGrandeComVoce.apk` | O APK mais recente, pronto para instalar. |

## Programas para instalar
1. **Node.js 20 ou mais novo**: https://nodejs.org
2. **Android Studio**: https://developer.android.com/studio. Ele já traz o Java (JDK 17) e o SDK do Android.
3. **No Windows, o Git for Windows** (https://git-scm.com), para ter o **Git Bash**. Os scripts (`build.sh`, `npm run sync`) usam comandos de Linux, então no Windows rode tudo pelo **Git Bash** ou pelo **WSL**. Não use o PowerShell.
4. Um editor: **VS Code** (https://code.visualstudio.com) é o mais simples.

## Ver o app no navegador (sem gerar APK)
```
./build.sh
cd dist
npx serve .
```
Abra o endereço que aparecer, por exemplo http://localhost:3000.

Para ver como no celular, use o Chrome: aperte F12 e depois Ctrl+Shift+M.

Atenção: no navegador do PC, as notícias da prefeitura podem não carregar por bloqueio de CORS. No APK elas funcionam, porque o app usa o CapacitorHttp.

## Gerar o APK
Na primeira vez:
```
cd apk
npm install
```
O `npm install` cria a pasta `node_modules`, que não vem no zip.

Também na primeira vez, crie o arquivo `apk/android/local.properties` com o caminho do SDK do Android. O Android Studio mostra esse caminho em *Settings → Android SDK*. Exemplos:
- Windows: `sdk.dir=C\:\\Users\\SEU_USUARIO\\AppData\\Local\\Android\\Sdk`
- Linux: `sdk.dir=/home/SEU_USUARIO/Android/Sdk`
- Mac: `sdk.dir=/Users/SEU_USUARIO/Library/Android/sdk`

O Android Studio também cria esse arquivo sozinho se você abrir a pasta `apk/android` nele.

Toda vez que mudar o `app.html`:
```
./build.sh
cd apk
npm run sync
cd android
./gradlew assembleDebug
```
No Windows, pelo Git Bash, o último comando também é `./gradlew assembleDebug`. Em outro terminal, use `gradlew.bat assembleDebug`.

O APK sai em `apk/android/app/build/outputs/apk/debug/app-debug.apk`. Para instalar no celular, copie esse arquivo para o celular e abra, ou ligue o celular no cabo e rode `adb install -r app-debug.apk`.

Outra opção é abrir a pasta `apk/android` no Android Studio e apertar o botão ▶ com o celular conectado.

## Servidor (opcional)
```
cd server
cp .env.example .env
node server.js
node --test test/*.test.js
```
Os comandos fazem, na ordem:
1. `cp .env.example .env`: cria o seu arquivo de configuração. Preencha só o que for usar.
2. `node server.js`: liga o servidor. Ele também mostra o app em http://localhost:8787.
3. `node --test test/*.test.js`: roda os 74 testes.

Nunca coloque o `.env` (tokens e senhas) no Git.

## Usar Git no PC (recomendado)
```
git init
git add .
git commit -m "Projeto Cartão Rio Grande"
```
Se quiser guardar no GitHub, crie um repositório novo (de preferência **privado**) e siga as instruções que o GitHub mostrar.

Atenção: o app busca as festas em `data/festas.json` neste repositório (`kingvampr/rio-grande-com-voce`, branch `main`). Se mudar de repositório, gere o app com o endereço novo:
```
FESTAS_URL=https://raw.githubusercontent.com/SEU_USUARIO/SEU_REPO/main/data/festas.json ./build.sh
```

## Regras do projeto
- Só dados de fontes reais, sempre com o link. Nada inventado.
- Só entram festas com data confirmada e com a fonte.
- Não copiar dados do GPS da Mobilibus/Bus2 nem do Google Maps.
- Segredos (tokens) ficam só no `.env`.
