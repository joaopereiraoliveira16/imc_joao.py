def calcular_imc(peso, altura):
    """Calcula o IMC baseado no peso (kg) e altura (metros)."""
    return peso / (altura ** 2)

def classificar_imc(imc):
    """Retorna a classificação do IMC de acordo com a OMS."""
    if imc < 18.5:
        return "Abaixo do peso"
    elif 18.5 <= imc < 25.0:
        return "Peso normal (saudável)"
    elif 25.0 <= imc < 30.0:
        return "Sobrepeso"
    elif 30.0 <= imc < 35.0:
        return "Obesidade Grau I"
    elif 35.0 <= imc < 40.0:
        return "Obesidade Grau II"
    else:
        return "Obesidade Grau III (Mórbida)"

def obter_numero_valido(mensagem):
    """Garante que o usuário digite um número válido e positivo."""
    while True:
        try:
            valor = float(input(mensagem).replace(',', '.'))
            if valor > 0:
                return valor
            print("Por favor, digite um valor maior que zero.")
        except ValueError:
            print("Entrada inválida! Digite apenas números.")

# --- Fluxo Principal do Programa ---
print("=" * 35)
print("   CALCULADORA DE IMC PROFISSIONAL   ")
print("=" * 35)

# Obtendo os dados de forma segura
peso = obter_numero_valido("Digite seu peso em kg (ex: 70.5): ")
altura = obter_numero_valido("Digite sua altura/tamanho em metros (ex: 1.75): ")

# Processando os dados
imc_resultado = calcular_imc(peso, altura)
classificacao = classificar_imc(imc_resultado)

# Exibindo os resultados
print("\n" + "-" * 35)
print(f"Seu IMC é: {imc_resultado:.2f}")
print(f"Classificação: {classificacao}")
print("-" * 35)
