> **Nome**: Davi dos Santos Mattos            **DRE**: 119133049

## Parte A

#### A1
$$
P (M = m) \binom{N}{m}p^m(1-p)^{N-m}
$$
a) M = 0 (Nenhum transmite)
$$ P(M=0)=(1-p)^N.$$ b) M = 1 (Exatamente um transmite)  
Escolhemos qual dos N transmite; os demais ficam em silêncio:
$$ P(M=1)=Np(1-p)^{N-1}. $$
c) M>= 2 (Dois ou mais transmitem)  
É o complemento dos casos em que zero ou um transmite: $$ P(M\ge 2)=1-(1-p)^N-Np(1-p)^{N-1}. $$
d) $M=0$ corresponde a um slot ocioso
$M=1$, a uma transmissão bem-sucedida
$M\ge2$, a uma colisão.
    
#### A2
Derivando $S(p) = Np(1 - p)^{N-1}$ em relação a $p$ e igualando a zero:

$$S'(p) = N(1 - p)^{N-1} - N(N - 1)p(1 - p)^{N-2} = \\ N(1 - p)^{N-2}\big[(1 - p) - (N - 1)p\big] = N(1 - p)^{N-2}(1 - Np) = 0$$

Logo, $p^* = \frac{1}{N}$ (para $N > 1$). Substituindo em $S(p)$:

$$S\left(\frac{1}{N}\right) = N \cdot \frac{1}{N} \left(1 - \frac{1}{N}\right)^{N-1} = \left(1 - \frac{1}{N}\right)^{N-1}$$
#### A3
Para $N$ grande:

$$\left(1 - \frac{1}{N}\right)^{N-1} = \frac{\left(1 - \frac{1}{N}\right)^N}{1 - \frac{1}{N}} \xrightarrow{N \to \infty} \frac{e^{-1}}{1} = e^{-1} \approx 0,368$$

Mesmo escolhendo a probabilidade ótima $p = 1/N$, a eficiência máxima do slotted ALOHA nunca ultrapassa $1/e \approx 36,8\%$ para populações grandes.
#### A4

a) Fazendo $N \to \infty$, $p \to 0$ com $Np = \lambda$:

$$P(M = k) = \binom{N}{k}\left(\frac{\lambda}{N}\right)^k \left(1 - \frac{\lambda}{N}\right)^{N-k} = \\\frac{N(N-1)\cdots(N-k+1)}{N^k} \frac{\lambda^k}{k!} \left(1 - \frac{\lambda}{N}\right)^N \left(1 - \frac{\lambda}{N}\right)^{-k} \longrightarrow 1 \cdot \frac{\lambda^k}{k!} \cdot e^{-\lambda} \cdot 1\\=\frac{\lambda^k}{k!} \cdot e^{-\lambda}$$
Logo, $M \to \text{Poisson}(\lambda)$.
    
b) $P(M = 0) = e^{-\lambda}$; $P(M = 1) = \lambda e^{-\lambda}$; $P(M \ge 2) = 1 - e^{-\lambda} - \lambda e^{-\lambda} = 1 - (1-\lambda)e^{-\lambda}$.
    
c) Derivando $P(M = 1)$ em $\lambda$: $\frac{d}{d\lambda}(\lambda e^{-\lambda}) = e^{-\lambda}(1 - \lambda) = 0 \implies \lambda^* = 1$.
#### A5

A eficiência é

$$ \eta(\lambda)=\lambda e^{-\lambda}, \qquad \lambda\ge 0. $$

(a) A curva começa em zero ($\eta(0) = 0$), cresce até o máximo em $\lambda=1$ ($e^{-1} \approx 0,368$) e depois decresce, aproximando-se de zero quando $\lambda\to\infty$. O máximo é

$$ \eta(1)=e^{-1}\approx 0{,}368. $$

