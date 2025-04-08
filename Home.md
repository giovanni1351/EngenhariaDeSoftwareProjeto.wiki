# TechSales

Uma plataforma de anuncio e vendas de produtos e serviçoes de tecnologia (marketplace)

O anunciante pode escolher a porcentagem que vai nos dar do valor do produto para ser anunciado na nossa plataforma, para poder impulsionar o produto de alguma forma, no caso vamos criar areas no nosso site para deixar com destaque esse produto

O anunciante pode anunciar varios produtos, com varias porcentagem de participação do lucro, ou seja, ele pode anunciar um produto que vale 100 reais e deixar 30 para nossa plataforma, isso vai nos dar um parametro de quanto ele pode ser bom para deixarmos ele em evidencia. 

# Processos
- Cadastro e Login
- Faturamento
- Venda
- Avaliação
- Cancelamento
- Mudança de Conta
- Cadastro de Produto


# Telas / Funcionalidades

1. **Telas Principais**:
   - Página inicial/marketplace
   - Tela de login
   - Tela de cadastro de usuário

2. **Telas de Produtos**:
   - Detalhes do produto
   - Lista de produtos do vendedor
   - Formulário para cadastrar novo produto
   - Formulário para editar produto existente

3. **Telas de Compra/Venda**:
   - Carrinho de compras
   - Finalização da compra
   - Resultados de pesquisa
   - Histórico de compras do cliente
   - Histórico de vendas do vendedor

4. **Telas de Avaliação**:
   - Cliente avalia o vendedor
   - Vendedor avalia o cliente
   - Avaliação da plataforma

5. **Telas de Perfil**:
   - Perfil do usuário/cliente
   - Perfil do vendedor

6. **Telas de Cancelamento**:
   - Cliente cancela pedido
   - Vendedor cancela pedido


# Processo de cadastro
O usuário deve informar os campos obrigatórios, como nome, CPF, e-mail e senha. 

O sistema valida o formato do e-mail, a autenticidade do documento e a segurança da senha. 

Após a validação, um e-mail de confirmação é enviado para ativação da conta. Em caso de problemas, o suporte deve ser contatado.

## Atividades de Cadastro
1. Usuario entra na tela de cadstro
2. Preenche os campos obrigatorio (CPF,e-mail,nome,data de nascimento,telefone,endereço)
3. Processo valida as informações
4. Cadastro efetuado

## Atividades de Login
1. Usuario entra na tela de login
2. Usuario preenche o formulario de login
3. As informações são validadas em nosso banco
4. Usuario é logado e pode criar seu carrinho

## Diagrama

```mermaid
graph TD;
    subgraph Usuario["Usuário"]
        A[Criar conta no marketplace]-->B[Entrar no site];
        B-->C[Entrar no formulario de cadastro];
        C --> InfosInseridas[Inserir informações]
    end
    
    subgraph Sistema["Sistema"]
        InfosInseridas-->D{Validar informações};
        D-->|Caso informações esteja de acordo para o cadastro|E[Cadastro bem sucedido];
        D-->|Caso informações não esteja de acordo para o cadastro|G[Enviar aviso ao usuario de erro em alguma informação no formulario];
    end
    
    G-->|Tentar novamente|InfosInseridas;
    E-->F[Logar];

    subgraph UsuarioLogin["Usuário"]
        Logar[Logar]--> EntrarForm[Entrar no Formulario de login];
        EntrarForm --> InserirInfos[Inserir informações de login];
    end
    
    subgraph SistemaLogin["Sistema"]
        InserirInfos --> Verifica{Verificar informações preenchidas};
        Verifica --> |Informações Encontradas e corretas| LogarCorreto[Login bem sucedido]
        LogarCorreto--> Redirect[Redirecionar para o site logado]
        Verifica --> |Informações não encontrada ou incorretas| MensagemDeErroLogin[Aparece botões para poder tentar novamente ou criar conta]
    end
    
    MensagemDeErroLogin-->InserirInfos;
    MensagemDeErroLogin-->RedirectRegistro[Entrar no processo de registro];
```

