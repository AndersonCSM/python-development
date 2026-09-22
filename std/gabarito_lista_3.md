# Gabarito — Lista 3 (3ª Avaliação)

**PEX0262 – Introdução a Robótica**
**Prof. Cecilio Martins De Sousa Neto — UFERSA — 22/06/2026**

---

## Questão 1

**Enunciado:** Dado o referencial $T$ e sua variação $dT$, determine as variações diferenciais $(dx, dy, dz, \delta_x, \delta_y, \delta_z)$ e o operador diferencial $\Delta$ em relação ao referencial $T$.

### Dados

$$
T = \begin{bmatrix}
1 & 0 & 0 & 5 \\
0 & 0 & 1 & 3 \\
0 & -1 & 0 & 8 \\
0 & 0 & 0 & 1
\end{bmatrix}
\qquad \qquad
dT = \begin{bmatrix}
0 & -0{,}1 & -0{,}1 & 0{,}6 \\
0{,}1 & 0 & 0 & 0{,}5 \\
-0{,}1 & 0 & 0 & -0{,}5 \\
0 & 0 & 0 & 0
\end{bmatrix}
$$

### Passo 1 — Relação fundamental

A relação entre o operador diferencial $\Delta$ e a variação $dT$ é:

$$
dT = \Delta \cdot T
$$

Logo:

$$
\Delta = dT \cdot T^{-1}
$$

### Passo 2 — Calcular $T^{-1}$

Para uma matriz de transformação homogênea $T = \begin{bmatrix} R & p \\ 0 & 1 \end{bmatrix}$, a inversa é:

$$
T^{-1} = \begin{bmatrix} R^T & -R^T p \\ 0 & 1 \end{bmatrix}
$$

**Extraindo $R$ e $p$ de $T$:**

$$
R = \begin{bmatrix}
1 & 0 & 0 \\
0 & 0 & 1 \\
0 & -1 & 0
\end{bmatrix},
\qquad
p = \begin{bmatrix} 5 \\ 3 \\ 8 \end{bmatrix}
$$

**Calculando $R^T$:**

$$
R^T = \begin{bmatrix}
1 & 0 & 0 \\
0 & 0 & -1 \\
0 & 1 & 0
\end{bmatrix}
$$

**Calculando $-R^T p$:**

$$
-R^T p = - \begin{bmatrix} 1 & 0 & 0 \\ 0 & 0 & -1 \\ 0 & 1 & 0 \end{bmatrix} \begin{bmatrix} 5 \\ 3 \\ 8 \end{bmatrix} = - \begin{bmatrix} 5 \\ -8 \\ 3 \end{bmatrix} = \begin{bmatrix} -5 \\ 8 \\ -3 \end{bmatrix}
$$

**Logo:**

$$
T^{-1} = \begin{bmatrix}
1 & 0 & 0 & -5 \\
0 & 0 & -1 & 8 \\
0 & 1 & 0 & -3 \\
0 & 0 & 0 & 1
\end{bmatrix}
$$

### Passo 3 — Calcular $\Delta = dT \cdot T^{-1}$

Efetuando a multiplicação de matrizes:

$$
\Delta = \begin{bmatrix}
0 & -0{,}1 & -0{,}1 & 0{,}6 \\
0{,}1 & 0 & 0 & 0{,}5 \\
-0{,}1 & 0 & 0 & -0{,}5 \\
0 & 0 & 0 & 0
\end{bmatrix}
\cdot
\begin{bmatrix}
1 & 0 & 0 & -5 \\
0 & 0 & -1 & 8 \\
0 & 1 & 0 & -3 \\
0 & 0 & 0 & 1
\end{bmatrix}
$$

Após multiplicar as matrizes linha por coluna:

$$
\Delta = \begin{bmatrix}
0 & -0{,}1 & 0{,}1 & 0{,}1 \\
0{,}1 & 0 & 0 & 0 \\
-0{,}1 & 0 & 0 & 0 \\
0 & 0 & 0 & 0
\end{bmatrix}
$$

### Passo 4 — Extrair as variações diferenciais

O operador diferencial tem a forma geral:

$$
\Delta = \begin{bmatrix}
0 & -\delta_z & \delta_y & dx \\
\delta_z & 0 & -\delta_x & dy \\
-\delta_y & \delta_x & 0 & dz \\
0 & 0 & 0 & 0
\end{bmatrix}
$$

Comparando termo a termo:

