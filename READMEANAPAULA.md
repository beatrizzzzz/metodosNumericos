# Métodos Numéricos: Cinco Questões Implementadas e Explicadas

Este repositório reúne as implementações das cinco questões de Métodos Numéricos. Cada seção abaixo segue a mesma ordem da apresentação: **o que o enunciado pede → por que escolhi esse método → como a conta funciona à mão → como o código aplica a regra → como verifiquei o resultado → o que dizer na apresentação**.

---

## Sumário

| # | Tema | Método escolhido | Exemplo | Resultado principal |
|---|------|------------------|---------|---------------------|
| 1 | Raízes de equações | Bisseção | f(x) = 2x² − 1 em [0, 1] | x ≈ 0,707107067 em 21 iterações |
| 2 | Sistemas lineares | Decomposição LU com pivotamento parcial | Sistema 3×3 com x = (1, 2, −1) | x = (1, 2, −1) |
| 3 | Interpolação | Diferenças divididas de Newton | (0,1), (1,3), (2,1), (4,9) | P(x) = x³ − 5x² + 6x + 1 |
| 4 | Ajuste de curvas | Mínimos quadrados, parábola | 5 pontos didáticos | P(x) = 2x² + x + 2, R² ≈ 0,9635 |
| 5 | Integração numérica | Simpson 1/3 composta | ∫₀¹ eˣ dx, n = 4 | S₄ ≈ 1,718318842 |

**Ligação entre as questões:** a Questão 4 reaproveita as funções `fatorar_lu` e `resolver_com_fatores` da Questão 2 para resolver as equações normais.

---

## Como executar

Cada questão tem seu notebook. Abra-o e execute as células em ordem: a primeira mostra o exemplo de aplicação e as seguintes trazem os testes de verificação. É necessário ter Python 3; a Questão 5, por exemplo, usa apenas a biblioteca padrão.

---

## Questão 1: Raízes de equações pelo método da bisseção

Notebook: `Raizes_Bissecao.ipynb`

### Por que a bisseção?

Primeiro procurei um intervalo em que eu pudesse garantir a existência de uma raiz. Escolhi a função 2x² − 1 em [0, 1]. Ela é contínua, vale −1 em zero e 1 em um. Então, pelo teorema do valor intermediário, ela passa por zero nesse intervalo. A bisseção aproveita exatamente essa informação.

A cada passo calculo o ponto médio e uso o **sinal** da função para escolher a metade que ainda contém uma raiz. Assim consigo justificar cada atualização e mostrar como os dois erros evoluem.

**Por que não Newton ou a secante?**

- **Newton** converge mais rápido perto de uma raiz simples, mas exige a derivada e um bom chute inicial. Aqui f′(x) = 4x; começando em 0, a primeira atualização dividiria por zero.
- **Secante** dispensa a derivada, mas pode sair do intervalo inicial.
- **Bisseção** troca velocidade por garantia: como já tenho extremos de sinais opostos, a raiz permanece sempre confinada. O custo é reduzir a largura por um fator fixo de 2 a cada passo.

**Por que uma equação que dá para resolver à mão?** A raiz positiva é 1/√2, o que me dá uma referência independente para testar o programa. A função `bissecao` recebe `f` como argumento e calcula tudo apenas avaliando `f`; a solução conhecida só entra na verificação.

### Duas iterações à mão

Parâmetros do exemplo: `f(x) = 2x² − 1`, intervalo `[0, 1]`, tolerância `1e-6`, limite de `50` iterações.

O código define `anterior = a`, então x₀ = 0 é a referência inicial e o primeiro ponto médio é x₁ = (0 + 1)/2 = 0,5. Essa convenção permite calcular os dois erros já na primeira linha.

| k | a | b | x | f(x) | E abs | E rel |
|---|---|---|---|------|-------|-------|
| 1 | 0 | 1 | 0,5 | −0,5 | 0,5 | 1 (100%) |
| 2 | 0,5 | 1 | 0,75 | +0,125 | 0,25 | 1/3 |
| 3 | 0,5 | 0,75 | 0,625 | −0,21875 | 0,125 | 0,2 |

