# Resumo detalhado para a P2 — Redes de Computadores

## Escopo e como usar este guia

O foco é o conteúdo indicado pelo professor: capítulo 3, seções 3.4–3.7; capítulo 4; e capítulo 5 até a seção sobre *count to infinity*, inclusive. A organização abaixo conecta definições, modelos matemáticos e modos de resolução que aparecem nas listas e provas antigas. Nos exercícios quantitativos, identifique primeiro as hipóteses do modelo e as unidades: vários erros vêm de misturar pacotes com bytes, ou uma janela medida em segmentos com outra medida em bytes.

As provas antigas repetem três formatos: justificar afirmações conceituais em frases completas; preencher tabelas passo a passo para protocolos e algoritmos; e derivar fórmulas antes de substituir valores. Em prova, explique o mecanismo e não apenas escreva o resultado. As duas listas adicionais foram consideradas a partir dos PDFs locais: uma sobre timeout/square-root law e outra com exemplos resolvidos de Dijkstra e Bellman-Ford.

---

# 1. Capítulo 3 — Transferência confiável, janelas e TCP

## 1.1 RDT: de ACK/NAK a retransmissão

Um protocolo de transferência confiável (RDT) deve tratar corrupção, perda, duplicação e, conforme o modelo, reordenação. Os mecanismos são cumulativos:

| Versão | Problema considerado | Mecanismo principal |
|---|---|---|
| RDT 1.0 | Canal confiável | Enviar e entregar |
| RDT 2.0 | Dados podem corromper-se | Checksum, ACK e NAK |
| RDT 2.1 | ACK/NAK também podem corromper-se | Número de sequência e reconhecimento de duplicatas |
| RDT 2.2 | Canal pode corromper, sem NAK explícito | ACKs numerados; ACK duplicado indica que o receptor ainda espera o anterior |
| RDT 3.0 | Pacotes ou ACKs podem perder-se | Temporizador e retransmissão após timeout |

### Por que números de sequência são necessários?

No *stop-and-wait*, o emissor transmite um pacote e aguarda uma confirmação. Se um ACK se corromper, o emissor pode retransmitir os dados mesmo que o receptor já os tenha entregue. Com números alternados 0 e 1, o receptor distingue o pacote novo da cópia: entrega dados novos uma única vez e, ao ver uma duplicata, reenvia a confirmação apropriada.

No RDT 2.2, uma confirmação duplicada pode desempenhar o papel de NAK: se o emissor enviou 1 e recebe novamente ACK 0, entende que o receptor ainda não confirmou 1. No RDT 3.0, o timeout também recupera perdas sem depender de um NAK.

### P6 — rastrear a máquina de estados, não apenas narrar

Para resolver um caso de ACK corrompido, escreva, em cada evento: estado do emissor, estado do receptor, número do pacote, integridade e ação. Depois de o receptor entregar o pacote 0 e passar a esperar 1, uma retransmissão válida de 0 é uma duplicata; ela não deve ser entregue uma segunda vez. A resposta correta do receptor precisa confirmar o último pacote aceito (ACK 0), permitindo que o emissor avance.

Se uma variante da máquina responder NAK à duplicata válida e o emissor retransmitir indefinidamente o pacote 0, há um ciclo/deadlock: o emissor aguarda um ACK válido para avançar, enquanto o receptor aguarda o pacote 1. Ao responder, explicite que esse ciclo decorre da regra da variante apresentada; reconhecer e confirmar o último pacote recebido é o tratamento que evita a duplicação e destrava o protocolo.

## 1.2 Números de sequência e o problema da reordenação (P13)

Os números de sequência têm espaço finito e são reutilizados em aritmética modular. Se o canal puder atrasar arbitrariamente um pacote, uma cópia antiga pode permanecer na rede até que o emissor reutilize seu número. Ao chegar, essa cópia pode ser indistinguível de um pacote novo com o mesmo rótulo.

Exemplo com sequência alternada 0/1:

1. O emissor envia `0`; o pacote original sofre grande atraso.
2. Timeout provoca retransmissão de `0`, que chega; o receptor entrega os dados e responde ACK 0.
3. O emissor envia `1`, depois um novo pacote `0`.
4. A cópia antiga de `0` chega quando o receptor espera `0`; se não houver outra proteção, pode ser aceita como nova e duplicar dados.

A garantia de um número de sequência pequeno depende de hipóteses sobre vida máxima do pacote, temporizadores e janela. Sem limite para o atraso/reordenação, nenhum espaço finito, sozinho, consegue distinguir para sempre uma cópia antiga de uma nova com a mesma sequência. Separe “chegar fora de ordem” de “ser duplicata”: um pacote pode ser inédito, mas chegar antes de um anterior.

## 1.3 Utilização, atraso-banda e janela (P15)