- $dx = 0{,}1$
- $dy = 0$
- $dz = 0$
- $\delta_x = 0$
- $\delta_y = 0{,}1$
- $\delta_z = 0{,}1$

---

## Questão 2

**Enunciado:** O referencial $A$ foi submetido a uma translação diferencial $d = [1 \quad 0 \quad 0{,}5]$ e uma rotação diferencial $\delta = [0 \quad 0{,}1 \quad 0]$. Determine o operador diferencial em relação ao referencial $A$.

### Dados

$$
A = \begin{bmatrix}
0 & 0 & 1 & 10 \\
1 & 0 & 1 & 5 \\
0 & 1 & 0 & 0 \\
0 & 0 & 0 & 1
\end{bmatrix}
$$

$$
d = \begin{bmatrix} 1 \\ 0 \\ 0{,}5 \end{bmatrix}, \qquad \delta = \begin{bmatrix} 0 \\ 0{,}1 \\ 0 \end{bmatrix}
$$

### Passo 1 — Construir o operador diferencial no referencial global

$$
{}^{0}\Delta = \begin{bmatrix}
0 & -\delta_z & \delta_y & d_x \\
\delta_z & 0 & -\delta_x & d_y \\
-\delta_y & \delta_x & 0 & d_z \\
0 & 0 & 0 & 0
\end{bmatrix}
= \begin{bmatrix}
0 & 0 & 0{,}1 & 1 \\
0 & 0 & 0 & 0 \\
-0{,}1 & 0 & 0 & 0{,}5 \\
0 & 0 & 0 & 0
\end{bmatrix}
$$

### Passo 2 — Calcular a inversa de $A$ ($A^{-1}$)

Como a matriz $A$ não tem uma submatriz de rotação ortogonal ($A_{2,3} = 1$), a inversa deve ser calculada através da matriz de cofatores para obter $R^{-1}$.

$$
R = \begin{bmatrix}
0 & 0 & 1 \\
1 & 0 & 1 \\
0 & 1 & 0
\end{bmatrix},
\qquad
p = \begin{bmatrix} 10 \\ 5 \\ 0 \end{bmatrix}
$$

A matriz inversa de $R$ é:

$$
R^{-1} = \begin{bmatrix}
-1 & 1 & 0 \\
0 & 0 & 1 \\
1 & 0 & 0
\end{bmatrix}
$$

A posição de translação invertida é dada por $-R^{-1} p$:

$$
-R^{-1} p = - \begin{bmatrix}
-1 & 1 & 0 \\
0 & 0 & 1 \\
1 & 0 & 0
\end{bmatrix}
\begin{bmatrix} 10 \\ 5 \\ 0 \end{bmatrix}
= - \begin{bmatrix} -5 \\ 0 \\ 10 \end{bmatrix}
= \begin{bmatrix} 5 \\ 0 \\ -10 \end{bmatrix}
$$

Portanto, $A^{-1}$ é:

$$
A^{-1} = \begin{bmatrix}
-1 & 1 & 0 & 5 \\
0 & 0 & 1 & 0 \\
1 & 0 & 0 & -10 \\
0 & 0 & 0 & 1
\end{bmatrix}
$$

### Passo 3 — Transformar para o referencial $A$

O operador diferencial em relação a $A$ é:

$$
{}^{A}\Delta = A^{-1} \cdot {}^{0}\Delta \cdot A
$$

**1. Calculando ${}^{0}\Delta \cdot A$:**

$$
{}^{0}\Delta \cdot A = \begin{bmatrix}
0 & 0 & 0{,}1 & 1 \\
0 & 0 & 0 & 0 \\
-0{,}1 & 0 & 0 & 0{,}5 \\
0 & 0 & 0 & 0
\end{bmatrix}
\cdot
\begin{bmatrix}
0 & 0 & 1 & 10 \\
1 & 0 & 1 & 5 \\
0 & 1 & 0 & 0 \\
0 & 0 & 0 & 1
\end{bmatrix}
= \begin{bmatrix}
0 & 0{,}1 & 0 & 1 \\
0 & 0 & 0 & 0 \\
0 & 0 & -0{,}1 & -0{,}5 \\
0 & 0 & 0 & 0
\end{bmatrix}
$$

**2. Calculando $A^{-1} \cdot ({}^{0}\Delta \cdot A)$:**

