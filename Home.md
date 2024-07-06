
# Calculadora em Electron

## Descrição
Este projeto é uma calculadora simples desenvolvida usando Electron, HTML, CSS e JavaScript. A calculadora permite realizar operações matemáticas básicas como adição, subtração, multiplicação e divisão.

## Estrutura do Projeto
O projeto está estruturado em três arquivos principais:
1. `index.html` - Arquivo HTML que define a interface da calculadora.
2. `style.css` - Arquivo CSS que estiliza a interface da calculadora.
3. `script.js` - Arquivo JavaScript que contém a lógica da calculadora.

## Funcionalidades da Calculadora
Esta calculadora possui diversas funcionalidades básicas e avançadas que permitem ao usuário realizar operações matemáticas simples e manipular a entrada de dados de forma eficiente. Abaixo estão detalhadas as principais funcionalidades implementadas:

### 1. Entrada de Números
- **Botões de Números**: A calculadora possui botões numerados de 0 a 9 que permitem ao usuário inserir números na expressão atual.

### 2. Operações Matemáticas
- **Adição (+)**: Permite adicionar números.
- **Subtração (-)**: Permite subtrair números.
- **Multiplicação (*)**: Permite multiplicar números.
- **Divisão (/)**: Permite dividir números.

### 3. Manipulação de Expressão
- **Limpar Display (AC)**: Limpa a expressão atual e o histórico, reiniciando a calculadora.
- **Apagar Último Caractere (←)**: Remove o último caractere da expressão atual, permitindo correções rápidas.

### 4. Ponto Decimal
- **Ponto (.)**: Permite a entrada de números decimais na expressão.

### 5. Cálculo do Resultado
- **Igual (=)**: Calcula e exibe o resultado da expressão atual. Se a expressão for inválida, exibe um erro.

### 6. Histórico
- **Histórico de Expressões**: Exibe a expressão atual e o resultado após a avaliação, permitindo ao usuário ver o cálculo realizado.

## Estrutura do Projeto

```plaintext
calculadora-electron/
├── assets/
│   └── style.css
├── js/
│   └── script.js
├── index.html
├── main.js
├── package.json
└── README.md
```
## Contribuições

Contribuições são bem-vindas! Se você deseja contribuir com este projeto, siga os passos abaixo:

1. Faça um fork do projeto.
2. Crie uma nova branch para suas modificações:
    ```sh
    git checkout -b minha-nova-funcionalidade
    ```
3. Commit suas alterações:
    ```sh
    git commit -m 'Adiciona nova funcionalidade'
    ```
4. Envie para o branch original:
    ```sh
    git push origin minha-nova-funcionalidade
    ```
5. Abra um Pull Request.

## Licença

Este projeto está licenciado sob a Licença MIT. Consulte o arquivo [LICENSE](https://github.com/SusanMarques/calculadora-electron/blob/master/LICENSE) para obter mais informações.

## Autores e Agradecimentos

- **Susan Marques:** Desenvolvedora principal do projeto.

Agradecimentos especiais a todos os contribuidores e à comunidade que ajudaram com feedbacks e sugestões.

## FAQ

- **Pergunta:** Como posso adicionar mais funcionalidades à calculadora?
  - **Resposta:** Você pode adicionar mais funcionalidades modificando o arquivo `script.js` para incluir novas operações ou funcionalidades. Também pode editar o arquivo `index.html` para adicionar novos botões ou elementos da interface.

## Roadmap

Planejamento de futuras funcionalidades e melhorias:

- Adicionar suporte para operações matemáticas avançadas.
- Melhorar a interface do usuário.
- Adicionar testes automatizados.

## Changelog

- **v1.0.0**
  - Lançamento inicial da Calculadora com funcionalidades básicas de operações matemáticas e manipulação de expressões.

## Manual

### Instruções de Instalação e Execução do Projeto de Calculadora em Electron
Para rodar o projeto da calculadora desenvolvido em Electron, siga as instruções abaixo:

#### 1. Pré-requisitos
Certifique-se de que você tenha o Node.js e o npm (Node Package Manager) instalados na sua máquina. Você pode verificar isso executando os seguintes comandos no terminal:
```
node -v
npm -v
```
Se o Node.js e o npm não estiverem instalados, você pode baixá-los e instalá-los a partir do [site oficial do Node.js](https://nodejs.org/).

#### 2. Configurando o Projeto
##### 1. Clonar o Repositório
Clone o repositório do projeto para a sua máquina local. Se o projeto estiver em um repositório Git, você pode usar o seguinte comando:
```
git clone https://github.com/SusanMarques/calculadora-electron.git
```
Se você já tem o projeto em uma pasta, navegue até essa pasta usando o terminal.

##### 2. Instalar Dependências
Navegue até o diretório do projeto e instale as dependências necessárias usando o npm. No terminal, execute:
```
cd calculadora-electron
npm install
```
Este comando instalará todas as dependências listadas no arquivo `package.json` do projeto.

#### 3. Executando o Projeto
Após instalar todas as dependências, você pode iniciar o aplicativo Electron executando o seguinte comando no terminal:
```
npm start
```
Isso irá iniciar a aplicação Electron e abrir a calculadora em uma janela.

### Guia de Utilização da Calculadora

#### 1. Abrindo a Calculadora
Antes de utilizar a calculadora, é necessário abrir o aplicativo Electron. Certifique-se de ter seguido as instruções de instalação e execução descritas anteriormente.

#### 2. Interface da Calculadora
A interface da calculadora é composta por:
- **Campo de Exibição**: Onde as expressões e os resultados são exibidos.
- **Histórico**: Mostra a expressão e o resultado após a avaliação.
- **Botões Numéricos (0-9)**: Permite a inserção de números.
- **Botões de Operações (+, -, *, /)**: Permite a realização de operações matemáticas.
- **Botões de Funções**:
  - **AC**: Limpa toda a expressão e o histórico.
  - **←**: Apaga o último caractere da expressão atual.
  - **.**: Insere um ponto decimal.
  - **=**: Calcula e exibe o resultado da expressão.

#### 3. Inserindo Números
Para inserir números na expressão, clique nos botões numéricos de 0 a 9. Cada clique adiciona o respectivo dígito à expressão exibida no campo de exibição.

#### 4. Realizando Operações Matemáticas
Para realizar operações matemáticas básicas:
- **Adição**: Clique no botão `+`.
- **Subtração**: Clique no botão `-`.
- **Multiplicação**: Clique no botão `*`.
- **Divisão**: Clique no botão `/`.

#### 5. Inserindo Ponto Decimal
Para inserir um número decimal, clique no botão `.` Isso adiciona um ponto decimal à expressão.

#### 6. Apagando Caractere
Para apagar o último caractere inserido na expressão, clique no botão `←`. Isso remove o caractere mais à direita da expressão.

#### 7. Limpando a Expressão
Para limpar toda a expressão e o histórico, clique no botão `AC`. Isso redefine a calculadora para o estado inicial.

#### 8. Calculando o Resultado
Para calcular o resultado da expressão atual, clique no botão `=`. A calculadora avalia a expressão e exibe o resultado no campo de exibição. Se a expressão for inválida, a calculadora exibirá "Error".