Se o pacote tem `L` bits e o enlace transmite a `R` bits/s, seu tempo de serialização é

```text
d_trans = L/R segundos.
```

No *stop-and-wait*, ignorando o tempo de serialização do ACK, o emissor transmite durante `L/R` e espera aproximadamente um RTT:

```text
U_SW = (L/R) / (L/R + RTT)
     = 1 / (1 + RTT·R/L).
```

O produto atraso-banda `RTT·R` é o número de bits que cabem no caminho durante um RTT. Dividido por `L`, estima quantos pacotes cabem no “tubo”.

Com janela fixa de `N` pacotes, enquanto a janela ainda não satura o enlace:

```text
U ≈ min(1, N·(L/R)/(RTT + L/R)).
```

Assim, a janela mínima inteira que garante uma meta `U_alvo` neste modelo é

```text
N ≥ U_alvo · (RTT + L/R)/(L/R).
```

Arredonde para cima. Para utilização plena, a referência é `N ≈ RTT·R/L`, com um ajuste de um pacote dependendo de quando o ciclo é contado; use a expressão exata do enunciado.

**Exemplo no formato de P15:** `RTT = 30 ms`, `R = 1 Gbit/s`, `L = 1500 bytes = 12000 bits`. Então `L/R = 12 μs = 0,012 ms` e `U_SW ≈ 0,012/(30,012) ≈ 0,00040`, ou `0,040%`. Para `U > 0,98`, `N > 0,98·30,012/0,012 ≈ 2450,98`, logo são necessários pelo menos **2451 pacotes**. Confirme se a pergunta exige `>` ou `≥` antes de arredondar.

**Ligação com o capítulo 1:** o gargalo não é necessariamente uma taxa de enlace baixa; um RTT grande em relação à serialização também deixa o emissor ocioso. Essa é a mesma intuição do produto banda-atraso e do dimensionamento de dados em voo.

## 1.4 GBN e Selective Repeat: comportamento e limites (P23)

Uma janela deslizante permite vários pacotes em trânsito:

| Propriedade | Go-Back-N (GBN) clássico | Selective Repeat (SR) |
|---|---|---|
| ACK | Cumulativo | Individual/seletivo |
| Receptor fora de ordem | Descarta; janela de recepção 1 | Armazena dentro da janela |
| Timeout | Um, associado ao pacote mais antigo pendente | Um por pacote pendente |
| Retransmissão | Pacote perdido e posteriores pendentes | Somente pacote(s) não confirmados |
| Custo | Simples, mas pode reenviar dados já recebidos | Mais estado e buffer, menos retransmissões desnecessárias |

Um ACK cumulativo confirma uma faixa contígua: se o receptor ainda espera o pacote 2, receber 3 não permite avançar o ACK cumulativo. Em SR, o pacote 3 pode ser confirmado e armazenado; quando chega 2, a aplicação recebe os dados em ordem. **Armazenar fora de ordem não significa entregar fora de ordem.**

Se o espaço de sequência tem `M` valores (`M = 2^k` para `k` bits), as janelas precisam evitar que uma sequência antiga seja confundida com uma nova após o contador dar a volta:

| Variante | Janelas (em números de sequência) | Condição segura |
|---|---:|---:|
| GBN modificado que aceita e armazena fora de ordem | emissor `N`, receptor `N` | `2N ≤ M`, logo `N ≤ floor(M/2)` |
| GBN padrão, receptor só aceita o próximo em ordem | emissor `N`, receptor `1` | `N + 1 ≤ M`, logo `N ≤ M − 1` |
| SR | emissor `N`, receptor `N` | `2N ≤ M`, logo `N ≤ floor(M/2)` |

No primeiro caso, aceitar e manter pacotes fora de ordem muda uma propriedade importante do GBN e aproxima o receptor de SR; não confunda essa variante com GBN clássico. A condição de SR decorre de exigir que a janela antiga que poderia ser retransmitida e a nova janela de recepção não se sobreponham.

**Roteiro para diagramas de P23:** marque emissor e receptor, escreva a janela de cada um, desenhe os pacotes transmitidos e a ordem de chegada, assinale perdas/ACKs perdidos e avance as janelas somente quando a regra do protocolo permitir. Para provar uma ambiguidade, compare dois cenários em que o receptor vê a mesma sequência de rótulos, mas um pacote é antigo em um cenário e novo no outro.

## 1.5 TCP: fluxo de bytes, ACKs e limite de envio

GBN/SR numeram pacotes em exemplos didáticos; TCP numera **bytes**. O `Sequence Number` de um segmento indica o primeiro byte de dados nele. O `ACK = k` significa “recebi cumulativamente todos os bytes anteriores a `k`; o próximo esperado é `k`”.

