# Python - Aula 02

# ####### EXECRCÍCIOS #######

# #### Inteiros (`int`)

# 1. Escreva um programa que soma dois números inteiros inseridos pelo usuário.

```python
valor1 = int(input("Digite o primeiro valor: "))
valor2 = int(input("Digite o segundo valor: "))
soma = valor1 + valor2
print("A soma dos valores é:", soma)
```

# 2. Crie um programa que receba um número do usuário e calcule o resto da divisão desse número por 5.

```python
numero = int(input("Digite um número: "))
resto = numero % 5
print("O resto da divisão por 5 é:", resto)
```

# 3. Desenvolva um programa que multiplique dois números fornecidos pelo usuário e mostre o resultado.

```python
valor1 = int(input("Digite o primeiro valor: "))
valor2 = int(input("Digite o segundo valor: "))
multiplicacao = (valor1 * valor2)
print("O resultado da multiplicação é:", multiplicacao)
```

# 4. Faça um programa que peça dois números inteiros e imprima a divisão inteira do primeiro pelo segundo.

```python
valor1 = int(input("Digite o primeiro valor: "))
valor2 = int(input("Digite o segundo valor: "))
divisao_inteira = valor1 // valor2
print("O resultado da divisão inteira é:", divisao_inteira)
```

# 5. Escreva um programa que calcule o quadrado de um número fornecido pelo usuário.

```python
numero = int(input("Digite um número: "))
quadrado = numero ** 2
print("O valor do quadrado do número é:", quadrado)
```


# #### Números de Ponto Flutuante (`float`)

# 6. Escreva um programa que receba dois números flutuantes e realize sua adição.

```python
valor1 = float(input("Digite o primeiro valor: "))
valor2 = float(input("Digite o segundo valor: "))
soma = valor1 + valor2
print("A soma dos valores é:", soma)
```

# 7. Crie um programa que calcule a média de dois números flutuantes fornecidos pelo usuário.

```python
valor1 = float(input("Digite o primeiro valor: "))
valor2 = float(input("Digite o segundo valor: "))
media = (valor1 + valor2) / 2
print("A média dos valores é:", media)
```

# 8. Desenvolva um programa que calcule a potência de um número (base e expoente fornecidos pelo usuário).

```python
valor1 = float(input("Digite o primeiro valor: "))
expoente = float(input("Digite o valor do expoente: "))
potencia = float(valor1 ** expoente)
print("A potência do número é:", potencia)
```

# 9. Faça um programa que converta a temperatura de Celsius para Fahrenheit.

```python
valor1 = float(input("Digite o um valor de temperatura em Celsius: "))
conversao = float(valor1 * 9/5) + 32
print("A temperatura", valor1, "°C (Graus Celsius) é equivalente a", conversao, "°F (Graus Fahrenheit).")
```

# 10. Escreva um programa que calcule a área de um círculo, recebendo o raio como entrada.

```python
valor1 = float(input("Digite o raio do círculo: "))
raio = float(valor1)
pi = 3.14159
area = pi * (raio ** 2)
print(f"A área do círculo é: {area:.2f}")
```


# #### Strings (`str`)

# 11. Escreva um programa que receba uma string do usuário e a converta para maiúsculas.

```python
palavra = input("Digite um nome ou palavra qualquer: ")
print("A palavra com letras maiúsculas é:", palavra.upper())
```

# 12. Crie um programa que receba o nome completo do usuário e imprima o nome com todas as letras minúsculas.

```python
nome = input("Digite seu nome completo: ")
print("O nome com letras minúsculas é:", nome.lower())
```

# 13. Desenvolva um programa que peça ao usuário para inserir uma frase e, em seguida, imprima esta frase sem espaços em branco no início e no final.

```python
frase = input("Digite uma frase qualquer: ")
print("A frase sem espaços em branco no início e no final é:", frase.strip())
```

# 14. Faça um programa que peça ao usuário para digitar uma data no formato "dd/mm/aaaa" e, em seguida, imprima o dia, o mês e o ano separadamente.

```python
data = input("Digite uma data qualquer no formato dd/mm/aaaa ou dd-mm-aaaa: ")
if "/" in data:
    dia, mes, ano = data.split("/")
elif "-" in data:
    dia, mes, ano = data.split("-")
print("Dia:", dia)
print("Mês:", mes)
print("Ano:", ano)
```

# 15. Escreva um programa que concatene duas strings fornecidas pelo usuário.

```python
palavra1 = input("Digite um nome ou palavra qualquer: ")
palavra2 = input("Digite outro nome ou palavra qualquer: ")
frase = palavra1 + " " + palavra2
print("A frase concatenada é:", frase)
```


# #### Booleanos (`bool`)

# 16. Escreva um programa que avalie duas expressões booleanas inseridas pelo usuário e retorne o resultado da operação AND entre elas.

```python
valor1 = input("Digite o primeiro valor booleano (True ou False): ")
valor2 = input("Digite o segundo valor booleano (True ou False): ")
if valor1.lower() == "true":
    valor1 = True
elif valor1.lower() == "false":
    valor1 = False
if valor2.lower() == "true":
    valor2 = True
elif valor2.lower() == "false":
    valor2 = False
resultado_and = valor1 and valor2
print("O resultado da operação AND entre os valores é:", resultado_and)
```

# 17. Crie um programa que receba dois valores booleanos do usuário e retorne o resultado da operação OR.

