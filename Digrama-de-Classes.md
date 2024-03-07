A imagem a seguir apresenta o diagrama de classes do sistema desenvolvido.
![image](https://github.com/gabriel1734/avaliacao-1PD/assets/89266765/c55fc989-2e51-4f70-9b04-2a351abf09a7)

# Pacotes

## avaliacao-1PD

Agrupa as classes de todo o projeto.

# Classes

## Program
Classe responsável pela inicialização do sistema.

### Métodos
**static void Main()**

> Ponto de entrada do sistema.

## Carro

Classe que armazena as informações do carro.

### Atributos
- double RedimentoAlcool
  - Armazena o redimento do carro usando álcool inserido pelo usuário.
- double RedimentoGasolina
  - Armazena o redimento do carro usando gasolina inserido pelo usuário.
- double Proporcao
  - Nova proporção calculada a partir da inserção do rendimento informado pelo usuário.
- int Tipo
  - Define o tipo de carro do usuário a partir da sua própria inserção(um carro pode ser de três tipos, somente gasolina, somente álcool e flex)

### Métodos
- **public void EditarDados()**

> Método que edita os valores pré-definidos do carro e calcula a nova proporção

  - **Entrada**:

    - RedimentoAlcool: double, redimento em km/l com álcool.

    - RedimentoGasolina:  double, redimento em km/l com gasolina.


  - **Saída**:

    - Nenhuma.

## Combustivel

Classe que calcula e exibe a melhor opção de abastecimento com base na proporção, tipo de carro e os valores do usuário.

### Atributos
- double gasolina
  - valor da gasolina inserida pelo usuário
- double alcool
  - valor do álcool inserido pelo usuário

### Métodos
- **public void CalculaCombustivel(double proporcao, int tipo)**

> Método que calcula a melhor opção de abastecimento com base na proporção e nos valores de combustíveis inseridos pelo usuário.

    - **Entrada**
      - gasolina: double, valor do litro da gasolina.
      - alcool: double, valor do litro do álcool.

    - **Saída**
      - Mensagem no console que exibe a melhor opção de abastecimento.

## Validador

> Classe que possuí métodos para a validação das entradas inseridas pelo usuário.

### Métodos

- **public int Parser(string valor)**
> Método que tenta converter valores inseridos pelo usuário em números inteiros.

  - **Entrada**

    - valor: string, valor para fazer o Parse em um número inteiro.

  - **Saída**

    - 0 quando o Parser falhar e uma mensagem de erro no console ou, se o Parser funcionar, retorna o número positivo inteiro.

- **public double PaserDouble(string valor)**
> Método que tenta converter valores inseridos pelo usuário em números do tipo double.
  - **Entrada**

    - valor: string, valor para fazer o Parse em um número do tipo double.

   - **Saída**

     - 0 quando o Parser falhar e uma mensagem de erro no console ou, se o Parser funcionar, retorna o número positivo do tipo double.