Se um segmento começa no byte 100 e carrega 4 bytes, o ACK correspondente após recebê-lo é 104. Se um segmento posterior chega antes, o ACK cumulativo permanece apontando para a lacuna. TCP pode armazenar segmentos fora de ordem e usar SACK; portanto, “ACK cumulativo” não implica “GBN retransmite sempre tudo após a lacuna”.

O volume em voo é limitado por dois mecanismos diferentes:

```text
janela efetiva = min(cwnd, rwnd)
```

- `rwnd` (controle de fluxo): protege o buffer do receptor.
- `cwnd` (controle de congestionamento): limita a carga imposta à rede.

Para converter janela em taxa aproximada, use `throughput ≈ cwnd/RTT`, mantendo unidades consistentes. Se `cwnd` estiver em bytes e RTT em segundos, a taxa sai em bytes/s.

## 1.6 RTT, timeout e probabilidade

Uma amostra `SampleRTT` é uma observação; antes de ser medida, o RTT futuro é incerto. A média estimada é atualizada por uma média móvel exponencialmente ponderada:

```text
EstimatedRTT_n = (1 − α) EstimatedRTT_(n−1) + α SampleRTT_n
```

`α` maior reage mais à amostra recente; `α` menor suaviza mais as variações. A estimativa de desvio usada no TCP também dá mais peso às variações recentes. Uma fórmula didática para o timeout é:

```text
Timeout = EstimatedRTT + 4·DevRTT.
```

Timeout pequeno demais produz retransmissões prematuras de segmentos apenas atrasados; timeout grande demais torna a recuperação de perdas lenta. A ausência de ACK é um indício, não uma prova de perda: o segmento ou o ACK pode estar atrasado.

**Por que aparece o fator 4?** Chebyshev diz `P(|X−μ| ≥ kσ) ≤ 1/k²`. Para `k=4`, o limite bilateral é `1/16 = 6,25%`; a probabilidade unilateral `P(X ≥ μ+4σ)` também é no máximo esse valor por inclusão de eventos. Isso motiva uma margem conservadora, mas não dá a probabilidade exata do RTT ultrapassar o timeout.

**Cuidado matemático:** o `DevRTT` prático é baseado em desvios absolutos, não é exatamente o desvio padrão `σ` de Chebyshev. Diga que Chebyshev motiva “média mais múltiplas medidas de dispersão”; não afirme que a desigualdade prova diretamente a garantia exata do RTO real. Markov, por sua vez, só usa `X ≥ 0` e `E[X]`: `P(X ≥ a) ≤ E[X]/a`, frequentemente um limite frouxo.

**Contas dos exercícios:** com estimativa anterior de `100 ms`, amostra `140 ms` e `α=0,125`, a nova estimativa é `0,875·100 + 0,125·140 = 105 ms`; com `α=0,5`, é `120 ms`, portanto reage mais à amostra nova. Se `E[X]=100 ms`, Markov limita `P(X≥200)≤100/200=0,5` e `P(X≥180)≤100/180=5/9≈55,6%`. Esses limites superiores não são probabilidades exatas; podem ser bastante frouxos.

## 1.7 Controle de congestionamento: Tahoe, Reno e crescimento por ACK

Considere `MSS` em bytes e `W = cwnd/MSS` como janela em segmentos.

### Slow start

No modelo clássico, cada ACK de dados novos aumenta `cwnd` em aproximadamente `1 MSS`. Uma janela com `W` segmentos recebe aproximadamente `W` ACKs por RTT, então a janela cresce de `W` para aproximadamente `2W`: crescimento exponencial por RTT. Apesar do nome, *slow start* pode crescer rapidamente.

### Congestion avoidance / AIMD

O TCP aumenta aproximadamente `1 MSS` por RTT, isto é, aproximadamente `1/W` segmento por ACK. Em bytes:

```text
Δcwnd por ACK ≈ MSS/W = MSS²/cwnd.
```

Se `cwnd = J·MSS`, o aumento é `MSS/J` bytes por ACK. Como há cerca de `J` ACKs em um RTT, o aumento total fica aproximadamente `1 MSS/RTT`.

### Reação a perdas

- **TCP Tahoe:** diante de perda, inclusive três ACKs duplicados, atualiza `ssthresh` para aproximadamente metade da janela e retorna `cwnd` a `1 MSS`, reiniciando *slow start*.
- **TCP Reno:** três ACKs duplicados acionam *fast retransmit* e *fast recovery*, evitando voltar imediatamente a 1 MSS. Em timeout, a reação é mais severa: `ssthresh ≈ cwnd/2`, `cwnd = 1 MSS` e retorna a *slow start*.
- No esquema Reno clássico, ao entrar em *fast recovery*, `cwnd = ssthresh + 3 MSS`; cada ACK duplicado adicional pode inflar temporariamente a janela. Quando chega o ACK que cobre o segmento retransmitido, a janela é deflacionada para o patamar de `ssthresh` e o fluxo continua em *congestion avoidance*.

