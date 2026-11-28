# Cálculo Numérico — UNIFESP

**Instituto de Ciência e Tecnologia (ICT) | 2026.2**

---

## Sobre a disciplina

Este README reúne uma síntese dos conteúdos estudados durante o semestre na disciplina de Cálculo Numérico da Universidade Federal de São Paulo (UNIFESP). A disciplina teve como objetivo compreender e implementar métodos computacionais para obter soluções aproximadas de problemas matemáticos, considerando a precisão, a convergência e as limitações dos algoritmos.

---

## Minha literatura matemática

---

### Método do Gradiente Descendente (Gradient Descent)

O método do gradiente descendente é um algoritmo numérico iterativo utilizado para minimizar funções. Ele é especialmente importante em problemas de otimização, ciência de dados e aprendizado de máquina, nos quais frequentemente precisamos encontrar parâmetros que minimizem uma função de erro.

O princípio do método consiste em percorrer a direção oposta ao gradiente da função, pois o gradiente indica a direção de maior crescimento local. Para uma função diferenciável $f:\mathbb{R}^n\to\mathbb{R}$, a atualização é dada por:

$$
\mathbf{x}_{k+1}=\mathbf{x}_k-\alpha\nabla f(\mathbf{x}_k).
$$

Em que:

- $\mathbf{x}_k$ é a aproximação na iteração atual;
- $\nabla f(\mathbf{x}_k)$ é o vetor das derivadas parciais da função;
- $\alpha>0$ é o tamanho do passo, também chamado de taxa de aprendizagem.

Em uma dimensão, a expressão se reduz a:

$$
x_{k+1}=x_k-\alpha f'(x_k).
$$

A escolha de $\alpha$ influencia diretamente a convergência: passos muito pequenos tornam o processo lento, enquanto passos excessivamente grandes podem produzir oscilações ou divergência.

---

### Exemplo de aplicação

Considere a minimização da função:

$$
f(x)=(x-3)^2.
$$

Sua derivada é $f'(x)=2(x-3)$. Escolhendo $x_0=0$ e $\alpha=0{,}25$, obtemos:

$$
x_1=0-0{,}25\cdot(-6)=1{,}5.
$$

$$
x_2=1{,}5-0{,}25\cdot(-3)=2{,}25.
$$

| Iteração | Aproximação | Valor da função |
| :---: | ---: | ---: |
| 0 | 0 | 9 |
| 1 | 1,5 | 2,25 |
| 2 | 2,25 | 0,5625 |
| 3 | 2,625 | 0,140625 |
| 4 | 2,8125 | 0,03515625 |

As aproximações convergem para $x=3$, ponto de mínimo global da função. Neste exemplo, o erro em relação à solução é reduzido pela metade a cada iteração.

A implementação em Python pode ser realizada da seguinte maneira:

```python
def f(x):
    return (x - 3)**2

def df(x):
    return 2*(x - 3)

x = 0.0
alpha = 0.25
tol = 1e-8

for k in range(100):
    if abs(df(x)) < tol:
        break
    x = x - alpha*df(x)

print(f"Minimizador aproximado: {x:.8f}")
print(f"Valor da função: {f(x):.2e}")
```

---

### Relação com o Cálculo Numérico

O gradiente descendente está diretamente relacionado aos conceitos de aproximações sucessivas, critérios de parada, tolerância e análise de convergência estudados durante o semestre. Diferentemente do método de Newton, ele utiliza apenas derivadas de primeira ordem, dispensando o cálculo da segunda derivada ou da matriz Hessiana.

Na prática, a convergência depende das propriedades da função, da estimativa inicial e do tamanho do passo. Para funções não convexas, o método pode convergir para pontos estacionários que não são mínimos globais. Além disso, a precisão finita do computador pode limitar a qualidade das aproximações.

Uma aplicação importante ocorre no aprendizado de máquina: o gradiente descendente permite ajustar os parâmetros de um modelo para reduzir uma função de perda, como o erro quadrático médio. Dessa forma, o método conecta os fundamentos do Cálculo Numérico à otimização computacional e ao desenvolvimento de modelos de inteligência artificial.

---

## Conteúdos abordados no semestre

---

### 1. Fundamentos e erros computacionais

Estudo dos erros absoluto, relativo e percentual, algarismos significativos, arredondamento, truncamento, propagação de erros e cancelamento numérico. Também foram abordadas as bases binária, octal, decimal e hexadecimal, conversões entre bases, representação de números negativos por complementos, overflow, ponto fixo, ponto flutuante e precisão de máquina.

---

### 2. Zeros de funções e métodos iterativos

Estudo do Teorema do Valor Intermediário e do Teorema de Bolzano como fundamentos do método da bisseção. Foram abordados também a iteração de ponto fixo, o método babilônico para aproximação de raízes quadradas, o método de Newton-Raphson e o método das secantes. A comparação entre os métodos considerou convergência, estimativa inicial, resíduos, tolerâncias e critérios de parada.

---

### 3. Sistemas de equações lineares

Resolução de sistemas na forma $Ax=b$ por métodos diretos e iterativos. Foram estudadas a eliminação de Gauss com pivoteamento parcial, a decomposição LU de Doolittle, a decomposição de Cholesky para matrizes simétricas definidas positivas, o método de Gauss-Seidel e o método SOR (relaxação sucessiva). Também foram analisadas as condições de convergência, o efeito do parâmetro de relaxação e a verificação das soluções por meio do resíduo.

---

### 4. Interpolação numérica

Construção de funções aproximadoras a partir de dados discretos por meio da interpolação polinomial de Lagrange, das diferenças divididas de Newton e das splines lineares, quadráticas e cúbicas. Foram discutidas as diferenças entre interpolação, extrapolação e regressão, o fenômeno de Runge e a influência da distribuição dos nós e do ruído nas medições. Uma das atividades envolveu a reconstrução do perfil de temperatura de uma barra aquecida, utilizando métricas como erro máximo, MAE e RMSE para comparar os interpoladores.

---

### 5. Integração numérica

Aproximação de integrais definidas pelas regras do ponto médio, dos trapézios e de Simpson 1/3. Foram analisados o efeito do refinamento dos subintervalos, a ordem de convergência, a estimativa de erro por Richardson e a integração de dados tabelados.

---

## Ferramentas utilizadas

- **Python** — implementação dos métodos numéricos;
- **NumPy e SciPy** — operações numéricas, álgebra linear e interpolação;
- **Matplotlib** — visualização de resultados e análise de convergência;
- **Pandas** — organização e comparação de resultados;
- **Jupyter Notebook e Google Colab** — desenvolvimento e execução das atividades;
- **GeoGebra** — interpretação geométrica dos métodos.

---

## Considerações finais

Ao longo do semestre, foi possível relacionar conceitos de Cálculo e Álgebra Linear com a programação, desenvolvendo uma compreensão da importância dos métodos numéricos na resolução de problemas científicos e computacionais. O principal aprendizado foi entender que uma aproximação deve ser acompanhada de uma análise de sua precisão, estabilidade e validade, e que a escolha do algoritmo depende das características do problema.

---

## Material da disciplina

Os notebooks de referência das aulas e atividades estão disponíveis no [repositório da disciplina](https://github.com/rjlobosco/unifesp/tree/main).
