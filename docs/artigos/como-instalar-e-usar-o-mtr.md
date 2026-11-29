# Como instalar e usar o MTR

Autor <span class="author">wagchi22</span>
Data <span class="publish-date">24 Nov, 2026</span>
Leitura [[readingTime]]
Tags [[tag: rede]] [[tag: desempenho]]

> Artigo rápido de instalação e uso do MTR.

## MTR 

:::tip ✅ Teste
Execute o teste no exato momento de lentidão ou travamentos via cabo Ethernet e com no mínimo 100 pacotes de amostragem.
:::

### Nativo (recomendado)

:::info ℹ️ Linux
Requer Linux ou container para realizar o procedimento.
:::

Para instalar, execute no terminal:

```bash
sudo apt-get update
sudo apt-get install mtr
```

Para usar, execute no terminal:

```bash
# Testar IPv4
mtr -r -4 -n -c 100 reddit.com

# Testar IPv6
mtr -r -6 -n -c 100 reddit.com
```

### WinMTR

[Baixe](https://github.com/leeter/WinMTR-refresh) e execute.

Em opções, desative `Resolve names`.

Teste individualmente marcando `IPv4` ou `IPv6`.

Em `Hosts`, insira um IP para teste e clique em `Start`.
