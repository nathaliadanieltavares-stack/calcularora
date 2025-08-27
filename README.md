# calcularora
def somar(a, b):
    return a + b

def subtrair(a, b):
    return a - b

def multiplicar(a, b):
    return a * b

def dividir(a, b):
    if b == 0:
        return "Erro: divisão por zero"
    return a / b

print("=== CALCULADORA BÁSICA ===")
print("Selecione a operação:")
print("1 - Soma")
print("2 - Subtração")
print("3 - Multiplicação")
print("4 - Divisão")

op = input("Digite o número da operação (1/2/3/4): ")

try:
    num1 = float(input("Digite o primeiro número: "))
    num2 = float(input("Digite o segundo número: "))

    if op == '1':
        print("Resultado:", somar(num1, num2))
    elif op == '2':
        print("Resultado:", subtrair(num1, num2))
    elif op == '3':
        print("Resultado:", multiplicar(num1, num2))
    elif op == '4':
        print("Resultado:", dividir(num1, num2))
    else:
        print("Opção inválida.")
except ValueError:
    print("Erro: você deve digitar números válidos.")
