# meus-exercicios-python-iniciante
São questões simples para minha pessoa ter uma ser noção do meu progresso. 
idade = int(input("Digite sua idade: "))

matriz = [
[1, 2, 3, 4],
[5, 6, 7, 8],
[9, 10, 11, 12]
] # Variável.


# Bloco 1.
print("Todos os elementos da primeira linha:")

for elem in matriz[0]:
	print(elem, end=" ")
print()
		
print("—" * 20)


# Bloco 2.
print("Todos os elementos das colunas e linhas:\033[0;34;47m")

for linha in matriz:
	for elem in linha:
		print(elem, end=" ")
	print()

print("\033[m—" * 20)

# Outros comandos. Continua...