$$
{}^{A}\Delta = \begin{bmatrix}
-1 & 1 & 0 & 5 \\
0 & 0 & 1 & 0 \\
1 & 0 & 0 & -10 \\
0 & 0 & 0 & 1
\end{bmatrix}
\cdot
\begin{bmatrix}
0 & 0{,}1 & 0 & 1 \\
0 & 0 & 0 & 0 \\
0 & 0 & -0{,}1 & -0{,}5 \\
0 & 0 & 0 & 0
\end{bmatrix}
$$

$$
{}^{A}\Delta = \begin{bmatrix}
0 & -0{,}1 & 0 & -1 \\
0 & 0 & -0{,}1 & -0{,}5 \\
0 & 0{,}1 & 0 & 1 \\
0 & 0 & 0 & 0
\end{bmatrix}
$$

---

## Questão 3

**Enunciado:** Calcule o Jacobiano das três primeiras linhas do manipulador dado pela cinemática direta:

$$
T_H = \begin{bmatrix}
\cos\theta_1 \, (a_4 \cos\theta_2 \cos\theta_3 \cos\theta_4 + a_3 \cos\theta_2 \cos\theta_3 + a_2 \cos\theta_2) \\
\sin\theta_1 \, (a_4 \cos\theta_2 \cos\theta_3 \cos\theta_4 + a_3 \cos\theta_2 \cos\theta_3 + a_2 \cos\theta_2) \\
a_4 \sin\theta_2 \sin\theta_3 \sin\theta_4 + a_3 \sin\theta_2 \sin\theta_3 + a_2 \sin\theta_2 \\
1
\end{bmatrix}
$$

### Passo 1 — O Jacobiano de posição

A matriz $J$ será $3 \times 4$ contendo as derivadas de $p_x, p_y, p_z$ em relação a $\theta_1, \theta_2, \theta_3, \theta_4$.

Para simplificar a notação, usaremos $c_i = \cos\theta_i$ e $s_i = \sin\theta_i$.

As funções de posição são:

$$
\begin{aligned}
p_x &= c_1 \, (a_4 c_2 c_3 c_4 + a_3 c_2 c_3 + a_2 c_2) \\
p_y &= s_1 \, (a_4 c_2 c_3 c_4 + a_3 c_2 c_3 + a_2 c_2) \\
p_z &= a_4 s_2 s_3 s_4 + a_3 s_2 s_3 + a_2 s_2
\end{aligned}
$$

Seja $f(\theta_2, \theta_3, \theta_4) = a_4 c_2 c_3 c_4 + a_3 c_2 c_3 + a_2 c_2$, então:

$$
\begin{aligned}
p_x &= c_1 \cdot f \\
p_y &= s_1 \cdot f
\end{aligned}
$$

### Passo 2 — Derivadas parciais

**Em relação a $\theta_1$:**

$$
\begin{aligned}
\frac{\partial p_x}{\partial \theta_1} &= -s_1 \cdot f = -s_1 \, (a_4 c_2 c_3 c_4 + a_3 c_2 c_3 + a_2 c_2) \\
\frac{\partial p_y}{\partial \theta_1} &=  c_1 \cdot f =  c_1 \, (a_4 c_2 c_3 c_4 + a_3 c_2 c_3 + a_2 c_2) \\
\frac{\partial p_z}{\partial \theta_1} &= 0
\end{aligned}
$$

**Em relação a $\theta_2$:**

$$
\frac{\partial f}{\partial \theta_2} = -a_4 s_2 c_3 c_4 - a_3 s_2 c_3 - a_2 s_2
$$

$$
\begin{aligned}
\frac{\partial p_x}{\partial \theta_2} &= c_1 \, (-a_4 s_2 c_3 c_4 - a_3 s_2 c_3 - a_2 s_2) \\
\frac{\partial p_y}{\partial \theta_2} &= s_1 \, (-a_4 s_2 c_3 c_4 - a_3 s_2 c_3 - a_2 s_2) \\
\frac{\partial p_z}{\partial \theta_2} &= a_4 c_2 s_3 s_4 + a_3 c_2 s_3 + a_2 c_2
\end{aligned}
$$

**Em relação a $\theta_3$:**

$$
\frac{\partial f}{\partial \theta_3} = -a_4 c_2 s_3 c_4 - a_3 c_2 s_3
$$