# Processo de Venda 

O processo de venda se inicia quando o comprador escolhe um produto/serviço e o adiciona no carrinho de compras, após isso fazemos a verificação de conta onde pode ser necessário ou não direcionar o cliente para o processod de cadastro.

Após isso um chat com o vendedor é aberto onde pode ocorrer negecociações ou esclarecimento de dúvidas.
Com todos os pontos em ordem iniciamos o processo de faturamento
## Atividades
1. O usuario entra no catalogo 
2. Seleciona o produto
3. Na tela do produto ele pode adicionar no carrinho 
4. Entra na tela de pagamento do carrinhho
5. Inicia o processo de faturamento


## Diagrama
```mermaid
graph TD;
    subgraph Comprador["Comprador"]
        InicioVenda[Início processo de venda] --> EscolherProduto[Escolher Produto]
        EscolherProduto --> Carrinho[Carrinho]
    end
    
    subgraph Sistema["Sistema"]
        Carrinho --> VerificaExistenciaConta{Possui Conta?}
        VerificaExistenciaConta -- Não --> Cadastrar[Criar conta]
    end
    
    subgraph Interacao["Interação Comprador-Vendedor"]
        VerificaExistenciaConta -- Sim --> Negociar[Negociação com o Vendedor]
        Cadastrar --> Negociar
    end
    
    subgraph Plataforma["Plataforma"]
        Negociar --> ProcessoFaturamento[Inicio do processo de Faturamento]
        ProcessoFaturamento --> FimVenda[Fim]
    end
```

# Processo de Faturamento 

O comprador deve enviar metade do valor do produto, que fica retido dentro da plataforma, após isso o vendedor começa o desenvolvimento, quando o produto está finalizado o consumidor é notificado e deve pagar a segunda parte do valor.

Quando a segunda parte do valor é paga o vendedor envia o produto, após a confirmação da entrega do produto por parte do consumidor o valor retido na plataforma é enviado para o vendedor com o desconto da plataforma

## Atividades
1. Comprador escolhe a forma de pagamento
2. Comprador faz o pagamento da primeira parcela
3. Vendedor inica o desenvolvimento
4. Comprador recebe a solicitação de pagamento da segunda parte
5. Caso o comprador pague a segunda parte o produto é entregue ao comprador
6. Caso contrário o processo de cancelamento se inicia
7. Inicio do processo de avaliação

## Diagrama
```mermaid
graph TD;
    subgraph Inicio["Plataforma"]
        Fat[Faturamento]-->PagamentoInicial[Comprador escolhe a forma de pagamento e faz o pagamento inicial]
    end
    
    subgraph Comprador["Comprador"]
        PagamentoInicial --> InicioDoDesenvolvimento[Vendedor ou Prestador de serviço começa o desenvolvimento da aplicação]
    end
    
    subgraph Vendedor["Vendedor"]
        InicioDoDesenvolvimento--> FimDoDev[Aviso de Desenvolvimento Finalizado]
    end
    
    subgraph Sistema["Sistema"]
        FimDoDev --> SolcitacaoPagamentoParte2{Comprador é solicitado para o pagamento da segund parte do valor do produto}
    end
    
    subgraph ProcessoComprador["Ações do Comprador"]
        SolcitacaoPagamentoParte2 --> |Pagamento é realizado|EntregaProd[Produto é entrege para o consumidor]
        SolcitacaoPagamentoParte2 -->|Pagamento não realizado| CancelamentoPorNaoPagamento[Inicio do processo de cancelamento]
    end
    
    subgraph Confirmacao["Confirmação e Fechamento"]
        EntregaProd -->|Comprador confirma recebimento| PagamentoAoVendedor[Vendedor recebe o valor, apos confirmação]
        PagamentoAoVendedor--> Avaliacao[Avaliação]
        Avaliacao--> Fim[Fim]
        CancelamentoPorNaoPagamento --> Fim
    end
```


# Processo de Avaliação
No processo de avaliação nós enviamos um formulário para o comprador, após um mês com produto/serviço em mãos, para registrar informações sobre a avaliação do produto e comentários que o comprador achar relevenate registrar