b) Carga muito pequena. Para $\lambda$ próximo de zero, poucos usuários tentam transmitir. A maioria dos slots fica ociosa, então a eficiência é baixa. ($P(M=0) = e^{-\lambda}$ próximo de 1)

c) Carga muito grande. Muitos usuários tentam transmitir simultaneamente, aumentando as colisões ($P(M \ge 2)$ próximo de 1). A probabilidade de exatamente uma transmissão — $\lambda e^{-\lambda}$ — cai, e a eficiência tende a zero.

#### A6

(a) Como os slots são independentes e cada slot tem sucesso com probabilidade $q = P(M=1)$, observar exatamente $i$ slots não bem-sucedidos antes do próximo sucesso ocorre com probabilidade $P(I = i) = (1 - q)^i q$, para $i = 0, 1, 2, \dots$ (geométrica deslocada).

b) Um ciclo contém $I$ slots sem sucesso e um slot bem-sucedido $E[I] = \frac{1 - q}{q} = \frac{1}{q} - 1$.

c) Cada ciclo tem $1$ slot útil e duração esperada $1 + E[I]$. Logo:
$$\eta_{\text{ALOHA}} = \frac{1}{1 + E[I]} = \frac{1}{1 + \left(\frac{1}{q} - 1\right)} = q = P(M = 1)$$
#### A7

Tomando cada slot como um ciclo de duração $1$, o tempo útil esperado em um ciclo é $1 \cdot P(M = 1) + 0 \cdot P(M \neq 1) = P(M = 1)$. Portanto, 
$$\eta_{\text{ALOHA}}  =\frac{E[\text{sucessos por ciclo}]}{E[\text{slots por ciclo}]} = \frac{P(M=1)}{1} = P(M = 1)$$
#### A8

Num ciclo, um sucesso contribui com uma unidade de tempo útil e dura $1+\beta$. Uma colisão dura $2\beta$, e um slot ocioso dura $\beta$. As probabilidades dos três casos são, respectivamente, $q_1$, $q_c$ e $q_0$.

A eficiência é o tempo útil esperado dividido pela duração esperada do ciclo:
$$
\eta_{\text{CSMA/CD}} = \frac{q_1}{q_1(1 + \beta) + q_c 2\beta + q_0\beta}$$
#### A9
a) Dividindo numerador e denominador da expressão de A8 por $q_1 = e^{-1}$:
   $$\eta_{\text{CSMA/CD}} = \frac{1}{1 + \beta + \frac{2q_c + q_0}{q_1}\beta} =\\ \frac{1}{1 + \beta\left(1 + \frac{2(1 - 2e^{-1}) + e^{-1}}{e^{-1}}\right)} = \\ \frac{1}{1 + \beta(1 + 2e - 4 + 1)} = \frac{1}{1 + (2e - 2)\beta}$$
    
b) Como $2e - 2 \approx 2(2,718) - 2 \approx 3,4$, obtemos $$\eta_{\text{CSMA/CD}} \approx \frac{1}{1 + 3,4\beta}$$    
c) Valores numéricos:
- $\beta = 0,01 \implies \frac{1}{1 + 0,034} \approx 0,967$
- $\beta = 0,05 \implies \frac{1}{1 + 0,170} \approx 0,855$
- $\beta = 0,10 \implies \frac{1}{1 + 0,340} \approx 0,746$

#### A10
$q_1=P(M=1)$, $q_0=P(M=0)$ e $q_c=P(M\ge2)$.
Em cada ciclo, o tempo útil esperado é $q_1$, pois só há transmissão bem-sucedida quando exatamente um usuário transmite. A duração média do ciclo é

$$ E[T] =q_1(1+\beta)+q_c(1+\beta)+q_0\beta. $$

Assim,

$$ \eta_{\text{CSMA}}=\frac{q_1}{E[T]}. $$

Dividindo o numerador e o denominador por $q_1$:

