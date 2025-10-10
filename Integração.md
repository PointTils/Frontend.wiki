# Conexão local com Docker

Este tutorial explica como configurar seu aplicativo o frontend para se conectar a API que está rodando localmente no Docker, utilizando o IP da sua máquina em vez de `localhost`. Isso é necessário quando você está testando em um dispositivo físico ou emulador.


## 1. Descobrir o IP da sua máquina

Para que o dispositivo físico consiga acessar a API, é necessário usar o IP da máquina que está rodando o Docker.

### Windows

1. Abra o **Prompt de Comando** ou **PowerShell**.
2. Digite o comando:

```bash
ipconfig
```

3. Procure pelo adaptador de rede que você está usando (geralmente `Ethernet` ou `Wi-Fi`).
4. Anote o **IPv4 Address** (por exemplo: `192.168.15.5`).

### MacOS / Linux

1. Abra o terminal.
2. Digite:

```bash
ifconfig
```

ou

```bash
ip addr
```

3. Procure pela interface conectada à sua rede (`en0`, `wlan0`, etc.).
4. Anote o **inet** ou **IPv4** (exemplo: `192.168.0.10`).

## 3. Atualizar a URL da API no .env

No **.env** do frontend, substitua `<ip_address>` pelo IP obtido no passo 1.

> [!IMPORTANT]
> Certifique-se de que seu dispositivo físico esteja conectado à mesma rede que seu computador.


## 4. Testar a conexão

1. npm run start
2. Faça uma requisição de teste para garantir que a comunicação está funcionando.

> [!NOTE]
> Ao alterar o **.env**, sempre é necessário interromper a execução do frontend e rodar novamente.

## 5. Dicas

- Emular no Android Studio, às vezes, requer usar `10.0.2.2` no lugar de `localhost`.

---

# Conexão com AWS

## 1. Atualizar a URL da API no .env

No **.env** do frontend, substitua `<ip_address>` pelo IP de desenvolvimento da AWS.

> [!IMPORTANT]
> Certifique-se de que seu dispositivo físico esteja conectado à mesma rede que seu computador.

## 2. Testar a conexão

1. npm run start
2. Faça uma requisição de teste para garantir que a comunicação está funcionando.

> [!NOTE]
> Ao alterar o **.env**, sempre é necessário interromper a execução do frontend e rodar novamente.