“Reno corta a janela pela metade” é uma descrição do modelo AIMD após perda por ACKs duplicados, não a sequência exata de todos os valores temporários de `cwnd`. Não misture a máquina de estados de estabelecimento/encerramento (`SYN-SENT`, `ESTABLISHED`, etc.) com os estados de controle de congestionamento (`Slow Start`, `Congestion Avoidance`, `Fast Recovery`).

### P40 — leitura do gráfico e tabela por RTT

Procedimento: (1) identifique os trechos exponenciais e lineares; (2) marque o evento de perda; (3) diferencie três ACKs duplicados de timeout pela reação de `cwnd`; (4) atualize `ssthresh` com a janela imediatamente anterior à perda; (5) registre a fase e qualquer transição dentro do RTT. Na figura dos exercícios locais, a leitura é:

| Rodada/RTT | `cwnd` (MSS) | `ssthresh` (MSS) | Fase/evento |
|---:|---:|---:|---|
| 1 | 1 | 32 | Slow Start |
| 2 | 2 | 32 | Slow Start |
| 3 | 4 | 32 | Slow Start |
| 4 | 8 | 32 | Slow Start |
| 5 | 16 | 32 | Slow Start |
| 6 | 32 | 32 | Atinge limiar; transição para Congestion Avoidance |
| 7 | 33 | 32 | Congestion Avoidance; o 70º segmento é enviado nesta rodada |
| 8 | 34 | 32 | Congestion Avoidance |
| 9 | 35 | 32 | Congestion Avoidance |
| 10 | 36 | 32 | Congestion Avoidance |
| 11 | 37 | 32 | Congestion Avoidance |
| 12 | 38 | 32 | Congestion Avoidance |
| 13 | 39 | 32 | Congestion Avoidance |
| 14 | 40 | 32 | Congestion Avoidance |
| 15 | 41 | 32 | Congestion Avoidance |
| 16 | 42 | 32 | Três ACKs duplicados ao final |
| 17 | 24 | 21 | Fast Recovery (entrada `ssthresh+3`); depois retorna a CA |
| 18 | 25 | 21 | Congestion Avoidance |
| 19 | 26 | 21 | Congestion Avoidance |
| 20 | 27 | 21 | Congestion Avoidance |
| 21 | 28 | 21 | Congestion Avoidance |
| 22 | 29 | 21 | Timeout ao final |
| 23 | 1 | 14 | Slow Start após timeout |
| 24 | 2 | 14 | Slow Start |
| 25 | 4 | 14 | Slow Start |
| 26 | 8 | 14 | Slow Start |

Os valores refletem a convenção do gráfico/exercício: a mudança de fase pode ser marcada no fim de uma rodada ou no início da seguinte, e `cwnd` dentro de *fast recovery* depende do instante da amostragem. Se o enunciado definir outra convenção ou valores no gráfico, siga o gráfico.

Para esta leitura: a perda após a rodada 16 é detectada por três ACKs duplicados, então `ssthresh = 42/2 = 21`, e Reno entra temporariamente com `cwnd = 21+3 = 24`. O timeout após a rodada 22, com `cwnd=29`, produz `ssthresh=floor(29/2)=14` e `cwnd=1`. Se a pergunta contrafactual aplicar Tahoe à perda após a rodada 16, Tahoe também reinicia em 1; com `ssthresh=21`, as rodadas seguintes em *slow start* têm janelas 1, 2, 4, ... . O TCP Tahoe é associado a Van Jacobson e à proposta do fim dos anos 1980; não atribua sua origem a 1980.

## 1.8 Square-root law: derivação, unidades e limites

Suponha Reno em *congestion avoidance*, conexão continuamente ativa, RTT quase constante, aumento de 1 segmento por RTT, redução pela metade após perda e aproximadamente uma perda por ciclo. Seja `Wmax` a janela máxima em segmentos:

1. Um ciclo vai de `Wmax/2` a `Wmax`. Sua janela média é
   `Wmedio ≈ (Wmax/2 + Wmax)/2 = 3Wmax/4`.
2. O crescimento de 1 segmento por RTT dura aproximadamente `Wmax/2` RTTs.
3. Pacotes enviados por ciclo (área do “dente de serra”):
   `Q ≈ (3Wmax/4)(Wmax/2) = 3Wmax²/8`.
4. Com aproximadamente um pacote perdido por ciclo, a fração perdida é
   `p ≈ 1/Q ≈ 8/(3Wmax²)`, então `Wmax ≈ sqrt(8/(3p))`.
5. A vazão média:
   `T ≈ (Wmedio·MSS)/RTT = (MSS/RTT)·sqrt(3/(2p))`.

