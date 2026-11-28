# Cálculo Numérico — UNIFESP

**Instituto de Ciência e Tecnologia (ICT) | 2026.2**

---

## Sobre a disciplina

Este README reúne uma síntese dos conteúdos estudados durante o semestre na disciplina de Cálculo Numérico da Universidade Federal de São Paulo (UNIFESP). A disciplina teve como objetivo compreender e implementar métodos computacionais para obter soluções aproximadas de problemas matemáticos, considerando a precisão, a convergência e as limitações dos algoritmos.

---

## Minha literatura matemática

---

### O método de Newton aplicado à otimização de funções

A otimização matemática consiste em encontrar os valores das variáveis que minimizam ou maximizam uma função. Esse problema aparece em diversas áreas, como inteligência artificial, engenharia, ciência de dados e pesquisa operacional. Quando não é possível determinar uma solução analítica de maneira conveniente, podemos recorrer a métodos numéricos.

O método de Newton, estudado na disciplina para encontrar raízes de funções, também pode ser utilizado para resolver problemas de otimização. A ideia é encontrar um ponto estacionário de uma função diferenciável, isto é, um ponto em que sua primeira derivada seja igual a zero:

$$
f'(x)=0.
$$

Aplicando Newton-Raphson à função $g(x)=f'(x)$, obtemos a fórmula iterativa:

$$
x_{k+1}=x_k-\frac{f'(x_k)}{f''(x_k)}.
$$

A partir de uma estimativa inicial $x_0$, calculamos aproximações sucessivas até atingir uma tolerância estabelecida. Se o método convergir para um ponto estacionário em que $f''(x)>0$, esse ponto é um mínimo local estrito.

---

### Exemplo de aplicação

Considere o problema de minimizar a função:

$$
f(x)=x^4+x^2.
$$

As duas primeiras derivadas são:

$$
f'(x)=4x^3+2x, \qquad f''(x)=12x^2+2.
$$

Escolhendo $x_0=1$, a primeira iteração fornece:

$$
x_1=1-\frac{6}{14}=\frac{4}{7}\approx 0{,}571429.
$$

O algoritmo pode ser implementado em Python da seguinte forma:

```python
def df(x):
    return 4*x**3 + 2*x

def d2f(x):
    return 12*x**2 + 2

x = 1.0
tol = 1e-8

for k in range(100):
    if abs(df(x)) < tol:
        break
    x = x - df(x) / d2f(x)

print(f"Ponto aproximado: {x:.8f}")
print(f"Resíduo: {abs(df(x)):.2e}")
```

As iterações se aproximam de $x=0$, que é o mínimo global da função, pois $x^4+x^2\geq 0$ para todo $x\in\mathbb{R}$ e $f(0)=0$.

---

### Relação com o Cálculo Numérico

Essa aplicação conecta diretamente os métodos iterativos estudados no semestre à otimização matemática. Assim como na busca de raízes, são necessárias uma estimativa inicial, uma tolerância e uma análise de convergência. O método pode apresentar convergência quadrática nas proximidades de uma solução, sob hipóteses adequadas, mas pode falhar quando a segunda derivada é nula, muito pequena ou quando a estimativa inicial é inadequada.

Em problemas com várias variáveis, a segunda derivada é substituída pela matriz Hessiana, e cada iteração envolve a resolução de um sistema linear. Isso estabelece uma conexão adicional com os métodos de Gauss, LU e Cholesky estudados na disciplina, sendo Cholesky aplicável quando a Hessiana é simétrica definida positiva.

Essa relação mostra como os conteúdos de Cálculo Numérico servem de base para algoritmos de otimização e para o desenvolvimento de modelos computacionais em diversas áreas da matemática aplicada.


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