## Atividades
1. Um formulário é enviado ao comprador após 1 mês da compra produto
2. Comprador preenche o formulário com a avaliação do Produto, Vendedor e Plataforma
3. Registramos os dados

## Diagrama
```mermaid
graph TD;
    subgraph Sistema["Sistema"]
        A[1 Mês após o uso do projeto desenvolvido] --> B[Envio do formulário questionando sobre o Produto, Vendedor e Plataforma]
    end
    
    subgraph Comprador["Comprador"]
        B --> C[Dados obtidos]
    end
    
    subgraph Plataforma["Plataforma"]
        C --> D[Fim]
    end
```

# Processo de Cancelamento
Nesse processo nós recebemos a solicitação do cancelamento por alguma das partes envolvidas na compra, caso o vendedor seja o solicitante então a primeira parcela paga pelo comprador é devolvida para o comprador.

Caso o solicitante seja o próprio comprador então o valor pago da primeira parcela será direcionado ao o vendedor para compensar pelo período que ele passou desenvolvendo.

## Atividades
1. Solicitação de cancelamento
2. Caso o vendedor tenha solicitado, o valor será extornado ao cliente
3. Caso o cliente tenha solicitado, o valor pago anteriormente irá para o vendedor
   
```mermaid
graph TD;
    subgraph Inicio["Qualquer Parte"]
        A[Início: Solicitação de Cancelamento] --> B{Vendedor quem solicitou?}
    end
    
    subgraph Sistema["Sistema"]
        B --> |Sim| C[Notificação para o comprador]
        B --> |Não| D[Notificação para o vendedor]
    end
    
    subgraph Plataforma["Plataforma"]
        C --> E[O valor é extornado para o cliente]
        D --> F[Valor da metade inicial é pago ao vendedor]
    end
    
    subgraph Finalizacao["Finalização"]
        F --> Final[Fim da transação]
        E --> Final
    end
```

# Processo de Mudança de Tipo de Conta
Quando o recebemos a solicitação de alteração de conta de consumidor para vendedor, nós enviamos um formulário para cadastrar as informações técnicas do vendedor
Solicitamos também as informações bancárias do vendedor para os pagamentos e a opção do vendedor inserir portifólios, caso tenha, para os compradores poderem consultar antes de fazer a compra
E por fim o vendedor deve escolher pelo menos uma área de atuação.

## Atividades
1. Solicitação de mudança de conta
2. Preenchimento de informações técnicas
3. Preenchimento de informações bancárias
4. Solicitacão do Portólio de projetos
5. Validação das informações do usuário
6. Mudança de conta 
   
```mermaid
graph TD;
    subgraph Usuario["Usuário"]
        A[Mudança de conta] --> B[Solicitação de alteração de conta consumidor para vendedor]
    end
    
    subgraph Plataforma["Plataforma"]
        B --> C[Solicitação de informações técnica]
    end
    
    subgraph UsuarioVendedor["Usuário (Futuro Vendedor)"]
        C --> D[Solicitação de informações bancarias]
        D --> E[Inserir portfolio]
        E --> F[Escolha categoria de atuação]
    end
    
    subgraph Sistema["Sistema"]
        F --> G[Operação realizada]
    end
```
# Processo de Cadastro de Produto

O processo de cadastro de produto permite que o vendedor registre novos produtos ou serviços na plataforma, especificando detalhes como nome, descrição, preço, imagens e porcentagem de comissão destinada à plataforma. Esse processo garante que os produtos fiquem disponíveis para compra pelos consumidores.

## Atividades
1. O vendedor acessa sua conta na plataforma.
2. O vendedor entra na tela de cadastro de produtos.
3. O vendedor preenche as informações necessárias, incluindo:
   - Nome do produto/serviço
   - Descrição detalhada
   - Categoria
   - Preço
   - Porcentagem de comissão para a plataforma
   - Imagens do produto
   - Opções de estoque (caso aplicável)