$$ \eta_{\text{CSMA}} =\frac{1}{(1+\beta)+\frac{q_c}{q_1}(1+\beta)+\frac{q_0}{q_1}\beta}. $$

$$\eta_{\text{CSMA}} = \frac{1}{1 + \frac{P(M \ge 2)}{P(M = 1)} + \beta\left(1 + \frac{P(M \ge 2) + P(M = 0)}{P(M = 1)}\right)}$$
#### A11
Com $\lambda = 1$, temos $P(M=0) = P(M=1) = e^{-1}$ e $P(M \ge 2) = 1 - 2e^{-1}$. Substituindo em A10:
Termo independente de $\beta$: $1 + \frac{1 - 2e^{-1}}{e^{-1}} = e - 1 \approx 1,71$
Coeficiente de $\beta$: $1 + \frac{1 - e^{-1}}{e^{-1}} = e \approx 2,72$. Logo, $\eta_{\text{CSMA}} \approx \frac{1}{1,71 + 2,72\beta}$.

$\beta = 0,01 \implies \frac{1}{1,71 + 0,0272} \approx 0,576$
$\beta = 0,05 \implies \frac{1}{1,71 + 0,136} \approx 0,542$
$\beta = 0,10 \implies \frac{1}{1,71 + 0,272} \approx 0,505$
#### A12
Com $\lambda=1$, a eficiência do slotted ALOHA é constante:

$$ \eta_{\text{ALOHA}}=e^{-1}\approx 0{,}368. $$

Usando as aproximações dos A9 e A11:

$$ \eta_{\text{CSMA/CD}}\approx\frac{1}{1+3{,}4\beta}, \qquad \eta_{\text{CSMA}}\approx\frac{1}{1{,}71+2{,}72\beta}. $$

| **Protocolo**     | **β=0,01** | **β=0,05** | **β=0,10** |
| ----------------- | ---------- | ---------- | ---------- |
| **Slotted ALOHA** | $0,368$    | $0,368$    | $0,368$    |
| **CSMA**          | $0,576$    | $0,542$    | $0,505$    |
| **CSMA/CD**       | $0,967$    | $0,855$    | $0,746$    |

O **CSMA/CD** supera o **CSMA** porque, ao detectar colisões, interrompe transmissões colididas rapidamente (desperdiçando apenas $2\beta$ em vez do pacote inteiro $1+\beta$). Ambos superam o **slotted ALOHA** para $\beta$ pequeno porque escutam o canal antes de transmitir (_carrier sense_), evitando grande parte das colisões.
#### A13
$\beta = \frac{d_{\text{prop}}}{d_{\text{trans}}}$ é o atraso de propagação normalizado pelo tempo de transmissão de um pacote. Quando $\beta \to 0$ (pacotes longos ou rede curta), $\eta_{\text{CSMA/CD}} \to 1$. Quando $\beta$ cresce (redes extensas, taxas muito altas ou quadros curtos), o tempo gasto para sondar o canal e detectar colisões torna-se grande em relação ao pacote, derrubando a eficiência.
#### A14
Com tempo de transmissão $T$ e atraso de propagação $d$, redefine-se $\beta = \frac{d}{T}$ (adimensional). Como a eficiência é uma razão de tempos, todas as durações ficam escaladas por $T$ e as fórmulas finais de $\eta$ permanecem exatamente as mesmas.
#### A15
- **Slotted ALOHA:** os usuários transmitem sem escutar o canal. Se ninguém transmite, o slot fica ocioso; se dois ou mais transmitem, ocorre uma colisão e o slot é desperdiçado.
- **CSMA:** antes de transmitir, os usuários escutam o canal. Isso reduz transmissões sobrepostas quando o canal já está ocupado. Ainda podem ocorrer colisões se usuários começarem a transmitir quase ao mesmo tempo, por causa do atraso de propagação.
- **CSMA/CD:** além de escutar, detecta colisões durante a transmissão e aborta o envio imediatamente, reduzindo o desperdício de cada colisão para a escala do atraso de propagação.