- **De 0,5 para 0,75:** f(0,5) = −0,5 tem o mesmo sinal de f(0), então o extremo esquerdo passa a 0,5 e o direito continua em 1. O novo ponto médio é 0,75.
- **De 0,75 para 0,625:** f(0,75) = 0,125 é positivo e f(0,5) é negativo, então o intervalo vira [0,5; 0,75] e o ponto médio é 0,625. As aproximações podem mudar de direção; a garantia é que o intervalo encolhe e **continua contendo uma raiz**.

**Legenda da tabela:** `k` conta os passos; `a` e `b` são os extremos usados naquela linha; `x` é o ponto médio; `E abs` é o deslocamento desde a aproximação anterior; `E rel` divide esse deslocamento pelo módulo da aproximação atual. O maior dos dois erros é o valor comparado com a tolerância.

### Decisões do código

| Pergunta | Resposta |
|----------|----------|
| Por que escrever o laço em Python? | O enunciado pede duas medidas de erro por iteração e tratamento próprio para x = 0. O laço torna essas regras visíveis. O `for` vai de 1 até `max_iteracoes` inclusive e retorna antecipadamente quando o critério é satisfeito. |
| Por que duas expressões para o ponto médio? | Em aritmética exata, `a + (b − a)/2` e `(a + b)/2` são iguais. Com extremos de mesmo sinal, a primeira evita somar dois números grandes; com sinais opostos, o código usa a segunda para que `b − a` não exceda a faixa numérica. |
| O que significa `(fa < 0) != (fx < 0)`? | Cada comparação pergunta se o valor é negativo. Se as respostas diferem, f(a) e f(x) têm sinais opostos: mantenho `[a, x]` e faço `b = x`. Caso contrário, mantenho `[x, b]` e atualizo `a` e `fa` juntos. Guardar `fa` evita reavaliar a função no extremo esquerdo. |
| Por que a classe `Iteracao` e a função `mostrar_resultado`? | Cada registro guarda extremos, aproximação e erros do mesmo passo, gravados antes do teste de parada para incluir a última linha. `bissecao` devolve os números completos e `mostrar_resultado` apenas formata, então os testes usam os valores sem arredondamento. O histórico ocupa memória proporcional ao número de passos. |
| O que impede entradas inválidas? | O código exige extremos finitos e ordenados, tolerância positiva e finita, limite inteiro positivo, e verifica os sinais e os valores calculados. A continuidade precisa ser justificada por quem escolhe a função: 1/x muda de sinal em [−1, 1] mas é indefinida em 0; (x − 1)² tem raiz em 1 e sinais iguais em 0 e 2, logo não serve para este teste. |

### Critério de parada

O programa para quando o **maior** dos dois erros é menor ou igual à tolerância. Isso é uma exigência do enunciado: se o maior atende ao limite, os dois atendem. Aqui 0 < x < 1, então dividir o erro absoluto por |x| o aumenta, e o **erro relativo é quem manda** na parada.

**Por que 21 iterações e não 20?**

| Linha | E abs | E rel | Passou em 10⁻⁶? |
|-------|-------|-------|-----------------|
| 20 | 9,53674 × 10⁻⁷ | 1,34870 × 10⁻⁶ | Não (o relativo excede) |
| 21 | 4,76837 × 10⁻⁷ | 6,74349 × 10⁻⁷ | Sim |

Aproximação final: **0,707107067108**. O teto de 50 iterações é apenas um limite de segurança.

**Esses erros medem a distância até a raiz verdadeira?** Não: medem a *mudança entre dois valores consecutivos*. Verificando à parte, a distância a 1/√2 é cerca de **2,86 × 10⁻⁷**. Já |f(x)| mede o resíduo da equação e vale cerca de **8,09 × 10⁻⁷** na última linha.

**Casos especiais**

- **x = 0:** o denominador do erro relativo seria zero; o código registra `None` e usa só o erro absoluto. No teste `f(x) = x − 0,25` em [−1, 1], o primeiro ponto médio é 0, mas f(0) = −0,25 e a busca continua.
- **f(x) = 0:** indica uma raiz na aritmética do programa. Se o critério ainda exceder a tolerância, os dois extremos são fixados nessa raiz, e a variação seguinte vale zero.

