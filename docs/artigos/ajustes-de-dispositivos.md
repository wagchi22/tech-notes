# Ajustes de dispositivos

<span class="author">Autor: wagchi22</span>
<span class="publish-date">Data: 24 Nov, 2026</span>
[[readingTime]]
[[tag: Ajustes]][[tag: Dispositivos]]
 
## TV LG

:::tip ✅ Referências
[Guia de calibração de TV do RTINGS](https://www.rtings.com/tv/learn/how-to-calibrate-your-tv)
:::

:::info ℹ️ Modo de Imagem HDR
Usar `Vivo` torna a imagem mais brilhante mas bloqueia algumas opções como Mapeamento Dinâmico de Tons em `HGiG` (recomendado para jogos).
:::

- **Energy Saving:** Desativado
- **HDMI Ultra HD Deep Color:** Ativado
- **ALLM:** Ativado
- **Just Scan:** Automático
- **Modo de Imagem:** Avançado (Vivo em HDR) 
- **Backlight:** 60 (100 em HDR) 
- **Contraste:** 85 (100 em HDR) 
- **Brilho:** 50
- **Nitidez:** 0
- **Cor:** 50 (70 em HDR) 
- **Tom:** 0
- **Temperatura de cor:** Morno2/W40
- **Gama:** Médio/2.2
- **Nível de Preto:** Automático
- **Gama de Cores:** Automático¹
- **Cor Dinâmica:** Desativado²
- **Contraste Dinâmico:** Desativado²
- **Mapeamento Dinâmico de Tons:** Desativado³
- **Clear White:** Desativado
- **Super Resolução:** Desativado
- **Realce de Contorno:** Desativado
- **Redução de Ruído:** Desativado
- **Redução de Ruído MPEG:** Desativado
- **Motion Eye Care:** Desativado
- **Eye Comfort:** Desativado
- **Cinema Real:** Ativado (automaticamente)
- **Full LED:** Alto
- **TruMotion:** Desativado
- **Modo de Som:** Clear Voice (streaming) Jogos (jogos)

¹ Bloqueado no Vivo em HDR (usa Estendido por padrão)<br>
² Bloqueado no Vivo em HDR (usa Alto por padrão)<br>
³ Bloqueado no Vivo em HDR (usa Ativado por padrão)<br>

## Fire TV

- **Resolução:** Automático
- **Igualar taxa de quadros:** Ativado
- **Intervalo dinâmico:** Adaptável
- **Formato da cor:** Automático

## PS5

:::warning ⚠️ HDR
Nem todos os jogos usam a calibração HDR do console.
:::

- **Resolução:** Automático
- **Faixa RGB:** Automático
- **HDR:** Quando compatível
- **Calibração do HDR:** Quase invisível (1-2) mínimo (3)
- **HDR em jogos:** Teste manualmente

## PC Dell

:::tip ✅ Dicas
Mantenha os drivers atualizados.

[Ajustes avançados para Windows](https://rayenghanmi.github.io/rytunex/)

[O que é Latência DPC](https://www.sweetwater.com/sweetcare/articles/causes-of-dpc-latency-and-how-to-fix-them/)
:::

- **Aprimoramento de áudio do dispositivo:** Voice Clarity
- **Sensibilidade do microfone:** +10.0 dB
- **Aceleração do mouse no Windows e jogos:** Desativado
- **Política de discos externos:** Melhor desempenho
- **Economia de energia MIMO do adaptador Wi-Fi:** Desativado
- **Integridade de memória:** Desativado
- **Plano de energia:** Alto desempenho (consumo levemente maior de energia)
- **Intel Speedstep/C-States:** Desativado (consumo levemente maior de energia)
- **Fastboot:** Automático

## Monitor Dell

- **Tempo de resposta:** Rápido

## iPhone

- **Anti-spam:** [Não Me Perturbe](https://www.naomeperturbe.com.br/) com filtro `Perguntar motivo da ligação`

## Roteador

:::tip ✅ Dicas

[Como configurar SQM no OpenWrt](https://openwrt.org/docs/guide-user/network/traffic-shaping/sqm)

[Entendendo o Wi-Fi 4/5/6/6E/7/8](https://www.wiisfi.com/)

[Posicionando melhor o roteador](https://www.tp-link.com/br/support/faq/455/)

[Ligando os equipamentos direto no modem](https://forum.adrenaline.com.br/threads/problema-serio-com-bufferbloat.692012/post-1075993822)

[Tipos de configuração rede](https://forum.adrenaline.com.br/threads/configuracao-de-roteadores-repetidores-dicas-duvidas-e-configuracoes.682601/)

[Como diagnosticar a rede](como-diagnosticar-a-rede.md)

[Como resolver o Bufferbloat](https://vmia.com.br/o-que-e-bufferbloat-como-resolver/)
:::

- **DNS:** Cloudflare/Google
- **Band Steering:** Desativado
- **Criptografia:** WPA2/WPA3
- **Canal:** Teste manualmente
- **Largura de banda:** 80 MHz (160 MHz ou mais apenas perto do roteador, sem vizinhos ou radares DFS)
- **SQM QoS:** Fq_codel + simplest_tbf.qos (melhor equilíbrio entre controle/velocidade)