$$
\begin{aligned}
\frac{\partial p_x}{\partial \theta_3} &= c_1 \, (-a_4 c_2 s_3 c_4 - a_3 c_2 s_3) \\
\frac{\partial p_y}{\partial \theta_3} &= s_1 \, (-a_4 c_2 s_3 c_4 - a_3 c_2 s_3) \\
\frac{\partial p_z}{\partial \theta_3} &= a_4 s_2 c_3 s_4 + a_3 s_2 c_3
\end{aligned}
$$

**Em relação a $\theta_4$:**

$$
\frac{\partial f}{\partial \theta_4} = -a_4 c_2 c_3 s_4
$$

$$
\begin{aligned}
\frac{\partial p_x}{\partial \theta_4} &= c_1 \, (-a_4 c_2 c_3 s_4) \\
\frac{\partial p_y}{\partial \theta_4} &= s_1 \, (-a_4 c_2 c_3 s_4) \\
\frac{\partial p_z}{\partial \theta_4} &= a_4 s_2 s_3 c_4
\end{aligned}
$$

### Resultado do Jacobiano ($3 \times 4$):

As três colunas $J_i = \begin{bmatrix} \frac{\partial p_x}{\partial \theta_i} \\ \frac{\partial p_y}{\partial \theta_i} \\ \frac{\partial p_z}{\partial \theta_i} \end{bmatrix}$ formam a matriz final.

---

## Questão 4

**Enunciado:** Dada a penúltima coluna da equação cinemática direta de um manipulador de Stanford (vetor $\vec{a}$), determine os elementos do Jacobiano das três primeiras linhas.

### Dados

$$
\vec{a} = \begin{bmatrix} a_x \\ a_y \\ a_z \end{bmatrix} = \begin{bmatrix}
c_1 \, (c_2 c_4 c_5 + s_2 c_5) - s_1 s_4 s_5 \\
s_1 \, (c_2 c_4 s_5 + s_2 s_5) + c_1 s_4 s_5 \\
-s_2 c_4 s_5 + c_2 c_5
\end{bmatrix}
$$

O Jacobiano associado a $\vec{a}$ será uma matriz $3 \times 5$ com as derivadas em relação às juntas $(\theta_1, \theta_2, d_3, \theta_4, \theta_5)$.

### Derivadas parciais

**Coluna 1 ($\theta_1$):**
$$
\begin{aligned}
\frac{\partial a_x}{\partial \theta_1} &= -s_1 \, (c_2 c_4 c_5 + s_2 c_5) - c_1 s_4 s_5 \\
\frac{\partial a_y}{\partial \theta_1} &= c_1 \, (c_2 c_4 s_5 + s_2 s_5) - s_1 s_4 s_5 \\
\frac{\partial a_z}{\partial \theta_1} &= 0
\end{aligned}
$$

**Coluna 2 ($\theta_2$):**
$$
\begin{aligned}
\frac{\partial a_x}{\partial \theta_2} &= c_1 \, (-s_2 c_4 c_5 + c_2 c_5) \\
\frac{\partial a_y}{\partial \theta_2} &= s_1 \, (-s_2 c_4 s_5 + c_2 s_5) \\
\frac{\partial a_z}{\partial \theta_2} &= -c_2 c_4 s_5 - s_2 c_5
\end{aligned}
$$

**Coluna 3 ($d_3$):** A junta é prismática, a orientação não muda.
$$
\frac{\partial a_x}{\partial d_3} = 0, \qquad \frac{\partial a_y}{\partial d_3} = 0, \qquad \frac{\partial a_z}{\partial d_3} = 0
$$

**Coluna 4 ($\theta_4$):**
$$
\begin{aligned}
\frac{\partial a_x}{\partial \theta_4} &= c_1 \, (-c_2 s_4 c_5) - s_1 c_4 s_5 \\
\frac{\partial a_y}{\partial \theta_4} &= s_1 \, (-c_2 s_4 s_5) + c_1 c_4 s_5 \\
\frac{\partial a_z}{\partial \theta_4} &= s_2 s_4 s_5
\end{aligned}
$$

**Coluna 5 ($\theta_5$):**
$$
\begin{aligned}
\frac{\partial a_x}{\partial \theta_5} &= c_1 \, (-c_2 c_4 s_5 - s_2 s_5) - s_1 s_4 c_5 \\
\frac{\partial a_y}{\partial \theta_5} &= s_1 \, (c_2 c_4 c_5 + s_2 c_5) + c_1 s_4 c_5 \\
\frac{\partial a_z}{\partial \theta_5} &= -s_2 c_4 c_5 - c_2 s_5
\end{aligned}
$$