4. O sistema valida os dados inseridos.
5. Caso os dados sejam válidos, o produto é cadastrado com sucesso e passa a ficar disponível na plataforma.
6. Caso haja alguma inconsistência, o sistema exibe uma mensagem de erro e solicita a correção das informações.


## Diagrama
```mermaid
graph TD;
    subgraph Vendedor["Vendedor"]
        A[Início do Cadastro de Produto] --> B[Acesso do vendedor à plataforma]
        B --> C[Abertura da tela de cadastro de produtos]
        C --> D[Preenchimento das informações do produto]
    end
    
    subgraph Sistema["Sistema"]
        D --> E{Validação das informações}
        E -->|Válido| F[Produto cadastrado com sucesso]
        E -->|Inválido| G[Erro exibido e solicita correção]
    end
    
    G --> D
    F --> H[Fim]
```
# Metodologia Ágil: 

A metodologia ágil escolhida foi Scrum e Kanban, escolhemos essas metodologias por que com a divisão do trabalho em sprints e histórias de usuário podemos ter uma evolução contínua e organizada, evitando retrabalho e tendo o progresso documentado para que possamos reaproveitar em momentos futuros. Somando isso com quadro Kanban podemos também facilitar o monitoramento e controle do fluxo de trabalho. Dessa forma podemos evoluir de uma maneira mais efetiva, sistemática e organizada, priorizando o feedback contínuo do cliente, que é coletado e integrado ao longo do projeto, com o apoio de protótipos, garantindo que o produto final atenda às reais necessidades e expectativas.



# Stakeholders do Sistema

## 1. Compradores
- **Impacto:** Nossa plataforma irá oferecer aos compradores uma grande variedade de produtos/serviços de tecnologia com segurança, interface intuitiva e avaliações confiáveis.

## 2. Vendedores
- **Impacto:** A plataforma proporcionará visibilidade e segurança para profissionais que oferecem produtos ou serviços tecnológicos, permitindo ampliar sua base de clientes e fortalecer sua presença digital.

## 3. Anunciantes
- **Impacto:** Através do nosso branding, a plataforma se tornará um ambiente estratégico para anúncios, oferecendo visibilidade qualificada para marcas interessadas no público-alvo do setor tecnológico.



# Técnica de Coleta de Requisitos

Para o TechSales, a técnica mais adequada para coleta de requisitos seria a combinação de Prototipação, questionário e Brainstorming.

## Justificativa:

1. **Prototipação:**
   - Será útil para desenvolver protótipos visuais e também colher feedbacks sobre o desenvolvimento.

2. **Questionários**
   - Questionários direcionados para vendedores e compradores de plataformas semelhantes. Será útil para entender as necessidades de cada um, e também oferecer uma plataforma melhor para ambos.

3. **Brainstorming**
   - Reuniões com a equipe para organizar e propor ideias e soluções da plataforma.

# Regras de Negócio


# Requisitos Funcionais

