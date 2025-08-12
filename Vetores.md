# Dinâmica - Vetores
### 1. Encontre o erro. 
Enunciado: Faça um programa que preencha um vetor com dez números reais, calcule e mostre a quantidade de números positivos (incluindo o zero) e a quantidade de números negativos armazenados. Somente após o preenchimento dos 10 elementos de vetor é que os dados devem ser verificados. Código a ser avaliado:
Tarefa: mantendo a mesma quantidade de instruções, encontre e corrija os erros do código a seguir.
```python
vetor=[]
for i in range (len(10)):
	n=int(input("Digite um valor "))
	vetor.append(n)
positivos=1
negativos=-1
for posicao in range (len(vetor)):
	if posicao > 0:
		positivos+=1
	else:
		negativos+=1
print("O total de positivos é ", positivos)
print("O total de negativos é ", negativos)
```

### 2. Complete o código.
Enunciado. Faça um programa para procurar um elemento em um vetor de números inteiros. O programa deve imprimir a posição do elemento ou -1, caso ele não seja encontrado. A quantidade de elementos deve ser lida.
Entradas:
* quantidade de elementos: N
* N elementos do vetor
* elemento a ser procurado

Saída:
* Índice da posição do elemento, caso tenha sido encontrado, ou o número -1, caso não tenha sido encontrado
```python
total_Elementos = int (input("Digite a quantidade de elementos"))
vetor=[]
for i in range ( ? ):
	vetor.? (int(input("Digite um valor para guardar"))

procurar = int(input("Qual elemento vamos procurar? "))
posicao = 0

while posicao < ? and vetor[posicao] != procurar):
	posicao=posicao+1

if posicao != total_Elementos :
	print ("Elemento encontrado na posicao ", ?)
else:
	print ("???")
```

### 3. Encontre o erro. 
Enunciado: Faça um programa que leia um vetor (lista) com dez posições para números inteiros e positivos. Depois da leitura, divida todos os seus elementos pelo menor valor do vetor. Escreva todos os valores do vetor após o cálculo, sendo um valor por linha.
Entradas:
* Dez números inteiros.

Saídas:
* Os dez valores reais armazenados no vetor.
```python
vetor=[0]*10
print(vetor)
for i in range (len(vetor)) :
	vetor[i] = int(input())

menor=1

for i in range (len(vetor)) :
	if vetor[i] < menor :
		menor = i

print ("Menor valor armazenado ", menor)

for i in range (len(vetor)):
	vetor[i] = vetor[i] / menor

print(vetor)
```
| Exemplo de entrada   | Exemplo de saída |
| ------------- | ------------- |
| 15 | 5.0 |
|  4 | 1.3|
| 23 | 7.6|
|  3 | 1.0|
| 20 | 6.6|
|  8 | 2.6|
| 48 | 16.0|
| 28 | 9.3|
| 37 | 12.3|
| 49 | 16.3|