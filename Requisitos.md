# Requisitos Funcionais
##  Calcular combustível, Editar dados e Sair

# RF01 (Calcular Combustível)

### Função:
Opção para iniciar o Calculo de combustível pelo valor do Litro


### Descrição:
Dá a entrada para que o usuário informe os valores por litro dos combustíveis(etanol e gasolina) 

### Entradas:
Valor inserido pelo usuário do tipo _**DOUBLE**_ para o valor dos combustíveis, e tipo **_INT_** para o tipo do carro

### Origem:
Usuário

### Saída:
Nenhuma

### Ação:
O usuário deve inserir os valores dos combustíveis e após isso o sistema exibe a melhor opção de combustível

### Pré-Condição:
O sistema deve estar em execução.

### Pós-Condição:
O sistema deve checar se os valores inseridos são validados e se sim ira apresentar a melhor opção de combustível

### Efeitos colaterais
Nenhum 

# RF02 (Editar Dados)

### Função:
Após o usuário selecionar a opção ele é jogado ao RF05 

### Descrição:
Opção para jogar o Usuário para a próxima tela 

### Entradas:
Após selecionado a opção o usuário será jogado para a tela RF05 onde ira colocar os valores em km/l  
### Origem:
Usuário

### Saída:
Nenhuma

### Ação:
O usuário será jogado para a próxima função do sistema  

### Pré-Condição:
O sistema deve estar em execução.

### Pós-Condição:
O sistema deve checar se os valores inseridos são validados e se sim ira apresentar a melhor opção de km/l

### Efeitos colaterais
Nenhum 


# RF03 (Sair)

### Função:
Encerra o sistema

### Descrição:
Realiza o encerramento do sistema
### Entradas:
Confirmação de Encerramento
### Origem:
Usuário

### Saída:
Nenhuma

### Ação:
Ao selecionar a opção de sair, o programa deve perguntar ao usuário se ele realmente deseja sair, apresentando as opções "Y" ou "N".
 Se o usuário selecionar "Y", o programa deve encerrar.
 Se o usuário selecionar "N", o programa deve retornar à tela inicial.
### Pré-Condição:
Nenhuma
### Pós-Condição:
Nenhuma
### Efeitos colaterais
Nenhum 




# Requisitos Não Funcionais
### RNF01 - Linguagens de programação
* O sistema deve ser escrito na linguagem de programação C#, utilizando a versão 8.0.101 ou superior do .NET.

### RNF02 - Ambiente de execução
* O sistema deve ser executado em ambiente Microsoft Windows, Linux e Mac