```python
valor1 = input("Digite o primeiro valor booleano (True ou False): ")
valor2 = input("Digite o segundo valor booleano (True ou False): ")
if valor1.lower() == "true":
    valor1 = True
elif valor1.lower() == "false":
    valor1 = False
if valor2.lower() == "true":
    valor2 = True
elif valor2.lower() == "false":
    valor2 = False
resultado_or = valor1 or valor2
print("O resultado da operação OR entre os valores é:", resultado_or)
```

# 18. Desenvolva um programa que peça ao usuário para inserir um valor booleano e, em seguida, inverta esse valor.

```python
valor = input("Digite um valor qualquer em booleano (True ou False): ")
if valor.lower() == "true":
    valor = True
elif valor.lower() == "false":
    valor = False
resultado_invert = not valor
print("O resultado do valor invertido é:", resultado_invert)
```

# 19. Faça um programa que compare se dois números fornecidos pelo usuário são iguais.

```python
valor1 = input("Digite um valor qualquer: ")
valor2 = input("Digite outro valor qualquer: ")
if valor1 == valor2:
    print("Os valores são iguais.")
else:
    print("Os valores são diferentes.")
```

# 20. Escreva um programa que verifique se dois números fornecidos pelo usuário são diferentes.

```python
valor1 = input("Digite um valor qualquer: ")
valor2 = input("Digite outro valor qualquer: ")
if valor1 == valor2:
    print("Os valores são iguais.")
else:
    print("Os valores são diferentes.")
```


# #### try-except e if

# 21: Conversor de Temperatura

```python
print("Este programa converte uma temperatura de Celsius para Fahrenheit.")
temperatura = input("Digite um valor de temperatura em Graus Celsius (ºC): ")
try:
    valor_float = float(temperatura)
    conversao = float(valor_float * 9/5) + 32
    print("A temperatura", valor_float,"°C (Graus Celsius) é equivalente a", conversao,"°F (Graus Fahrenheit).")
except ValueError:
    print("Valor inválido. Por favor, insira um número válido para a temperatura em Celsius.")
```

# 22: Verificador de Palíndromo

```python
print("Este programa verifica se uma palavra ou frase é um palíndromo.")
palavra = input("Digite uma palavra ou frase para verificar se é um palíndromo: ")
palavra_limpa = palavra.replace(" ", "").lower()
if palavra_limpa == palavra_limpa[::-1]:
    print("A palavra ou frase é um palíndromo.")
else:
    print("A palavra ou frase não é um palíndromo.")
```

# 23: Calculadora Simples

```python
print("Esta é uma calculadora simples.") 
print("Você pode realizar as seguintes operações: adição(+), subtração(-), multiplicação(*) e divisão(/).")
valor1 = input("Digite o primeiro número: ")
valor2 = input("Digite o segundo número: ")
operacao = input("Digite a operação desejada (+ , - , * , /): ")
if operacao == "+":
    resultado = float(valor1) + float(valor2)
    print("O resultado da adição entre os números é:", resultado)
elif operacao == "-":
    resultado = float(valor1) - float(valor2)
    print("O resultado da subtração entre os números é:", resultado)
elif operacao == "*":
    resultado = float(valor1) * float(valor2)
    print("O resultado da multiplicação entre os números é:", resultado)
elif operacao == "/":
    try:
        resultado = float(valor1) / float(valor2)
        print("O resultado da divisão é:", resultado)
    except ZeroDivisionError:
        print("Erro: Divisão por zero não é permitida.")
else:
    print("Operação inválida. Por favor, escolha uma operação válida (+ , - , * , /).")
```

# 24: Classificador de Números

```python
print("Este programa verifica um número e classifica como inteiro (positivo ou negativo), decimal (positivo ou negativo) ou zero.")
valor = float(input("Digite um número qualquer para classificação: "))
if valor > 0:
    if valor.is_integer():
        print("O número é inteiro e positivo.")
    else:
        print("O número é decimal e positivo.")
elif valor < 0:
    if valor.is_integer():
        print("O número é inteiro e negativo.")
    else:
        print("O número é decimal e negativo.")
else:
    print("O número é zero.")
```

# 25: Conversão de Tipo com Validação

```python
print("Este programa converte um valor para um tipo específico (int, float ou booleano) com validação.")
valor = input("Digite um valor para conversão: ")
tipo_desejado = input("Digite o tipo desejado para conversão (int, float ou booleano): ")
if tipo_desejado.lower() == "int":
    try:
        value_convertido = int(valor)
        print("O valor convertido para inteiro é:", value_convertido)
    except ValueError:
        print("Valor inválido. Não é possível converter para inteiro.")
elif tipo_desejado.lower() == "float":
    try:
        value_convertido = float(valor)
        print("O valor convertido para float é:", value_convertido)
    except ValueError:
        print("Valor inválido. Não é possível converter para float.")
elif tipo_desejado.lower() == "booleano":
    if valor.lower() == "true":
        value_convertido = True
        print("O valor convertido para booleano é:", value_convertido)
    elif valor.lower() == "false":
        value_convertido = False
        print("O valor convertido para booleano é:", value_convertido)
    else:
        print("Valor inválido. Para booleano, insira 'True' ou 'False'.")
else:
    print("Tipo de conversão inválido. Por favor, escolha 'int', 'float' ou 'booleano'.")
```