**Como demonstrar que o limite funciona:** na célula do exemplo, mude `max_iteracoes` de 50 para 3. A terceira aproximação é 0,625, o maior erro vale 0,2 e o programa informa que **não convergiu** dentro do limite. Volte para 50 e execute de novo. A célula de testes também cobre o caso de igualdade: critério e tolerância valem 0,5 no último passo permitido, e a comparação com `≤` aceita a convergência.

---

## Questão 2: Sistema linear por decomposição LU

O enunciado determina o método: resolver **Ax = b** por decomposição LU, substituição direta e substituição retroativa. Minhas escolhas foram o exemplo numérico, o **pivotamento parcial** e a **separação entre fatorar A e resolver para b**.

"Meu programa transforma um sistema linear em dois sistemas triangulares. Primeiro, elimina os elementos abaixo da diagonal de A e guarda os multiplicadores usados. Depois, usa esses fatores para obter a solução. Vou mostrar de onde sai cada número e conferir a resposta nas equações originais."

### Por que esse sistema?

Três incógnitas permitem mostrar duas etapas de eliminação sem contas longas. Parti de **x = (1, 2, −1)**, escolhi as linhas de A e multipliquei cada uma por esse vetor, obtendo **b = (3, 5, −1)**. Assim a resposta é conhecida para conferir o programa, e o vetor de referência não entra na função que resolve o sistema.

```
2x₁ +  x₂ +  x₃ =  3
 x₁ + 3x₂ + 2x₃ =  5
 x₁ +  x₂ + 4x₃ = −1
```

### De onde vêm L e U?

1. Na primeira coluna, 2 é o maior pivô em módulo.
2. Segunda linha: (1, 3, 2) − 0,5·(2, 1, 1) = **(0, 2,5, 1,5)**.
3. Terceira linha: o multiplicador também é 0,5, e ela vira **(0, 0,5, 3,5)**.
4. Na segunda coluna, o pivô é 2,5 e o multiplicador é 0,5/2,5 = **0,2**.
5. O último coeficiente passa a 3,5 − 0,2 × 1,5 = **3,2**.

Lendo as matrizes por linha:

```
L = [ 1    0    0 ]        U = [ 2   1    1   ]
    [ 0,5  1    0 ]            [ 0   2,5  1,5 ]
    [ 0,5  0,2  1 ]            [ 0   0    3,2 ]
```

U contém o resultado da eliminação; L guarda os multiplicadores abaixo da diagonal e tem diagonal unitária. **Conferência:** a terceira linha de LU é 0,5·(linha 1 de U) + 0,2·(linha 2 de U) + (linha 3 de U) = (1, 1, 4), que é a terceira linha original de A.

### Do sistema à solução

Como não houve troca de linhas, Pb = b. Defino y = Ux.

**Substituição direta (Ly = b), de cima para baixo**

```
y₁ = 3
y₂ = 5 − 0,5 × 3 = 3,5
y₃ = −1 − 0,5 × 3 − 0,2 × 3,5 = −3,2
```

**Substituição retroativa (Ux = y), de baixo para cima**

```
x₃ = −3,2 / 3,2 = −1
x₂ = (3,5 − 1,5 × (−1)) / 2,5 = 2
x₁ = (3 − 2 − (−1)) / 2 = 1
```

**Solução: x = (1, 2, −1).** ✔

### Como explicar o código

Em `fatorar_lu`, `k` identifica a coluna do pivô, `i` percorre as linhas abaixo dele e `j` atualiza os coeficientes à direita. Guardo o multiplicador em L antes de zerar a posição em U. Em `resolver_com_fatores`, percorro as linhas na ordem em que as incógnitas necessárias já são conhecidas. Por fim, calculo Ax com a matriz original e comparo com b.

### Perguntas que podem surgir

**Por que trocar linhas?** Um pivô zero impede a divisão. Mesmo com pivô não nulo, escolher o maior módulo disponível na coluna limita os multiplicadores a módulo 1 durante a etapa, o que ajuda a controlar erros de arredondamento. O código registra a ordem das linhas em `p`. A identidade geral é **PA = LU**, então o lado direito precisa seguir a mesma ordem: **Ly = Pb**.