- **RF1:** O sistema deve permitir o cadastro de novos usuários.
- **RF2:** O sistema deve validar o formato do e-mail, autenticidade do documento e segurança da senha.
- **RF3:** O sistema deve permitir login de usuários cadastrados.
- **RF4:** O sistema deve permitir a alteração de conta de comprador para vendedor.
- **RF5:** O sistema deve oferecer suporte para recuperação de senha em caso de esquecimento.
- **RF6:** O sistema deve permitir que o usuário atualize suas informações pessoais.
- **RF7:** O sistema deve permitir que o usuário personalize as configurações de notificações.
- **RF8:** O sistema deve permitir que o usuário navegue entre as páginas.
- **RF9:** O sistema deve permitir que o vendedor adicione informações como portifólio, redes sociais, diplomas e conta bancária
- **RF10:** O sistema deve garantir a comunicação entre usuário e comprador.
- **RF11:** O sistema deve ser capaz de calcular a comissão por venda.
- **RF12:** O sistema deve gerar comprovantes de pagamento.
- **RF13:** O sistema deve permitir que o usuário cadastre as informações do cartão.
- **RF14:** O sistema deve permitir que o usuário escolha diferentes formas de pagamento, exemplo: cartão de crédito, transferência bancária e PIX.
- **RF15:** O sistema deve exibir os produtos cadastrados pelos vendedores.
- **RF16:** O sistema deve permitir que o usuário pesquise produtos específicos.
- **RF17:** O sistema deve permitir adicionar produtos ao carrinho de compras.
- **RF18:** O sistema deve permitir que compradores visualizem detalhes dos produtos.
- **RF19:** O sistema deve exibir os produtos em destaque.
- **RF20:** O sistema deve permitir que o usuário filtre os produtos por categoria e avaliação.
- **RF21:** O sistema deve exibir as avaliações.
- **RF22:** O sistema deve exibir as compras realizadas pelo usuário.
- **RF23:** O sistema deve permitir que o usuário filtre o produto do histórico de compras.
- **RF24:** O sistema deve notificar as novidades do site, caso o cliente cadastre seu email no newsletter.
- **RF25:** O sistema deve permitir que vendedores cadastrem produtos ex: nome, descrição, imagem, preço, categoria, detalhes adicionais e comissão da plataforma.
- **RF26:** O sistema deve permitir o upload de imagens para os produtos.
- **RF27:** O sistema deve permitir a edição e remoção de produtos cadastrados.
- **RF28:** O sistema deve permitir avaliação do produto, vendedor e plataforma.
- **RF29:** O sistema deve enviar dois formulários de avaliação, um imediamente após a compra do produto e outro 30 dias após a compra do produto, caso o comprador não tenha feito a avaliação
- **RF30:** O sistema deve permitir solicitações de cancelamento por compradores ou vendedores.
- **RF31:** O sistema deve processar reembolsos ou pagamentos conforme a origem do cancelamento.
- **RF32:** O sistema deve notificar as partes envolvidas sobre o cancelamento.

# Requisitos Não Funcionais

- **RNF01:** O sistema estará disponível 24 x 7, com disponibilidade de 99,98%.
- **RNF02:** O sistema será desenvolvido com a linguagem de programação Python.
- **RNF03:** Os dados serão armazenados em um banco de dados relacional SQL Server.
- **RNF04:** O sistema deverá atender às normas da LGPD.
- **RNF05:** O sistema deve suportar Gateways de Pagamento.
- **RNF06:** O sistema deve realizar backup diariamente dos dados.
- **RNF07:** O sistema deve ser implantado em um ambiente de computação em Nuvem.
- **RNF08:** As informações serão criptografadas.
- **RNF09:** O sistema deve utilizar a ferramenta Docker.
- **RNF10:** O sistema deve ter interface intuitiva, com fácil acesso às funções principais do sistema e com campos descritivos.
- **RNF11:** O sistema deve voltar ao ar em caso de falha em até 30 minutos.
- **RNF12:** O sistema deve suportar até 100.000 usuários simultâneos.
- **RNF13:** O sistema deve ser compatível com os principais navegadores (Chrome, Firefox, Safari, Edge).
- **RNF14:** A interface deve ser responsiva e funcionar em dispositivos móveis e desktop.
- **RNF15:** O sistema deve disponibilizar APIs para consulta de dados pessoais.
- **RNF16:** O sistema deve ser capaz de enviar e-mails automaticamente para notificações, confirmações e comunicados relevantes aos usuários. 
- **RNF17:** Os usuários serão identificados com email e senha. 
- **RNF18:** O tempo de resposta para o cadastro de um usuário será de até 3 segundos. 
- **RNF19:** O sistema deve permitir ao vendedor exportar seu histórico de vendas.
- **RNF20:** O sistema deve fornecer retornos de ação para o usuário em casos:
    - Compra
    - Venda
    - Produto adicionado ou removido no carrinho
    - Produto anunciado
    - Produto entregue
    - Atualização de informações
    - Avaliação
    - Cancelamento
    - Pagamento
    - Cadastro, Login ou Logout realizado
