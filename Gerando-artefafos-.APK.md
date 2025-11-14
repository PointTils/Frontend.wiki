## Builds com EAS (local)

### 1. Inicialize o build

```bash
eas build --platform android --profile development
```
Ao final do build, baixe e instale o APK no seu dispositivo Android.

> Dependendo do horário, esse processo de build pode demorar até 2 horas.

### 2. Defina as variáveis de ambiente

Na raíz do projeto crie um arquivo `.env` com o mesmo conteúdo do `.env.example`, mas substitua "https://myapi.com" pela URL da API (seja URL de staging ou prodcution).

### 3. Executar servidor

Após o download do APK gerado e as variáveis de ambiente definidas, no seu desktop execute o servidor

```bash
npm run start
```
Com o servidor executando, abra o APK instalado e o servidor deve aparecer listado na tela principal para acesso, caso contrário, basta ler o QR Code apresentado no terminal da IDE.