## Parte B
#### B1 (P8)
a) Como visto em **A2**, derivando $Np(1-p)^{N-1}$ e igualando a zero, obtém-se $p^* = \frac{1}{N}$.
b) Como visto em **A3**, para $p = 1/N$ e $N \to \infty$, $\left(1 - \frac{1}{N}\right)^{N-1} \to e^{-1} \approx 0,368$.
#### B2 (P9)
Derivando $S(p) = Np(1 - p)^{2(N-1)}$ em relação a $p$:

$$S'(p) = N(1 - p)^{2N-3}\big[(1 - p) - 2(N - 1)p\big] = 0 \\
1 - (2N - 1)p = 0 \\ p^* = \frac{1}{2N - 1}$$

Quando $N \to \infty$, temos $Np^* = \frac{N}{2N-1} \to \frac{1}{2}$ e $(1 - p^*)^{2(N-1)} \to e^{-1}$. Logo, a eficiência máxima é $$\frac{1}{2e} \approx 0,184 \hspace{1cm}(\approx 18,4\%)$$
#### B3 (P10)
a) Vazão média de A: $S_A = p_A(1 - p_B)$. Eficiência total: $\eta = p_A(1 - p_B) + p_B(1 - p_A)$

b) Se $p_A = 2p_B$, então $S_A = 2p_B(1 - p_B)$ e $S_B = p_B(1 - 2p_B)$. A razão é $\frac{S_A}{S_B} = \frac{2(1 - p_B)}{1 - 2p_B} > 2$ (para $p_B > 0$), logo **não** é o dobro. Para que $S_A = 2S_B$, é preciso:
$$p_A(1 - p_B) = 2p_B(1 - p_A) \implies p_A(1 - p_B + 2p_B) = 2p_B \implies p_A = \frac{2p_B}{1 + p_B}$$
c) Para $N$ nós (A com $2p$ e $N-1$ nós com $p$):
- Vazão média de A: $S_A = 2p(1 - p)^{N-1}$
- Vazão média de qualquer outro nó: $S_i = p(1 - 2p)(1 - p)^{N-2}$
#### B4 (P11)

a) Os três primeiros slots precisam não ter sucesso de $A$, e $A$ precisa ter sucesso no quarto:
A probabilidade de A ter sucesso em um slot é $q_A = p(1 - p)^3$. O primeiro sucesso no slot 4 ocorre com probabilidade $(1 - q_A)^3 q_A = \big[1 - p(1 - p)^3\big]^3 p(1 - p)^3$

b) Algum nó ter sucesso no slot 5: $q = 4p(1 - p)^3$.
c) Primeiro sucesso (de qualquer nó) no slot 4: $(1 - q)^3 q = \big[1 - 4p(1 - p)^3\big]^3 \cdot 4p(1 - p)^3$
d) Eficiência do sistema: $\eta = 4p(1 - p)^3$.
#### B5 (P12)
**Slotted ALOHA:** $\eta_{\text{slotted}}(p) = Np(1 - p)^{N-1}$, com pico em $p^* = \frac{1}{N}$:

| $N$ | $p_{\text{slotted}}^*$ | $\eta_{\text{ slotted , max}}$ | $p_{\text{ puro}}^*$ | $\eta_{\text{ puro, max}}$ |
| --: | ---------------------: | -----------------------------: | -------------------: | -------------------------: |
|  10 |                 0,1000 |                         0,3874 |               0,0526 |                     0,1881 |
|  30 |                 0,0333 |                         0,3744 |               0,0169 |                     0,1856 |
|  50 |                 0,0200 |                         0,3715 |               0,0101 |                     0,1850 |
![[Pasted image 20261210131033.png]]
#### B6 (P15)
a) **Não**, pois E e F estão na mesma sub-rede (sub-rede 3). No quadro Ethernet: IP origem = $\text{IP}(E)$, IP destino = $\text{IP}(F)$, MAC origem = $\text{MAC}(E)$, MAC destino = $\text{MAC}(F)$.

