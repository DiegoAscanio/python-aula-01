<style>
    p, li {
        font-size: 14pt;
    }
    code {
        font-size: 10pt;
    }
</style>

# Programação em Python

Prof. Diego Ascânio Santos

Material baseado nas notas de aula do Prof. Guido Pantuza Junior, ambos do Departamento de Computação do CEFET-MG Divinópolis.

---

## Ementa

* Introdução à Python:
  * Interpretadores, entrada/saída, variáveis,
  * Expressões aritméticas e lógicas,
  * Tipos básicos (numéricos, booleanos, string e range)
  * Funções, escopo de variáveis,
  * Comandos de repetição e condição.
* Tipos estruturados:
  * Tuplas, listas, conjuntos e dicionários.
* Programação Orientada ao Objeto
  * Classes, objetos, herança, polimorfismo.
* Bibliotecas Python:
  * Manipulação de arrays, expressões regulares e arquivos.
  * Análise de dados.

---

## Avaliações

* Listas de Exercícios: 40 pontos
* Trabalho 1 - Implementação de um jogo: 20 pontos

---

## Referências

* FORBELLONE, A. L. V.; Eberspacher, H. F. Lógica de programação: A constru-ção de algoritmos e estruturas de dados com aplicações em Python. Pearson, GrupoA, 2022.
* KLOSTERMAN, Sthefen; PRATES, Rubens (ed.). Projetos de ciência de dados com python: abordagem de estudo de caso para a criação de projetos de ciência de dados bem-sucedidos usando python, pandas e scikit - learn. Tradução de Aldir Coe-lho Corrêa da Silva. São Paulo: Novatec, 2019.
* DOWNEY, Allen. Think python. " O'Reilly Media, Inc.", 2012.

* __Python.org (Documentação Oficial)__
  * Fonte oficial da linguagem. Possui tutoriais, especificações e referências. Em inglês, confiável e atualizado.
* __Python.org.br__
  * Semelhante ao anterior.
  * Em português.