Logo, com essas hipóteses, `T ∝ MSS/(RTT·sqrt(p))`: quadruplicar `p` reduz a vazão aproximada pela metade. Para uma soma discreta que conte cada janela inteira, pode aparecer a correção de ordem menor `Q = 3Wmax²/8 + 3Wmax/4`; mantenha o termo linear se o item pedir a expressão exata e despreze-o apenas quando o enunciado permitir.

`p` deve ser definido. Com pacotes do mesmo tamanho, fração de pacotes perdidos e fração de bytes correspondentes coincidem; com tamanhos diferentes, não necessariamente. Se o exercício distinguir bytes transmitidos, dados úteis e retransmissões, diga qual denominador está usando. Essa lei é um modelo de Reno, não uma lei universal de toda implementação TCP.

## 1.9 P45/P46 — Reno versus CUBIC em mudanças de capacidade

Em questões gráficas, não tente reconstruir todos os parâmetros internos do CUBIC. Use o modelo do desenho:

- Reno cresce linearmente após a redução, aproximadamente `+1 MSS/RTT`.
- CUBIC usa uma curva cúbica: aproxima-se mais devagar de um máximo anterior e pode acelerar ao sondar acima dele.
- Se a capacidade cai de modo que o novo limite fica em `0,75Wmax`, ambos podem perder ao chegar a esse limite; CUBIC tende a alcançá-lo antes, e a redução multiplicativa no desenho deixa a janela em `0,375Wmax`.
- Se a capacidade aumenta até `1,5Wmax`, Reno leva mais tempo para crescer até o novo limite; CUBIC pode ultrapassar o antigo máximo e sondar mais rapidamente. Após a perda, ambos ficam em `0,75Wmax` no modelo simplificado.

As conclusões sobre “quem perde primeiro” dependem do formato de capacidade e da curva desenhados. Justifique a comparação pelo crescimento linear versus cúbico, não por uma suposta garantia de que CUBIC sempre terá maior taxa em qualquer rede.

---

# 2. Capítulo 4 — Encaminhamento, endereçamento, NAT e SDN

## 2.1 Encaminhamento versus roteamento

- **Encaminhamento (*forwarding*):** decisão local, pacote a pacote, de qual interface/porta de saída usar. É função do plano de dados.
- **Roteamento (*routing*):** cálculo e disseminação das rotas que alimentam as tabelas de encaminhamento. É função do plano de controle.

Uma arquitetura clássica distribui funções de controle entre roteadores. SDN reorganiza o controle em torno de um controlador logicamente centralizado, que instala regras nos elementos do plano de dados. “Logicamente centralizado” não exige um único computador físico nem elimina o encaminhamento nos switches.

## 2.2 Tabelas, CIDR e longest-prefix matching (P8)

Um prefixo CIDR `/n` compara os primeiros `n` bits do destino. Se mais de uma rota combinar, vence o prefixo mais longo (mais específico); se nenhuma rota específica combinar, pode valer a rota padrão `/0`.

**Método para uma tabela binária:**

1. Converta o destino para binário, ou compare octetos e bits em sequência.
2. Para cada entrada, confira somente os bits cobertos pelo prefixo.
3. Entre as correspondências, selecione o maior `/n`.
4. Retorne a interface associada.

Exemplo: destino `146.164.35.10` combina com `146.164.0.0/16` e `146.164.32.0/20`; vence `/20` por ser mais específico. Não escolha a primeira linha que combinar.

Sub-redes agrupam interfaces por prefixo e permitem encaminhamento hierárquico. IPv4 usa endereços de 32 bits; IPv6 usa 128 bits. DHCP atribui parâmetros de configuração, como endereço, máscara, gateway e DNS; NAT não é o protocolo que entrega endereço automaticamente a um host.

## 2.3 Filas e escalonamento (P4)

Em uma matriz de comutação por *slots*, um pacote só pode ser transmitido se a porta de entrada e a saída não estiverem simultaneamente comprometidas com outro pacote no mesmo slot. Pense em cada slot como um emparelhamento sem conflitos entre entradas e saídas.

- Um limite inferior para o número de slots é o maior número de pacotes que precisa sair de uma única entrada ou chegar a uma única saída.
- O limite superior depende da política e do arranjo das filas. Com filas FIFO na entrada, o pacote na cabeça pode bloquear pacotes atrás dele destinados a saídas livres: *head-of-line blocking* (HOL).
- Um escalonamento diferente pode evitar parte desse bloqueio, mas não elimina limites de capacidade física das portas.

No exercício local P4, a construção pede no mínimo 2 slots e admite no máximo 3. Para justificar cada limite, mostre a sequência de transmissões por slot e sinalize as colisões de entrada/saída; não basta citar o número.

## 2.4 NAT/NAPT e conectividade (P19/P20)