- **RNF21:** O sistema deve notificar o comprador sobre uma venda em até 5 segundos após a confirmação da compra.
- **RNF22:** O sistema deve possuir o calculo para a validação do CPF fornecido pelo usuário é válido.
- **RNF23:** O sistema deve validar a existencia da conta bancaria do usuario vendedor.
- **RNF24:** O sistema deve validar as informações do cartão de credito do comprador.
- **RNF25:** O sistema deve aceitar varios metodos de pagamento.
- **RNF26:**  O sistema deve verificar a nova senha com a anterior para realizar a troca de senha.
- **RNF27:** O sistema tem que conter sistema de aramazenamento de arquivos, para guardar os portifolios dos vendedores.
- **RNF28:** O sistema deve atualizar as informações diretamento no banco de dados em menos de 2 segundos.
- **RNF29:** O sistema deve verificar a data das entregas todos os dias para o envio dos formularios de avaliação.
- **RNF30:** O sistema deve enviar um e-mail ao usuário comprador 30 dias após a data da compra, caso a avaliação correspondente ainda não tenha sido realizada.
- **RNF31:** O sistema deve armazenar as avaliações e utilizar para algoritmos de recomendação.
- **RNF32:** O sistema deve ser capas de realizar filtros por meio das avaliações.
- **RNF33:** O sistema deve calcular juros para parcelamentos para certa quantidade de vezes.
- **RNF34:** O sistema deve retornar uma pesquisa feita pelo usuário em 2 segundos.
- **RNF35:** O sistema deve carregar a página do site em menos de 3 segundos.
- **RNF36:** O sistema deve processar pagamentos em menos de 10 segundos.

# Histórias de Usuário

 - **HU01** Como comprador quero poder me cadastrar na plataforma para fazer compras
 - **HU02** Como vendedor quero poder alterar meu tipo de conta para vender meus produtos
 - **HU03** Como usuário quero poder recuperar minha senha em caso de esquecimento
 - **HU04** Como usuário quero poder alterar minhas informações pessoais para deixa-las atualizadas
 - **HU05** Como usuário quero poder personalizar as configurações de notificação para deixa-las de minha preferência
 - **HU06** Como usuário quero receber notificações sobre novidades do site
 - **HU07** Como vendedor quero poder cadastrar meu portfólio, rede social e habilidades profissionais para atrair compradores
 - **HU08** Como vendedor quero poder cadastrar minhas informações bancárias para receber meu dinheiro
 - **HU09** Como comprador quero poder trocar mensagens com o vendedor para tirar dúvidas sobre o produto e negociar valores
 - **HU10** Como vendedor quero poder trocar mensagens com o comprador para tirar dúvidas sobre as regras de negócio do projeto
 - **HU11** Como comprador quero realizar o pagamento em duas etapas para garantir a entrega do produto
 - **HU12** Como vendedor quero receber meu dinheiro após a entrega do produto
 - **HU13** Como comprador quero receber um comprovante do meu pagamento para ter a garantia da minha transferência
 - **HU14** Como usuário quero cadastrar as minhas informações bancárias 
 - **HU15** Como comprador quero poder escolher diferentes formas de pagamento
 - **HU16** Como vendedor quero que meus produtos cadastrados sejam exibidos pelo sistema
 - **HU17** Como usuário quero poder navegar entre as páginas para descobrir os produtos
 - **HU18** Como vendedor quero acessar minhas vendas para administração
 - **HU19** Como usuário quero poder pesquisar por produtos para facilitar minha busca
 - **HU20** Como usuário quero poder adicionar produtos ao carrinho de compras para comprar futuramente
 - **HU21** Como comprador quero visualizar meu histórico de compras
 - **HU22** Como comprador quero poder visualizar mais detalhes sobre o produto para entender mais sobre o produto
 - **HU23** Como usuário quero poder filtrar produtos por categoria para facilitar minha busca
 - **HU24** Como usuário quero poder ver as avaliações dos produtos para identificar produtos com melhores avaliações
 - **HU25** Como usuário quero poder filtrar produtos no meu histórico de compras
 - **HU26** Como vendedor quero poder cadastrar meus produtos com detalhes e imagens para realizar vendas
 - **HU27** Como vendedor quero poder editar as informações de um produto cadastrado para manter as informações atualizadas
 - **HU28** Como vendedor quero poder deletar um produto cadastrado para manter meu catálogo limpo e atualizado
 - **HU29** Como comprador quero poder avaliar produtos já comprado para ajudar outros usuário
 - **HU30** Como comprador quero poder cancelar compras não finalizadas que não desejo comprar mais
 - **HU31** Como vendedor quero poder cancelar produtos não finalizadas que não desejo desenvolver mais
 - **HU32** Como usuário quero receber notificações sobre cancelamentos