**Por que trocar só as primeiras k colunas de L?** Elas guardam as operações já realizadas nessas linhas. Ao permutar as equações, os multiplicadores anteriores devem acompanhá-las. A diagonal e as colunas ainda não calculadas mantêm sua estrutura.

**Por que duas funções?** Se b mudar e A continuar a mesma, os fatores são reaproveitados. Para uma matriz densa n × n, fatorar custa ordem **n³** e cada par de substituições custa ordem **n²**.

**Como saber se a resposta está certa?** Substituindo (1, 2, −1) nas três equações obtenho 3, 5 e −1. O notebook calcula o maior valor de |(Ax − b)ᵢ|; um resíduo pequeno mostra que as equações foram satisfeitas com boa precisão. A proximidade da solução verdadeira também depende do **condicionamento** da matriz.

**O que acontece com uma matriz singular?** O código interrompe se o maior pivô disponível tem módulo menor ou igual a um limiar proporcional à escala da matriz. Esse teste pode rejeitar também uma matriz invertível muito próxima de singular na precisão usada, e não distingue sistemas incompatíveis de sistemas com infinitas soluções.

**Por que testar outra matriz?** O exemplo principal facilita a explicação, mas não exige permutação. Por isso há mais dois testes:

1. Um segundo sistema que **força uma troca na segunda etapa** e verifica tanto PA = LU quanto a solução.
2. Um terceiro com **linhas proporcionais**, para verificar a rejeição de uma matriz singular.

---

## Questão 3: Interpolação polinomial de Newton

A questão pede uma expressão e uma curva que passem pelos dados. Como o enunciado deixa os pontos em aberto, escolhi:

**(0, 1), (1, 3), (2, 1), (4, 9)**

Os intervalos têm larguras 1, 1 e 2. Essa irregularidade torna visível por que o denominador de cada diferença precisa usar as abscissas correspondentes.

### Por que Newton em vez de Lagrange?

Os dois métodos produzem o **mesmo polinômio** de grau no máximo 3 para quatro pontos distintos. Escolhi Newton porque:

- a tabela permite reconstruir cada coeficiente a partir da coluna anterior;
- ao acrescentar um ponto ao final, os coeficientes existentes são preservados e basta adicionar um termo à expressão. Na apresentação, isso mostra como cada novo ponto modifica a curva.

### Tabela de diferenças divididas

| x | Ordem 0 (y) | Ordem 1 | Ordem 2 | Ordem 3 |
|---|-------------|---------|---------|---------|
| 0 | **1** | **2** | **−2** | **1** |
| 1 | 3 | −2 | 2 | |
| 2 | 1 | 4 | | |
| 4 | 9 | | | |

Exemplos de conta:

- Ordem 1, última entrada: (9 − 1)/(4 − 2) = 4.
- Ordem 2: (−2 − 2)/(2 − 0) = −2 e (4 − (−2))/(4 − 1) = 2.
- Ordem 3: (2 − (−2))/(4 − 0) = 1.

Cada conta usa a diferença entre dois valores vizinhos da coluna anterior, dividida pela distância entre os **nós extremos** envolvidos.

### Da primeira linha à expressão

Os coeficientes são a primeira entrada de cada coluna: **1, 2, −2, 1**. O termo de ordem k multiplica o coeficiente pelos fatores dos k primeiros nós, então cada termo novo vale zero nos nós anteriores e **preserva os valores já interpolados**.

```
P(x) = 1 + 2x − 2x(x − 1) + x(x − 1)(x − 2)
P(x) = x³ − 5x² + 6x + 1
```

### Como o notebook implementa o método

- **`tabela_newton`** guarda as ordenadas na coluna zero e calcula as demais por laços. Com n pontos produz n(n − 1)/2 diferenças. Os nós precisam ser **distintos** para que nenhum denominador seja zero, e o código verifica isso antes de dividir.
- **`avaliar_newton`** percorre os coeficientes de trás para frente: começa pelo último e, a cada nível, multiplica o acumulador por (x − xₖ) e soma o coeficiente daquele nível. Essa forma aninhada evita reconstruir todos os produtos a cada avaliação.
- As contas com os dados são **racionais exatas**; a conversão para ponto flutuante é usada apenas ao traçar a curva.