O **Network Address Translation (NAT)** reescreve endereços IP ao atravessar a fronteira entre rede privada e externa. Na forma comum de compartilhamento IPv4, o NAPT também traduz portas TCP/UDP e mantém uma tabela de associações. Vários hosts privados podem, assim, compartilhar um IPv4 público.

Utilidades e custos:

- conserva endereços IPv4 públicos;
- oculta a estrutura de endereços internos e permite políticas administrativas;
- dificulta conexões iniciadas de fora, porque uma tradução/porta de destino pode não estar registrada;
- quebra a transparência fim a fim e exige estado de tradução ou mecanismos de travessia.

**Não confunda:** DHCP configura o host; NAT traduz tráfego. IPv6 amplia o espaço de endereçamento, enquanto NAT é uma técnica de tradução/compartilhamento; não são a mesma solução nem o IPv6 substitui firewall.

### P19 — inferir hosts pelo campo Identification

O método do exercício explora a hipótese de que hosts diferentes geram sequências próprias de valores do campo IPv4 Identification e de que o NAT observado não os altera. Agrupar identificadores consecutivos pode sugerir quantos hosts originaram os pacotes; identificadores aleatórios quebram essa correlação. É uma inferência do modelo do problema, não um método geral ou infalível: colisões, políticas de geração, fragmentação, tráfego concorrente e tradução podem invalidar a contagem.

### P20 — comunicação P2P atrás de NAT

Se dois pares estão atrás de NATs e nenhum tem uma associação de porta apropriada, um SYN iniciado externamente pode ser descartado por falta de mapeamento. Soluções típicas: servidor público de relay, encaminhamento de porta configurado ou *hole punching* coordenado. Hole punching depende do comportamento dos NATs e não funciona em toda configuração; não prometa conexão direta universal.

## 2.5 SDN e encaminhamento generalizado (P21–P23)

Uma regra SDN tem a forma:

```text
match (campos do pacote e porta de entrada) → action
```

Campos possíveis incluem porta de entrada, MAC, IP de origem/destino e portas de transporte. A ação pode encaminhar a uma porta, descartar, enviar ao controlador ou reescrever campos. A seleção de regras pode considerar prioridade; por isso, organize regras específicas antes de regras abrangentes e confira sobreposições.

**Como resolver tabelas de fluxo:** escreva uma linha por classe de tráfego que precisa de tratamento diferente; inclua todos os campos que separam as classes; depois verifique, para cada fluxo, qual regra casa e qual ação executa. Não presuma que SDN sempre usa LPM, nem que roteamento SDN exige um único campo: correspondência pode ser em vários campos do cabeçalho.

Vantagens recorrentes nas provas: política programável/flexível, gerenciamento e atualização coordenados, criação de serviços e regras sem depender apenas de configurações locais em cada roteador. Ressalvas: controlador precisa estar disponível e escalável; centralização lógica não significa ausência de falhas ou de distribuição física.

---

# 3. Capítulo 5 — Link state, distance vector e count to infinity

## 3.1 Link state e Dijkstra (P3)

No *link state*, os nós disseminam informações sobre custos de enlaces, de modo que cada roteador possa construir um mapa da topologia. Dijkstra calcula caminhos mínimos a partir de uma origem.

Para cada destino `v` ainda não fixado:

```text
D(v) = min_{u em N'} [D(u) + c(u,v)]
```

`N'` é o conjunto de nós cuja distância mínima desde a origem já foi fixada. Inicialize `D(origem)=0`, vizinhos com custo direto e demais nós com `∞`. A cada iteração:

1. Escolha fora de `N'` o nó com menor custo tentativo.
2. Fixe sua distância e inclua-o em `N'`.
3. Relaxe os enlaces para seus vizinhos: se `D(u)+c(u,v)<D(v)`, atualize `D(v)` e predecessor.
4. Repita até fixar todos os nós alcançáveis.

Dijkstra é guloso porque fixa a menor estimativa disponível a cada passo. A correção depende de custos não negativos; com custos negativos, essa escolha pode falhar.

**Exemplo resolvido da lista de roteamento, origem `A`:** enlaces bidirecionais `A–B=2`, `A–C=5`, `B–C=1`, `B–D=4`, `C–D=2`, `C–E=6` e `D–E=1`.

| Passo | Nó fixado | Atualizações de distâncias tentativas |
|---|---|---|
| Inicial | `A` | `B=2`, `C=5` |
| 1 | `B=2` | `C=min(5,2+1)=3`; `D=2+4=6` |
| 2 | `C=3` | `D=min(6,3+2)=5`; `E=3+6=9` |
| 3 | `D=5` | `E=min(9,5+1)=6` |
| 4 | `E=6` | Concluído |

