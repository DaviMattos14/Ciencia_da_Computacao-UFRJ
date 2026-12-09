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
#### A4

#### A5

#### A6

#### A7
#### A8
#### A9
#### A10
#### A11
#### A12
#### A13
#### A14
#### A15