### Conferência

O programa verifica separadamente que **P(0) = 1, P(1) = 3, P(2) = 1 e P(4) = 9**, com diferença exatamente zero em cada nó.

**O que significa um valor entre dois pontos?** Em x = 3, P(3) = 27 − 45 + 18 + 1 = **1**. Esse é um valor *interpolado*. A condição de passar pelos quatro pontos determina um único polinômio de grau no máximo 3, mas, sozinha, **não informa o erro** em relação a uma função desconhecida entre os nós.

---

## Questão 4: Ajuste de uma parábola por mínimos quadrados

### Por que escolher o grau 2?

O enunciado permite escolher os dados e ajustar um polinômio de grau 1 ou 2. Construí um exemplo em que as ordenadas diminuem de 8,5 até 2 e depois sobem até 11,5. Uma reta tem inclinação constante; uma parábola representa a **mudança de direção**. Os cinco pontos fornecem mais observações que os três coeficientes desconhecidos.

### De onde vêm os dados

Para ter uma referência verificável, parti de **2 + x + 2x²** nos nós −2, −1, 0, 1, 2 (valores 8, 3, 2, 5, 12) e acrescentei os desvios **0,5; −1; 0; 1; −0,5**. Esses desvios têm soma zero e também somas ponderadas por x e por x² iguais a zero, então a curva de referência satisfaz as equações normais mesmo havendo resíduos individuais. O programa recebe somente os pares resultantes:

| x | −2 | −1 | 0 | 1 | 2 |
|---|----|----|---|---|---|
| y | 8,5 | 2 | 2 | 6 | 11,5 |

### Como os pontos viram um sistema linear

Para cada observação, o modelo prevê a₀ + a₁x + a₂x². Cada linha da matriz X guarda [1, x, x²]; com a = (a₀, a₁, a₂), o produto **Xa** reúne todas as previsões. Minimizamos a soma dos quadrados dos resíduos y − Xa. Igualar a zero as três derivadas em relação aos coeficientes dá Xᵀ(y − Xa) = 0, ou seja, as **equações normais**:

```
XᵀX a = Xᵀy
```

Neste exemplo, Σx = Σx³ = 0, Σx² = 10, Σx⁴ = 34, Σy = 30, Σxy = 10 e Σx²y = 88. O sistema enviado à rotina LU é:

```
 5a₀        + 10a₂ = 30
        10a₁        = 10
10a₀        + 34a₂ = 88
```

### Onde entra o código da Questão 2?

`fatorar_lu` decompõe a matriz XᵀX com pivotamento parcial. Na primeira coluna, o maior módulo é 10, então a rotina troca a primeira e a terceira linhas. `resolver_com_fatores` aplica a permutação ao lado direito e executa as substituições direta e retroativa. Para as colunas 1, x e x² serem independentes (em aritmética exata) bastam **três valores distintos de x**; aqui há cinco.

**Coeficientes obtidos: a₀ = 2, a₁ = 1, a₂ = 2.**

```
P(x) = 2x² + x + 2
```

### De onde veio o R²?

Nos cinco nós, os valores ajustados são 8, 3, 2, 5 e 12. Em x = −1, por exemplo, a observação é 2 e a previsão é 3: o resíduo é −1 e contribui com 1 para a soma dos quadrados.

```
SQ residual = 0,25 + 1 + 0 + 1 + 0,25 = 2,5
Média observada = 6
SQ total = (8,5−6)² + (2−6)² + (2−6)² + (6−6)² + (11,5−6)² = 68,5

R² = 1 − 2,5 / 68,5 ≈ 0,963504
```

Nos pontos utilizados, a parábola explica aproximadamente **96,35%** da variação das ordenadas em torno da média. Essa medida descreve o ajuste aos cinco dados didáticos.

### Como explicar a escolha

Escolhi uma parábola porque os dados mudam de direção. Montei as equações normais para transformar o ajuste em um sistema de três incógnitas e resolvi esse sistema com a LU do item 2. Conferi o resultado pelos resíduos: eles podem ser diferentes de zero em pontos individuais, mas, no mínimo, Xᵀr deve ser zero. O notebook também verifica essa condição.