As distâncias finais são `A=0`, `B=2`, `C=3`, `D=5`, `E=6`. O caminho mínimo até `E` é `A→B→C→D→E`, custo `2+1+2+1=6`. A tabela de encaminhamento de A usa B como próximo salto para todos os demais destinos alcançáveis, pois todos os caminhos mínimos começam por B. Há também um exemplo de outra topologia nas notas; não misture os dois grafos ou seus custos.

## 3.2 Distance vector e Bellman-Ford (P5)

Cada nó `x` mantém uma estimativa de custo para cada destino `y` e troca seu vetor apenas com vizinhos diretos. A atualização é

```text
D_x(y) = min_{v ∈ N(x)} [c(x,v) + D_v(y)].
```

Para cada vizinho candidato, some o custo imediato do enlace `x→v` ao custo anunciado por `v` até `y`; selecione o menor e registre `v` como próximo salto. Se custos mudam, mensagens recebidas podem alterar o vetor; o algoritmo opera de forma distribuída e iterativa.

**Como preencher uma rodada:**

1. Registre os vetores anunciados pelos vizinhos na rodada anterior.
2. Para cada destino, calcule `c(x,v)+D_v(y)` para cada vizinho `v`.
3. Escolha o mínimo e anote o *next hop*.
4. Envie o novo vetor aos vizinhos quando houver mudança.

**Exemplo numérico da lista:** para calcular `D_X(W)`, os vizinhos são `Y` e `Z`; suponha `c(X,Y)=1`, `c(X,Z)=4`, `D_Y(W)=3` e `D_Z(W)=1`. Então `D_X(W)=min(1+3,4+1)=4`, logo X escolhe Y. No grafo, Y chega a W por Z: `Y→Z→W`, custo `2+1=3`; assim, o caminho total `X→Y→Z→W` custa `1+2+1=4`, consistente com a estimativa. O ponto do exercício é combinar custo imediato com *cost-to-go* anunciado pelo vizinho, não escolher necessariamente o vizinho que anunciou a menor distância isolada.

Como contraste, no exemplo de convergência das notas para `x`, aparecem `D_x(z)=2`, `D_x(v)=5`, `D_x(u)=6` via `v` e `D_x(y)=5`. Os valores são de outra topologia: use sempre os custos e anúncios específicos do grafo do enunciado.

## 3.3 Inicialização com infinito (P10)

A inicialização correta para cada nó `x` é `D_x(x)=0`, custo direto conhecido para vizinhos e `∞` para destinos não conhecidos. Sob atualização síncrona pela equação de Bellman-Ford e custos de enlace positivos/não negativos, os caminhos possíveis se propagam progressivamente: após `t` iterações, o nó conhece os melhores caminhos de até `t` enlaces (ou mantém `∞` se ainda não recebeu caminho).

Em um grafo finito com `n` nós, um caminho mínimo pode ser escolhido simples e tem no máximo `n−1` enlaces; portanto, após no máximo `n−1` rodadas síncronas, todos os destinos alcançáveis podem ser conhecidos e o algoritmo estabiliza. Em atualizações assíncronas, o tempo em rodadas não é esse limite; depende da ordem e do atraso das mensagens.

**Esboço de prova por indução:** base: cada nó conhece o custo de caminho com zero enlaces para si e com um enlace para vizinhos. Passo: se os vizinhos já conhecem os melhores caminhos com até `t` enlaces, somar `c(x,v)` e tomar o mínimo permite a `x` representar caminhos com até `t+1` enlaces. Como todo caminho mínimo tem representação simples com no máximo `n−1` enlaces, basta propagar essa informação. `∞` inicial é importante: estimativas não se tornam artificialmente otimistas antes de haver um caminho anunciado.

## 3.4 Count to infinity e poison reverse (P11)

O problema *count to infinity* aparece quando uma rota fica inválida e roteadores continuam anunciando uns aos outros estimativas que dependem, direta ou indiretamente, dessa rota. Cada um acredita que o outro conhece um caminho válido, então o custo anunciado cresce gradualmente até alcançar o valor convencionado como infinito (por exemplo, o limite máximo do protocolo).

**Exemplo clássico:** A alcança o destino `X` diretamente a custo 1; B chega a `X` por A a custo 2, com enlace A–B de custo 1. Se o enlace A–X cai, mas B ainda anuncia custo 2, A pode acreditar que alcança `X` via B a custo 3. B recebe 3 e anuncia custo 4; A pode anunciar 5, e assim por diante. Há uma rota circular A↔B, embora o destino não seja alcançável por esse ciclo.

**Poison reverse (reversão envenenada):** se B aprendeu a rota para `X` via A, B anuncia a A custo `∞` para `X` (mas pode anunciar o custo normal a outros vizinhos). Isso impede que A use B como alternativa para a rota que A originalmente forneceu a B; evita loops de dois nós.