b) **Não**, pois B está em outra sub-rede (sub-rede 1); E envia o quadro para o seu roteador padrão R1 (fazendo ARP para R1, se necessário). No quadro Ethernet entregue a R1: IP origem = $\text{IP}(E)$, IP destino = $\text{IP}(B)$, MAC origem = $\text{MAC}(E)$, MAC destino = $\text{MAC}(R1)$.

c)
- **Switch S1 ao receber a requisição ARP de A:** registra a associação $(\text{MAC}(A), \text{porta de } A)$ em sua tabela de encaminhamento e faz _flooding_ (retransmite o broadcast para todas as outras portas, alcançando B e R1).
- **Roteador R1:** recebe a requisição ARP, mas **não** a encaminha para a sub-rede 3 (roteadores não propagam broadcasts de camada 2).
- **Resposta de B:** B **não** precisa enviar uma consulta ARP para descobrir o MAC de A, pois o endereço MAC de A já veio no próprio pacote de requisição ARP.	
- **Switch S1 ao receber a resposta ARP de B:** como já aprendeu a porta de A no passo anterior, S1 encaminha a resposta diretamente apenas para a porta de A (sem _flooding_).
#### B7 (P20)
$$ q=P(\text{exatamente um nó transmite em um slot}) =Np(1-p)^{N-1}. $$

Cada tentativa de disputa termina em sucesso com probabilidade $q$. Seja $X$ o número de slots improdutivos antes de um sucesso. Então $X$ é geométrica deslocada:

$$ P(X=j)=(1-q)^j q,\qquad j=0,1,2,\ldots, $$

e

$$ E[X]=\frac{1-q}{q}=\frac1q-1. $$

Após a disputa bem-sucedida, o canal fica produtivo por $k$ slots. Assim, a eficiência é

$$ \eta=\frac{k}{k+E[X]} =\frac{k}{k+\frac1q-1} =\frac{kq}{1+(k-1)q}, \quad q=Np(1-p)^{N-1}. $$

a) A probabilidade de sucesso em um slot de disputa é $q = Np(1 - p)^{N-1}$. O número esperado de slots improdutivos consecutivos antes de um sucesso é $x = \frac{1 - q}{q}$. Logo:

$$\eta = \frac{k}{k + x} = \frac{k}{k + \frac{1 - q}{q}} = \frac{kq}{kq + 1 - q}$$
Para $N$ e $p$ fixos
$$ \eta(p)= \frac{kNp(1-p)^{N-1}} {1+(k-1)Np(1-p)^{N-1}}. $$
b) Como $\eta$ é estritamente crescente com $q$, maximizar $\eta$ equivale a maximizar $q = Np(1 - p)^{N-1}$, o que ocorre em $p^* = \frac{1}{N}$.

c) Para $p^* = 1/N$ e $N \to \infty$, temos $q \to e^{-1}$. Substituindo em $\eta$:
$$\eta \longrightarrow \frac{k e^{-1}}{k e^{-1} + 1 - e^{-1}} = \frac{k}{k + e - 1}$$
d) Quando o quadro fica muito longo ($k \to \infty$), $\lim_{k \to \infty} \frac{k}{k + e - 1} = 1$. 

Comparação com Ciclos I (Seção 29.6): No modelo de Ciclos I, a eficiência ótima é $\frac{1}{1 + (2e - 1)\beta}$, onde cada slot improdutivo custa $2\beta$. Aqui, o tempo é medido em slots de duração $S$ (equivalente a $\beta = 1/k$) e cada slot improdutivo custa apenas $1$ slot (em vez de $2$), resultando em $\frac{1}{1 + (e - 1)/k}$.