## Regras de Negócio

- RN01: Todo usuário inicialmente é registrado como comprador.
- RN02: Todo usuario tem que se registrar com as seguintes informações:
Aqui está a lista de todos os campos do formulário de cadastro:
    - Nome Completo
    - CPF
    - Data de Nascimento
    - Telefone
    - E-mail
    - Senha
    - CEP
    - Estado
    - Cidade
    - Rua
    - Número
    - Complemento (opcional)
    - Bairro

- RN03: Para se tornar vendedor, o usuário deve fornecer informações técnicas, bancárias e portfólio.
- RN04: Um mesmo usuário não pode comprar e avaliar seus próprios produtos.
- RN05: O vendedor define a porcentagem de comissão para a plataforma valor minimo de 5%.
- RN06: Produtos com maior porcentagem de comissão recebem maior destaque na plataforma (produtos em destaque).
- RN07: Produtos com boa média de vendas e alta confiabilidade ganham espaço no painel de produtos confiaveis.
- RN08: Todo pagamento é dividido em duas etapas (metade inicial, metade final).
- RN09: O valor da primeira etapa será retida até a confirmação da segunda etapa.
- RN10: A segunda metade só é solicitada após o vendedor finalizar o desenvolvimento/preparação.
- RN11: O valor da comissão será descontada do valor final pago, após a confirmação da segunda etapa.
- RN12: O valor é liberado para o vendedor somente após confirmação de entrega pelo comprador.
- RN13: Se o vendedor solicitar cancelamento, o valor pago é estornado integralmente ao comprador.
- RN14: Se o comprador solicitar cancelamento, o valor da primeira parcela é destinado ao vendedor como compensação com a taxa do produto.
- RN15: Após a entrega do produto, não é possível realizar cancelamento.
- RN16: O formulário de avaliação é enviado ao comprador 30 dias após a entrega, caso o produto ainda não tenha sido avaliado.
- RN17: Apenas compradores que finalizaram a compra podem avaliar produtos e vendedores.
- RN18: Avaliações são consideradas no algoritmo de destaque de produtos e vendedores.
- RN19: Todos os produtos devem pertencer a pelo menos uma categoria.
- RN20: O cadastro de produto deve conter os seguintes campos:
    - Nome do Produto/Serviço
    - Categoria
    - Subcategoria
    - Descrição Curta
    - Descrição Detalhada
    - Tags
    - Imagem Principal
    - Preço
    - Comissão da Plataforma
    - Desconto
    - Preço Final
    - Prazo de Entrega (Valor)
    - Prazo de Entrega (Unidade)
    - O que está incluído
    - O que não está incluído
    - Requisitos para o Comprador
- RN21: Imagens de produtos devem seguir padrões definidos (dimensões, tamanho).
- RN22: Descrições de produtos devem ter um mínimo de caracteres para garantir informações adequadas.
- RN23: O vendedor dispõe de um prazo adicional de 7 (sete) dias corridos, após o término do prazo de entrega estipulado no cadastro do produto, para efetuar a entrega.
- RN24: Caso o produto não seja entregue dentro do prazo estabelecido (incluindo o prazo adicional de 7 dias corridos), o valor pago será integralmente reembolsado ao comprador. Adicionalmente, o vendedor será penalizado com uma redução em sua avaliação geral e a taxa de comissão devida à plataforma será majorada na venda subsequente.



# Telas
[Link para o Figma](https://www.figma.com/design/GuRgTCdNa190YvrwySZECE/TechSalePrototype?node-id=0-1&t=MzKhJ5a3LGIZXGM9-1)