**Limite fundamental:** poison reverse não elimina todos os loops. Em uma cadeia/ciclo com três ou mais roteadores, informações podem circular por rotas que não apontam diretamente de volta ao vizinho receptor; a contagem pode continuar. Portanto, a afirmação “com poison reverse não existe count to infinity” é falsa. Ele reduz certas formas do problema, não garante convergência instantânea em qualquer topologia.

**Para questões com rede desenhada:** mantenha um vetor por nó e uma coluna de próximo salto. Quando um enlace falha ou aumenta de custo, escreva quais anúncios foram enviados, calcule os candidatos por Bellman-Ford e atualize cada nó quando recebe novas informações. Com poison reverse, altere apenas o anúncio enviado ao vizinho através do qual a rota é aprendida; não transforme a tabela local inteira em infinito.

## 3.5 Comparação rápida

| Critério | Link state / Dijkstra | Distance vector / Bellman-Ford |
|---|---|---|
| Informação conhecida | Mapa de custos de enlaces da topologia | Vetores anunciados por vizinhos |
| Troca | Disseminação de estado de enlace | Troca com vizinhos diretos |
| Cálculo | Cada nó calcula caminhos a partir do mapa | Atualização local por custo imediato + estimativa do vizinho |
| Intuição | Escolha gulosa do menor custo tentativo | Programação dinâmica / *cost-to-go* |
| Problema típico | Convergência e consistência do mapa após mudanças | Loops transitórios e *count to infinity* |
| Mitigação discutida | Disseminar mudanças e recalcular | Split horizon/poison reverse ajudam, mas não removem todos os ciclos |

Não confunda algoritmos com protocolos: OSPF é associado a *link state* dentro de um sistema autônomo; RIP usa lógica *distance vector*. BGP é *path vector* inter-AS: anuncia caminhos de sistemas autônomos e políticas, não é simplesmente “Dijkstra para toda a Internet”.

---

# 4. Checklist de revisão e erros que mais custam pontos

1. **Diga o que o ACK significa.** TCP ACK `k` é o próximo byte esperado, não o último byte recebido.
2. **Indique unidade e arredondamento.** Converta bytes para bits antes de dividir por bits/s; janelas inteiras normalmente exigem teto.
3. **Diferencie GBN e SR pelas ações do receptor.** ACK cumulativo, descarte fora de ordem e retransmissão de janela caracterizam GBN clássico; SR confirma e armazena seletivamente.
4. **Não confunda janela de sequência com janela TCP.** Os limites `M−1` e `floor(M/2)` são para espaço cíclico de pacotes; `cwnd` TCP conta bytes.
5. **Separe controle de fluxo de congestionamento.** `rwnd` protege receptor; `cwnd` protege a rede.
6. **Classifique corretamente a perda Reno.** Três ACKs duplicados: retransmissão rápida/fast recovery; timeout: volta a `cwnd=1 MSS` no modelo clássico.
7. **Declare as hipóteses da square-root law.** Um pacote perdido por ciclo, RTT constante, Reno AIMD e tráfego sempre disponível.
8. **Não iguale DevRTT ao desvio padrão.** O fator 4 é uma motivação aproximada, não uma garantia probabilística exata de timeout.
9. **NAT não é DHCP; NAT não é IPv6.** Diferencie as funções e mencione limitações de conexões iniciadas externamente.
10. **LPM escolhe o prefixo mais longo.** Em tabela SDN, use os critérios de *match* fornecidos; não presuma que todo encaminhamento é apenas por destino.
11. **Dijkstra fixa o menor tentativo; Bellman-Ford combina com os vetores dos vizinhos.**
12. **Poison reverse não resolve loops de três ou mais nós.** Dê um contraexemplo conceitual, não apenas “pode falhar”.
13. **Justifique cada V/F.** As provas frequentemente exigem no mínimo duas frases: uma decisão e a razão/correção da afirmação.

## Materiais locais consultados

- [Notas de aula — redes_2026_2_ufrj.pdf](./redes_2026_2_ufrj.pdf)
- [Exercícios resolvidos do capítulo 3 — CAP3_DAVI_S_MATTOS.pdf](./Exercícios/CAP3_DAVI_S_MATTOS.pdf)
- [Exercícios dos capítulos 4 e 5 — CAP4_E_5_DAVI_S_MATTOS.pdf](./Exercícios/CAP4_E_5_DAVI_S_MATTOS.pdf)
- [Exercícios do capítulo 5 — CAP5_DAVI_S_MATTOS.pdf](./Exercícios/CAP5_DAVI_S_MATTOS.pdf)
- [Lista sobre timeout e square-root law](./Exercícios/exercicios_aulas_20_e_22_maio_redes_computadores.pdf)
- [Preparação de Dijkstra e distance vector](./Exercícios/redes_2026_1_preparo_prova_2.pdf)
- Provas locais de 2022/2, 2024/2, 2025/1, 2025/2 e 2026/1, na pasta [Provas](./Provas)