* __Real Python (https://realpython.com)__
  * Excelente para tutoriais práticos e aprofundados.
  * Tópicos desde fundamentos até aplicações avançadas (web, data science, automação etc.).

---

## Introdução

### O que é Python?

* Linguagem de programação de alto nível;
* Interpretada, não compilada;
* Foco em legibilidade e produtividade
* Criada em 1991 por Guido van Rossum

### Por que aprender Python?

* Linguagem padrão da ciência de dados, machine learning e inteligência artificial;
* Alta empregabilidade;
* Grande bateria de bibliotecas para diversas áreas;
* Comunidade ativa e colaborativa;
* Integrada a outras linguagens e tecnologias como C/C++, Fortran, APIs, bancos de dados, Excel, etc;
* Fácil de aprender e usar, mesmo para iniciantes.

---

### Desvantagens de Python

* Baixo desempenho (velocidade);
* Até a versão 3.14, sem suporte nativo para multithreading;
* Uso elevado de memória;
* Pouco suporte para mobile/front;
* Ruptura de compatibilidade.

---

#### Desvantagens de desempenho

* Linguagem Interpretada
* Possui tipagem dinâmica
  * O tipo das variáveis é verificado em tempo de execução.
* Gerenciamento automático de memória
  * Toda variável é um objeto.
  * Todo objeto possui diversos parâmetros

Em comparação a C/C++ Python pode ser de 10 até 100 vezes mais lento, dependendo do tipo de aplicação.

---

## Instalando Python no Windows

1. Baixar Python: https://python.org
2. Instalar o Visual Studio Code (VS Code)
  * Adicione Python ao PATH durante a instalação do Python;
3. Instalar extensão Python no VS Code
  * No terminal do próprio VS Code
  * python
4. Verificar instalação: python --version

---

<style scoped>
img {
    display: block;
    margin-left: auto;
    margin-right: auto;
    width: 50%;
}
</style>

## Zen of Python - Os 19 princípios de Tim Peters para um código elegante

![](https://upload.wikimedia.org/wikipedia/commons/f/f4/Zen_Of_Python.png)

---

### 1. A Estética e a Clareza

* **Beautiful is better than ugly:** O código deve ser legível e prazeroso de ler.
* **Explicit is better than implicit:** Não esconda o que o código está fazendo; seja claro.
* **Simple is better than complex:** Se algo pode ser simples, não complique.
* **Complex is better than complicated:** Se a complexidade é necessária, organize-a para não ser confusa.

---

### 2. Estrutura e Densidade

* **Flat is better than nested:** Evite níveis profundos de indentação (muitos `if` dentro de `if`).
* **Sparse is better than dense:** Dê "respiro" ao código; não amontoe tudo em uma linha.
* **Readability counts:** Código é lido muito mais vezes do que é escrito.
* **Special cases aren't special enough to break the rules:** Mantenha a consistência.
* **Although practicality beats purity:** Às vezes, a vida real exige pragmatismo sobre a teoria perfeita.

---

### 3. Gestão de Erros e Ambiguidade
* **Errors should never pass silently:** Não use `except: pass` sem critério.
* **Unless explicitly silenced:** Trate o erro de forma consciente.
* **In the face of ambiguity, refuse the temptation to guess:** Se o resultado é incerto, não tente adivinhar o que o computador fará.
* **There should be one— and preferably only one —obvious way to do it:** Evite criar 10 formas de fazer a mesma tarefa.
* **Although that way may not be obvious at first unless you're Dutch:** Uma brincadeira com Guido van Rossum, o criador (holandês) da linguagem.

---

### 4. Tempo, Espaço e Implementação
* **Now is better than never:** Comece e melhore o código hoje.
* **Although never is often better than *right* now:** Não entregue algo quebrado só pela pressa.
* **If the implementation is hard to explain, it's a bad idea:** Código bom é fácil de descrever.
* **If the implementation is easy to explain, it may be a good idea:** Simplicidade é um forte sinal de design correto.
* **Namespaces are one honking great idea -- let's do more of those!** Use escopos para evitar conflitos de nomes.

---

## PEP

* Python  Enhancement  Proposal
* Proposta de Aprimoramento do Python.
  * São documentos que descrevem:
    * Novos recursos, mudanças de comportamento,
    * Boas práticas ou normas de estilo para o Python.
    * Funcionam como propostas formais de evolução da linguagem, podendo ser aprovadas (e implementadas), rejeitadas ou obsoletas.
    * [https://peps.python.org](https://peps.python.org/)

---

## PEP

* PEP 8: Guia Oficial de Estilo
  * Use 4 espaços por nível de indentação (não use tab).
  * Limite a linha a no máximo 79 caracteres.
  * Linhas em branco.
  * Espaços em expressões e instruções
  * Sem espaços antes de parênteses.
  * Use aspas simples ' ou duplas " de forma consistente.
  * Evite comparações explícitas com True/False, pois são redundantes.
  * Use `is` para comparar com None, e `==` para outros valores.
  * Nomes de variáveis e funções em minúsculas, separados por underscores (snake_case).
  * Nomes de classes em CamelCase.

---

### Programando em Python: O Início

* **Hello, World!**
    ```python
    # Primeiro Programa
    print('Hello, World!')
    ```
* **Hello, Diego!**
    ```python
    nome = 'Diego'
    print('Hello', nome, 'que bom que está presente!')
    ```
---

### Programando em Python: O Início

* **Comentários e Tipagem**
    * `#` para comentários de uma linha.
    * `''' '''` para blocos de strings ou comentários multi-linha.
    * **Tipagem Dinâmica:** Não precisa explicitar o tipo da variável.

---

### f-strings: Moderno e Seguro (RECOMENDADO)

```python
nome = 'Diego'
idade = 40
valor = 123.4567

# Interpolação direta
print(f"{nome} tem {idade} anos.")

# Uso de caracteres de escape (\t para tabulação)
print(f"\t{nome} tem {idade} anos.")

# Formatação numérica (2 casas decimais)
print(f"Valor formatado: {valor:.2f}")
```

---

### f-strings: Alinhamento e Porcentagem

```python
valor = 0.5

print(f"Porcentagem: {valor:.1%}")      # Saída: 50.0%

# Alinhamentos (6 espaços)
print(f"Direita:    {valor:>6}") 
print(f"Centro:     {valor:^6}") 
print(f"Esquerda:   {valor:<6}") 

# Preenchimento com caracteres
print(f"Destaque:   {valor:*^10}")      # Saída: ***0.5****
print(f"Separador:   {valor:-^10}")      # Saída: ---0.5----
```

---

### O Método .format() e Quebras de Linha
#### Alternativa ao f-string:

```python
print("Olá, {}!".format("Diego"))
print("O aluno {} tirou nota {}.".format("João", 9.5))
print("Nome: {0}, Nota: {1}, Nome de novo: {0}".format("Ana", 8.7))
```

#### E se eu não quiser pular a linha?

* O argumento end= define o que aparece ao final do print.

```python
print("Texto", end=" ")  # Adiciona espaço em vez de pular linha
print("na mesma linha.")

# end="\n" : Padrão (pula linha)
# end=""   : Não adiciona nada
```

---

### Entrada de Dados e Concatenação

**Forma Concatenada (Não recomendada):**

```python
nome = 'Guido'; idade = 20
# Exige conversão manual para string
print("Idade: " + str(idade) + ", Nome: " + nome)

```

**Entrada do Teclado (`input`):**

```python
nome = input('Digite seu nome: ')

# O input() SEMPRE retorna uma string (str).
# Use conversão (int, float) para números:
idade = int(input('Digite sua idade: '))

print(f'{nome} tem {idade} anos.')
```

---

### Variáveis e Tipos Básicos de Dados

- Em python, uma variável é um nome que referencia um valor armazenado na memória;
- As variáveis são criadas automaticamente quando você atribui um valor a elas e são dinamicamente tipadas, ou seja, o tipo do valor é determinado em tempo de execução a partir do valor atribuído;
- Linguagem de tipagem dinâmica ≠ linguagem de tipagem fraca.
  - Python é uma linguagem de tipagem dinâmica, mas é fortemente tipada, o que significa que não permite operações entre tipos incompatíveis sem conversão explícita.
  - Javascript - fracamente tipada - soma `1 + '2'` e retorna `12`, enquanto Python lança um erro de tipo;
  - Tipos de dados podem ser sugeridos (anotados) ao criar uma variável, ex.: `idade: int = 30`;

--- 

### Tipos básicos de dados

- Numéricos: `int` (inteiros), `float` (ponto flutuante), `complex` (números complexos);
- Booleanos: `bool` (True/False);
- Textos (Strings): `str` (sequências de caracteres);

---

### Tipos básicos de dados - Exemplos:

```python
# Tipos numéricos
inteiro = 42
print(f"Tipo: {type(inteiro)}, Valor: {inteiro}")
flutuante = 3.14
print(f"Tipo: {type(flutuante)}, Valor: {flutuante}")
complexo = 1 + 2j
print(f"Tipo: {type(complexo)}, Valor: {complexo}")
```

---

### Tipos básicos de dados - Booleanos e Strings

```python
# Booleanos
verdadeiro = True
falso = False
print(f"Tipo: {type(verdadeiro)}, Valor: {verdadeiro}")
print(f"Tipo: {type(falso)}, Valor: {falso}")
# Strings
texto = "Olá, Mundo!"
print(f"Tipo: {type(texto)}, Valor: {texto}")
multilinha = '''Linha 1
Linha 2
Linha 3'''
print(f"Tipo: {type(multilinha)}, Valor:\n{multilinha}")
print(f"Tamanho da string multilinha: {len(multilinha)} caracteres")
```

---

### Conversões entre tipos

```python
# Conversão de tipos
num_str = "123"
num_int = int(num_str)  # Converte string para inteiro
print(f"Tipo: {type(num_int)}, Valor: {num_int}")
num_float = float(num_str)  # Converte string para float
print(f"Tipo: {type(num_float)}, Valor: {num_float}")
bool_str = "True"
bool_val = bool(bool_str)  # Converte string para booleano (qualquer string não vazia é True)
print(f"Tipo: {type(bool_val)}, Valor: {bool_val}")
```

---

### Exercícios - Valor: 2 Pontos

1. Escreva um programa que solicite ao usuário seu nome e idade, e imprima uma mensagem personalizada usando f-strings;
2. Escreva um programa que converta uma temperatura de Celsius para Fahrenheit. A fórmula é: F = C * 9/5 + 32, a temperatura em Celsius deve ser solicitada ao usuário;
3. Escreva um programa que calcule o IMC de uma pessoa, pela fórmula IMC = peso / (altura ** 2), onde o peso é em kg e a altura em metros. Solicite ao usuário o peso e a altura, e imprima o resultado formatado com 2 casas decimais;
4. Escrreva um programa para calcular trocos, solicitando o valor da compra e o valor pago, e imprima o valor do troco;
5. Escreva um programa para calcular a média de 3 notas, solicitando as notas ao usuário, e imprima a média formatada com 1 casa decimal;
6. Escreva um programa que sem usar estruturas de controle, receba um número inteiro do usuário e imprima os valores do número e das variáveis booleanas par e impar;
7. Escreva um programa que receba o nome do usuário e imprima seu nome em caixa alta, caixa baixa e capitalizado (primeira letra maiúscula) em uma string centralizada com 79 caracteres, usando f-strings;
8. Escreva um programa que receba dois números complexos do usuário (na forma a+bj) e imprima a soma, subtração, multiplicação e divisão desses números, formatando os resultados com 2 casas decimais.
