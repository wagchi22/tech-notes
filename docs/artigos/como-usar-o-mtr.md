# Como usar o MTR

<span class="author">Autor: wagchi22</span>
<span class="publish-date">Data: 24 Nov, 2026</span>
[[readingTime]]
[[tag: Redes]][[tag: Desempenho]]

## MTR 

:::tip ✅ Teste
Execute o teste no exato momento de lentidão ou travamentos.<br>
Use cabo Ethernet e com no mínimo 100 pacotes de amostragem.
:::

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

# Testar ambos
mtr -r -4 -n -c 100 reddit.com; mtr -r -6 -n -c 100 reddit.com
```
