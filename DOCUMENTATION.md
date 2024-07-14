# Documentação do Sistema de Controle de Estoque

## Índice
1. [Introdução](#introdução)
2. [Guia de Usuário](#guia-de-usuário)
3. [Referência da API](#referência-da-api)
   - [Classe Produto](#classe-produto)
   - [Classe Perecivel](#classe-perecivel)
   - [Classe NaoPerecivel](#classe-naoperecivel)
   - [Classe Estoque](#classe-estoque)
   - [Classe CSVManager](#classe-csvmanager)
   - [Classe Relatorio](#classe-relatorio)
   - [Classe Usuario](#classe-usuario)
   - [Classe Historico](#classe-historico)
4. [Arquitetura do Sistema](#arquitetura-do-sistema)
5. [Arquivos CSV](#arquivos-csv)


## Introdução

Este documento fornece uma visão detalhada do sistema de controle de estoque em C++. O sistema permite gerenciar produtos perecíveis e não perecíveis, gerar relatórios, autenticar usuários e registrar histórico de movimentações. Os dados são persistidos em arquivos CSV.

## Guia de Usuário

### Instalação

Para instalar o sistema, siga as instruções abaixo:

1. Clone o repositório:
   ```sh
   git clone https://github.com/seu-usuario/seu-repositorio.git

2. Compile o projeto:
   ```sh
   make all

3. Execute o projeto:
   ```sh
   make run

## Uso
### Adicionar Produto
Para adicionar um produto ao estoque, use a opção "Adicionar Produto" no menu principal e preencha os detalhes solicitados.

### Remover Produto
Para remover um produto do estoque, use a opção "Remover Produto" no menu principal e forneça o nome do produto.

### Listar Produtos
Para listar todos os produtos no estoque, use a opção "Listar Produtos" no menu principal.

### Buscar Produto
Para buscar um produto específico pelo nome, use a opção "Buscar Produto" no menu principal e forneça o nome do produto.

### Gerar Relatórios
Para gerar diferentes tipos de relatórios, use a opção "Gerar Relatórios" no menu principal e escolha o tipo de relatório desejado.

### Carregar Estoque de Arquivo CSV
Para carregar dados de estoque a partir de um arquivo CSV, use a opção "Carregar Estoque de Arquivo CSV" no menu principal e forneça o nome do arquivo.

### Salvar Estoque em Arquivo CSV
Para salvar os dados de estoque em um arquivo CSV, use a opção "Salvar Estoque em Arquivo CSV" no menu principal e forneça o nome do arquivo.

### Exibir Histórico
Para exibir o histórico de movimentações do estoque, use a opção "Exibir Histórico" no menu principal.


## Referência da API
### Classe Produto
 **Atributos**
* `std::string nome`: Nome do produto.
* `std::string sku`: Código SKU do produto.
* `std::string descricao`: Descrição do produto.
* `double precoCusto`: Preço de custo do produto.
* `double precoVenda`: Preço de venda do produto.
* `int quantidade`: Quantidade do produto em estoque.
* `int lote`: Número do lote do produto.
* `Date dataRecebimento`: Data de recebimento do produto.
* `Date dataFabricacao`: Data de fabricação do produto.
* `Date dataValidade`: Data de validade do produto.
* `std::string categoria`: Categoria do produto.
* `std::string localizacao`: Localização do produto no estoque.
* `std::string fornecedor`: Fornecedor do produto.
* `std::string unidadeMedida`: Unidade de medida do produto.
* `double pesoVolume`: Peso ou volume do produto.
* `std::string notas`: Notas adicionais sobre o produto.
* `std::string imagem`: Caminho para a imagem do produto.

 **Métodos**
* **Construtores**: Inicializam um novo objeto Produto.
* **Getters e Setters**: Métodos para acessar e modificar os atributos da classe.
* `virtual void mostrarDetalhes() const = 0;`: Método virtual puro para exibir detalhes do produto.

### Classe Perecivel
Classe derivada de Produto que representa um produto perecível.

 **Métodos**
* **Construtor**: Inicializa um novo objeto Perecivel.
* **mostrarDetalhes**: Implementação do método para exibir detalhes do produto perecível.

### Classe NaoPerecivel
Classe derivada de Produto que representa um produto não perecível.

 **Métodos**
* **Construtor**: Inicializa um novo objeto NaoPerecivel.
* **mostrarDetalhes**: Implementação do método para exibir detalhes do produto não perecível.

### Classe Estoque
Classe que gerencia o estoque de produtos.

 **Atributos**
* `std::vector<std::unique_ptr<Produto>> produtos`: Vetor de ponteiros únicos para produtos.
* `int limiteMinimo`: Limite mínimo de quantidade de produtos no estoque.
 
 **Métodos**
* **Construtor**: Inicializa um novo objeto Estoque.
* **adicionarProduto**: Adiciona um produto ao estoque.
* **removerProduto**: Remove um produto do estoque.
* **buscarProduto**: Busca um produto pelo nome.
* **listarProdutos**: Lista todos os produtos no estoque.
* **gerarRelatorios**: Gera relatórios sobre o estoque.

### Classe CSVManager
Classe que gerencia a leitura e escrita de dados em arquivos CSV.

 **Métodos**
* `static void carregarProdutos(const std::string& filename, Estoque& estoque)`: Carrega produtos a partir de um arquivo CSV.
* `static void salvarProdutos(const std::string& filename, const Estoque& estoque)`: Salva produtos em um arquivo CSV.
* `static void carregarMovimentacoes(const std::string& filename, Historico& historico)`: Carrega movimentações a partir de um arquivo CSV.
* `static void salvarMovimentacoes(const std::string& filename, const Historico& historico)`: Salva movimentações em um arquivo CSV.
* `static void carregarUsuarios(const std::string& filename, std::vector<Usuario>& usuarios)`: Carrega usuários a partir de um arquivo CSV.
* `static void salvarUsuarios(const std::string& filename, const std::vector<Usuario>& usuarios)`: Salva usuários em um arquivo CSV.
* `static void carregarHistorico(const std::string& filename, Historico& historico)`: Carrega histórico a partir de um arquivo CSV.
* `static void salvarHistorico(const std::string& filename, Historico& historico)`: Salva histórico em um arquivo CSV.

### Classes Relatorio
Classes que geram diferentes tipos de relatórios do estoque.

 **Métodos**
* **RelatorioBaixaQuantidade**: Gera relatório de produtos com baixa quantidade.
* **RelatorioVencidos**: Gera relatório de produtos vencidos.
* **RelatorioLucroEsperado**: Gera relatório de lucro esperado.
* **RelatorioPorCategoria**: Gera relatório por categoria de produto.
* **RelatorioInventarioTotal**: Gera relatório de inventário total.
* **RelatorioVencimentoProximo**: Gera relatório de produtos com vencimento próximo.

### Classe Usuario
Classe que representa um usuário do sistema.

 **Atributos**
* `std::string nome`: Nome do usuário.
* `std::string senha`: Senha do usuário.
* `bool administrador`: Indica se o usuário é administrador.

 **Métodos**
* **Construtor**: Inicializa um novo objeto Usuario.
* **Getters e Setters**: Métodos para acessar e modificar os atributos da classe.
* `bool autenticar(const std::string& senha) const`: Autentica o usuário verificando a senha.

### Classe Historico
Classe que gerencia o histórico de movimentações do estoque.

 **Atributos**
* `std::vector<Registro> registros`: Vetor de registros de movimentações.

 **Métodos**
* **adicionarRegistro**: Adiciona um registro ao histórico.
* **exibirHistorico**: Exibe o histórico de movimentações.

## Arquitetura do Sistema
O sistema de controle de estoque é composto por várias camadas e classes que interagem entre si para gerenciar produtos, usuários e movimentações no estoque. A arquitetura do sistema pode ser descrita como modular e orientada a objetos, facilitando a manutenção e a extensão do sistema.

### Componentes Principais
* **Camada de Dados**: Gerencia a persistência dos dados em arquivos CSV.

  - `CSVManager`: Classe responsável pela leitura e escrita de dados em arquivos CSV.
* **Camada de Negócio**: Contém a lógica de negócios do sistema.

  - `Estoque`: Classe que gerencia os produtos no estoque.    
  - `Produto`, `Perecivel`, `NaoPerecivel`: Classes que representam os produtos no estoque.
* **Camada de Apresentação**: Interage com o usuário e exibe informações.

  - `main.cpp`: Ponto de entrada do sistema, gerencia a interface de linha de comando.
* **Camada de Segurança**: Gerencia a autenticação e autorização de usuários.

  - `Usuario`: Classe que representa os usuários do sistema.
* **Camada de Relatórios**: Gera relatórios com base nos dados do estoque.

  - `RelatorioBaixaQuantidade`, `RelatorioVencidos`, etc.: Classes que geram diferentes tipos de relatórios.

## Arquivos CSV
Os arquivos CSV (Comma-Separated Values) são utilizados no sistema de controle de estoque para persistir dados de produtos, usuários e movimentações. Eles permitem que os dados sejam armazenados e recuperados facilmente entre sessões de uso do sistema. Cada tipo de dado (produtos, usuários e movimentações) tem um formato específico para seu respectivo arquivo CSV.

### Arquivo de Produtos
 
 O arquivo de produtos armazena informações sobre todos os produtos no estoque, incluindo produtos perecíveis e não perecíveis. Cada linha no arquivo representa um produto.

 **Formato dos Atributos**
* `Tipo` (string): Indica se o produto é Perecivel ou NaoPerecivel.
* `Nome` (string): Nome do produto.
* `SKU` (string): Código SKU do produto.
* `Descricao` (string): Descrição do produto.
* `Preco de Custo` (double): Preço de custo do produto.
* `Preco de Venda` (double): Preço de venda do produto.
* `Quantidade` (int): Quantidade do produto em estoque.
* `Lote` (int): Número do lote do produto.
* `Data de Recebimento` (string): Data de recebimento do produto no formato DD/MM/YYYY.
* `Data de Fabricacao` (string): Data de fabricação do produto no formato DD/MM/YYYY.
* `Data de Validade` (string): Data de validade do produto no formato DD/MM/YYYY.
* `Categoria` (string): Categoria do produto.
* `Localizacao` (string): Localização do produto no estoque.
* `Fornecedor` (string): Fornecedor do produto.
* `Unidade de Medida` (string): Unidade de medida do produto.
* `Peso/Volume` (double): Peso ou volume do produto.
* `Notas` (string): Notas adicionais sobre o produto.
* `Imagem` (string): Caminho para a imagem do produto.

 **Exemplo de Linha**
 ```sh
 Perecivel,Leite,12345,Leite integral,2.50,3.00,100,1,01/01/2023,01/01/2023,01/01/2024,Laticinios,Ala 1,Fornecedor X,Litro,1.0,"Nota sobre o produto","caminho/para/imagem.jpg"
 ```

### Arquivo de Usuários

 O arquivo de usuários armazena informações sobre os usuários do sistema.

 **Formato dos Atributos**
* `Nome` (string): Nome do usuário.
* `Senha` (string): Senha do usuário.
* `Administrador` (bool): Indica se o usuário é administrador (true ou false).

 **Exemplo de Linha**
 ```sh
 admin,admin123,true
user,user123,false
 ```

### Arquivo de Movimentações
O arquivo de movimentações armazena o histórico de ações realizadas no estoque, como adições e remoções de produtos.

 **Formato dos Atributos**
* `Acao` (string): Tipo de ação realizada (ex.: "Adicionar Produto").
* `Descricao` (string): Descrição da ação (ex.: "Adicionado produto perecivel: Leite").
* `Data` (string): Data da ação no formato DD/MM/YYYY.
 
 **Exemplo de Linha**
 ```sh
 Adicionar Produto,Adicionado produto perecivel: Leite,01/01/2023
 ```