---

## Questão 5: Integração pela regra de Simpson 1/3 composta

O programa aproxima a integral de **eˣ em [0, 1]**. A função, o intervalo e a escolha de quatro subintervalos reproduzem o exemplo das páginas 31–34 do material da professora (`simpson13.pdf`). A referência analítica é **e − 1**, obtida pela antiderivada de eˣ.

### Por que a regra de Simpson?

A exponencial é suave e tem curvatura em todo o intervalo. Simpson integra uma **parábola interpoladora** em cada grupo de três nós igualmente espaçados, o que representa a curvatura local e ainda permite explicar tudo como uma soma ponderada. Para uma função com quarta derivada contínua, o erro global é de ordem **h⁴**. Como Simpson é uma fórmula de Newton–Cotes, implementei sua versão **composta**, conforme o enunciado.

### Por que quatro subintervalos produzem cinco nós?

O passo é h = (1 − 0)/4 = **0,25** e os nós são 0; 0,25; 0,50; 0,75; 1. O primeiro painel usa os três primeiros nós e o segundo, os três últimos. Cada painel cobre dois subintervalos, por isso **n precisa ser par**. Os dois painéis compartilham o nó 0,50.

Com fᵢ = exp(xᵢ), as contribuições dos painéis são:

```
(h/3)(f₀ + 4f₁ + f₂)   e   (h/3)(f₂ + 4f₃ + f₄)
```

Ao somá-las, o peso de f₂ é **2**, porque esse valor entra uma vez em cada painel. Os pesos 1, 4, 1 de um painel resultam da integração das três funções de base do interpolador quadrático.

### Da fórmula ao resultado

```
S₄ = (0,25/3) [ 1 + 4·exp(0,25) + 2·exp(0,50) + 4·exp(0,75) + e ]
```

| Grandeza | Valor |
|----------|-------|
| Soma ponderada | ≈ 20,61982610 |
| S₄ = soma × 0,25/3 | **1,718318841922** |
| Valor exato (e − 1) | 1,718281828459 |
| Erro (acima do exato) | 0,000037013463 |

Na tabela da aula, ambos aparecem como 1,7183 por causa do arredondamento a quatro casas decimais.

### Como o código aplica a regra

A função `simpson_composta` recebe a integranda, os limites e `n`:

1. Verifica que `n` é inteiro, par e pelo menos 2.
2. Calcula o passo e percorre `n + 1` nós.
3. Testa **primeiro** a condição dos extremos, pois o índice final é par e deve receber peso 1.
4. Entre os nós internos, índices **ímpares** recebem peso 4 e **pares** recebem peso 2.

Avalio a função **uma única vez por nó** e guardo índice, abscissa, valor e peso. Isso evita repetir avaliações nos nós compartilhados e fornece a tabela usada na exposição oral. A função `fsum` acumula as contribuições antes da multiplicação por h/3. O valor exato entra somente depois, na conferência.

### O que muda quando aumentamos n?

| Subintervalos | Aproximação | Erro absoluto | Erro anterior / atual |
|---------------|-------------|---------------|-----------------------|
| 2 | 1,7188611519 | 5,793 × 10⁻⁴ | — |
| 4 | 1,7183188419 | 3,701 × 10⁻⁵ | 15,652 |
| 8 | 1,7182841547 | 2,326 × 10⁻⁶ | 15,911 |
| 16 | 1,7182819741 | 1,456 × 10⁻⁷ | 15,978 |

Dobrar n reduz h à metade, e a razão entre erros sucessivos se aproxima de **2⁴ = 16**, como prevê a ordem da regra.

**Testes de verificação do notebook**

- Rejeita `n = 3` (ímpar).
- Para x³ em [0, 2], a fórmula retorna exatamente **4**: Simpson é exata para polinômios de grau até 3 em nós igualmente espaçados.

Usei o mesmo exemplo da aula para comparar os números do código com os do material. Dividi [0, 1] em quatro subintervalos e apliquei Simpson duas vezes. O ponto central aparece nos dois painéis, o que explica o peso 2. A integral exata me permitiu verificar tanto a aproximação quanto a redução do erro quando refinei a malha.


