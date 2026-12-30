# Como diagnosticar a rede

<span class="author">Autor: wagchi22</span>
<span class="publish-date">Data: 24 Nov, 2026</span>
[[readingTime]]
[[tag: Redes]][[tag: Windows]]

## Pathping

:::info ℹ️ Descrição
Teste básico de ping e tracert para descobrir exatamente onde estão ocorrendo perda de pacotes e latência em uma rota de rede.
:::

Execute no terminal:

```powershelll
# Usandao IPv4
pathping -4 google.com

# Usando IPv6
pathping -6 google.com
```

## Netforge

:::info ℹ️ Descrição
Combina várias ferramentas de rede em um único app, roda de forme local e sem precisar de conta ou assinatura.
:::

Baixe o [Netforge](https://www.purple.ai/pt-br/network-multi-tool) e o [Npcap](https://npcap.com/)
