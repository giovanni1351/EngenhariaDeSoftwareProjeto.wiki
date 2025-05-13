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


# Telas
[Link para o Figma](https://www.figma.com/proto/GuRgTCdNa190YvrwySZECE/TechSalePrototype?node-id=1-206&t=JLEv2V37cKdZ74rR-1)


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
        SolcitacaoPagamentoParte2 --> |Pagamento é realizado|EntregaProd[Produto é entrege para o consumidor]
        SolcitacaoPagamentoParte2 -->|Pagamento não realizado| CancelamentoPorNaoPagamento[Inicio do processo de cancelamento]
    end
    
    subgraph Vendedor["Vendedor"]
        InicioDoDesenvolvimento--> FimDoDev[Aviso de Desenvolvimento Finalizado]
    end
    
    subgraph Sistema["Sistema"]
        FimDoDev --> SolcitacaoPagamentoParte2{Comprador é solicitado para o pagamento da segund parte do valor do produto}
        Avaliacao-->|Não| VerificaDataCompra{Verifica 30 dias da compra}
        VerificaDataCompra-->|Sim| EnviarAvaliação[Email enviado para Verificação para o usuario]
        EnviarAvaliação --> Avaliacao
    end
    
    
    subgraph Confirmacao["Confirmação e Fechamento"]
        EntregaProd -->|Comprador confirma recebimento do produto| PagamentoAoVendedor[Vendedor recebe o valor, apos confirmação]
        PagamentoAoVendedor--> Avaliacao{Avaliação feita?}
        Avaliacao-->|Sim| Fim[Fim]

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
        A[Envio do formulário questionando sobre o Produto, Vendedor e Plataforma] --> B{Comprador Respondeu?}
        B --> |Não| F[Sistema aguarda 30 dias e reeenvia o formulário]
        F --> G{Comprador Respondeu?}
        
        
    end
    
    subgraph Comprador["Comprador"]
        B -->|Sim| C[Dados obtidos]
        
    end
    
    subgraph Plataforma["Plataforma"]
        C --> D[Fim]
        G -->|Sim| C
        G -->|Não| D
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
    subgraph Cancelamento["Cancelamento"]
    end

    subgraph Inicio["Qualquer Parte"]
        A[Início: Solicitação de Cancelamento] --> B{Vendedor quem solicitou?}
    end
    
    subgraph Sistema["Sistema"]
        B --> |Sim| C[Notificação para o comprador]
        B --> |Não| D[Notificação para o vendedor]
    end
    subgraph Vendedor["Vendedor"]
        Atrazo[Vendedor não entregou dentro do prazo] --> C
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

A metodologia ágil escolhida foi uma combinação do Scrum e Kanban.
Escolhemos essas metodologias por que com o trabalho dividido em sprints e histórias de usuário e recebendo feedbacks constantes do cliente sobre o nosso projeto, com o apoio de protótipos, nós podemos ter uma evolução constante e incremental, evitando retrabalho e documentando nosso progresso para que possamos reaproveitar em momentos futuros, garantindo que o resultado final atenda as todas necessidades e expectativas.
Somando isso com o quadro Kanban podemos facilitar o monitoramento dos avanços da equipe e controle do fluxo de trabalho. Assim nossa evolução, além de mais efetiva, será também mais organizada.

# Stakeholders do Sistema

## 1. Compradores
- **Impacto:** Nossa plataforma irá oferecer aos compradores uma grande variedade de produtos/serviços de tecnologia com segurança, interface intuitiva e avaliações confiáveis.

## 2. Vendedores
- **Impacto:** A plataforma proporcionará visibilidade e segurança para profissionais que oferecem produtos ou serviços tecnológicos, permitindo ampliar sua base de clientes e fortalecer sua presença digital.

## 3. Pagamento

- **Impacto** A presença de um stakeholder de pagamento impacta diretamente a segurança, usabilidade e viabilidade financeira do sistema, garantindo transações confiáveis e conformidade com normas. Sem ele, o risco de falhas operacionais e legais aumenta significativamente.



# Técnica de Coleta de Requisitos

Para o TechSales, a técnica mais adequada para coleta de requisitos seria a combinação de Prototipação, questionário e Brainstorming.

## Justificativa:

1. **Prototipação:**
   - Será útil para desenvolver protótipos visuais, facilitando a validação de ideias com os futuros usuários e obter feedback rápido de stakeholders. Além de ajudar a identificar ajustes de usabilidade. 

2. **Questionários:**
   - Os questionários serão divulgados em comunidades abertas de tecnologia, e usados para coletar feedbacks rápidos e em larga escala sobre as necessidades e desejos que usuários de outras plataformas possuem.


3. **Brainstorming:**
   - Reuniões com a equipe para organizar e propor ideias e soluções da plataforma.


# Requisitos Funcionais

- **RF01:** O sistema deve permitir o cadastro de novos usuários.
- **RF02:** O sistema deve permitir login de usuários cadastrados.
- **RF03:** O sistema deve permitir a alteração de conta de comprador para vendedor.
- **RF04:** O sistema deve oferecer suporte para recuperação de senha em caso de esquecimento.
- **RF05:** O sistema deve permitir que o usuário atualize suas informações pessoais.
- **RF06:** O sistema deve permitir que o usuário personalize as configurações de notificações.
- **RF07:** O sistema deve permitir que o usuário navegue entre as páginas.
- **RF08:** O sistema deve permitir que o vendedor adicione informações como portifólio, redes sociais, diplomas e conta bancária.
- **RF09:** O sistema deve permitir que o comprador e o vendedor troquem mensagens através de um chat.
- **RF10:** O sistema deve ser capaz de calcular a comissão por venda.
- **RF11:** O sistema deve gerar comprovantes de pagamento.
- **RF12:** O sistema deve permitir que o usuário cadastre as informações do cartão.
- **RF13:** O sistema deve permitir que o usuário escolha diferentes formas de pagamento, exemplo: cartão de crédito, transferência bancária e PIX.
- **RF14:** O sistema deve exibir os produtos cadastrados pelos vendedores.
- **RF15:** O sistema deve permitir que o usuário pesquise produtos específicos.
- **RF16:** O sistema deve permitir adicionar produtos ao carrinho de compras.
- **RF17:** O sistema deve permitir que compradores visualizem detalhes dos produtos.
- **RF18:** O sistema deve exibir os produtos em destaque.
- **RF19:** O sistema deve permitir que o usuário filtre os produtos por categoria e avaliação.
- **RF20:** O sistema deve exibir as avaliações.
- **RF21:** O sistema deve exibir as compras realizadas pelo usuário.
- **RF22:** O sistema deve permitir que o usuário filtre o produto do histórico de compras.
- **RF23:** O sistema deve notificar as novidades do site, caso o cliente cadastre seu email no newsletter.
- **RF24:** O sistema deve permitir que vendedores cadastrem produtos ex: nome, descrição, imagem, preço, categoria, detalhes adicionais e comissão da plataforma.
- **RF25:** O sistema deve permitir o upload de imagens para os produtos.
- **RF26:** O sistema deve permitir a edição e remoção de produtos cadastrados.
- **RF27:** O sistema deve permitir avaliação do produto, vendedor e plataforma.
- **RF28:** O sistema deve permitir solicitações de cancelamento por compradores ou vendedores.
- **RF29:** O sistema deve notificar as partes envolvidas sobre o cancelamento.
- **RF30:** O sistema deve disparar e-mails automaticamente alertando os usuários sobre comunicados importantes.

# Requisitos Não Funcionais

- **RNF01:** O sistema estará disponível 24 x 7, com disponibilidade de 99,98%.
- **RNF02:** O sistema será desenvolvido com a linguagem de programação Python.
- **RNF03:** Os dados serão armazenados em um banco de dados relacional SQL Server.
- **RNF04:** O sistema deverá atender às normas da LGPD.
- **RNF05:** O sistema deve realizar backup diariamente dos dados.
- **RNF06:** O sistema deve ser implantado em um ambiente de computação em Nuvem.
- **RNF07:** As informações serão criptografadas.
- **RNF08:** O sistema deve utilizar a ferramenta Docker.
- **RNF09:** O sistema deve ter interface intuitiva, com fácil acesso às funções principais do sistema e com campos descritivos.
- **RNF10:** O sistema deve voltar ao ar em caso de falha em até 30 minutos.
- **RNF11:** O sistema deve suportar até 100.000 usuários simultâneos.
- **RNF12:** O sistema deve ser compatível com os principais navegadores (Chrome, Firefox, Safari, Edge).
- **RNF13:** A interface deve ser responsiva e funcionar em dispositivos móveis e desktop. 
- **RNF14:** Os usuários serão identificados com email e senha. 
- **RNF15:** O tempo de resposta para o cadastro de um usuário será de até 3 segundos. 
- **RNF16:** O sistema deve fornecer retornos de ação para o usuário em casos:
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
- **RNF17:** O sistema deve notificar o comprador sobre uma venda em até 5 segundos após a confirmação da compra.
- **RNF18:** O sistema deve possuir o calculo para a validação do CPF fornecido pelo usuário é válido.
- **RNF19:** O sistema deve validar a existencia da conta bancaria do usuario vendedor.
- **RNF20:** O sistema deve validar as informações do cartão de credito do comprador.
- **RNF21:** O sistema deve verificar a nova senha com a anterior para realizar a troca de senha.
- **RNF22:** O sistema tem que conter sistema de aramazenamento de arquivos, para guardar os portifolios dos vendedores.
- **RNF23:** O sistema deve atualizar as informações diretamento no banco de dados em menos de 2 segundos.
- **RNF24:** O sistema deve verificar a data das entregas todos os dias para o envio dos formularios de avaliação.
- **RNF25:** O sistema deve armazenar as avaliações e utilizar para algoritmos de recomendação.
- **RNF26:** O sistema deve retornar uma pesquisa feita pelo usuário em 2 segundos.
- **RNF27:** O sistema deve carregar a página do site em menos de 3 segundos.
- **RNF28:** O sistema deve processar pagamentos em menos de 10 segundos.
- **RNF29:** O sistema deve validar o formato do e-mail, autenticidade do documento e segurança da senha.


# Regras de Negócio

- **RN01** : Todo usuário inicialmente é registrado como comprador.
- **RN02** : Todo usuario tem que se registrar com as seguintes informações:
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

- **RN03** : Para se tornar vendedor, o usuário deve fornecer informações técnicas, bancárias e portfólio.
- **RN04** : Um mesmo usuário não pode comprar e avaliar seus próprios produtos.
- **RN05** : O vendedor define a porcentagem de comissão para a plataforma valor minimo de 5%.
- **RN06** : Produtos com maior porcentagem de comissão recebem maior destaque na plataforma (produtos em destaque).
- **RN07** : Produtos com boa média de vendas e alta confiabilidade ganham espaço no painel de produtos confiaveis.
- **RN08** : Todo pagamento é dividido em duas etapas (metade inicial, metade final).
- **RN09** : O valor da primeira etapa será retida até a confirmação da segunda etapa.
- **RN10** : A segunda metade só é solicitada após o vendedor finalizar o desenvolvimento/preparação.
- **RN11** : O valor da comissão será descontada do valor final pago, após a confirmação da segunda etapa.
- **RN12** : O valor é liberado para o vendedor somente após confirmação de entrega pelo comprador.
- **RN13** : Se o vendedor solicitar cancelamento, o valor pago é estornado integralmente ao comprador.
- **RN14** : Se o comprador solicitar cancelamento, o valor da primeira parcela é destinado ao vendedor como compensação com a taxa do produto.
- **RN15** : Após a entrega do produto, não é possível realizar cancelamento.
- **RN16** : O formulário de avaliação é enviado ao comprador 30 dias após a entrega, caso o produto ainda não tenha sido avaliado.
- **RN17** : Apenas compradores que finalizaram a compra podem avaliar produtos e vendedores.
- **RN18** : Avaliações são consideradas no algoritmo de destaque de produtos e vendedores.
- **RN19** : Todos os produtos devem pertencer a pelo menos uma categoria.
- **RN20** : O cadastro de produto deve conter os seguintes campos:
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
- **RN21** : Imagens de produtos devem seguir padrões definidos (dimensões, tamanho).
- **RN22** : Descrições de produtos devem ter um mínimo de caracteres para garantir informações adequadas.



# Histórias de Usuário

 - **HU01:** Como comprador quero poder me cadastrar na plataforma para fazer compras.
 - **HU02:** Como vendedor quero poder alterar meu tipo de conta para vender meus produtos.
 - **HU03:** Como usuário quero poder recuperar minha senha em caso de esquecimento.
 - **HU04:** Como usuário quero poder alterar minhas informações pessoais para deixa-las atualizadas.
 - **HU05:** Como usuário quero poder personalizar as configurações de notificação para deixa-las de minha preferência.
 - **HU06:** Como usuário quero receber notificações sobre novidades do site.
 - **HU07:** Como vendedor quero poder cadastrar meu portfólio, rede social e habilidades profissionais para atrair compradores.
 - **HU08:** Como vendedor quero poder cadastrar minhas informações bancárias para receber meu dinheiro.
 - **HU09:** Como comprador quero poder trocar mensagens com o vendedor para tirar dúvidas sobre o produto e negociar valores.
 - **HU10:** Como vendedor quero poder trocar mensagens com o comprador para tirar dúvidas sobre as regras de negócio do projeto.
 - **HU11:** Como vendedor quero receber meu dinheiro após a entrega do produto.
 - **HU12:** Como comprador quero receber um comprovante do meu pagamento para ter a garantia da minha transferência.
 - **HU13:** Como usuário quero cadastrar as minhas informações bancárias.
 - **HU14:** Como comprador quero poder escolher diferentes formas de pagamento.
 - **HU15:** Como vendedor quero que meus produtos cadastrados sejam exibidos pelo sistema.
 - **HU16:** Como usuário quero poder navegar entre as páginas para descobrir os produtos.
 - **HU17:** Como vendedor quero acessar minhas vendas para administração.
 - **HU18:** Como usuário quero poder pesquisar por produtos para facilitar minha busca.
 - **HU19:** Como usuário quero poder adicionar produtos ao carrinho de compras para comprar futuramente.
 - **HU20:** Como comprador quero visualizar meu histórico de compras.
 - **HU21:** Como comprador quero poder visualizar mais detalhes sobre o produto para entender mais sobre o produto.
 - **HU22:** Como usuário quero poder filtrar produtos por categoria para facilitar minha busca.
 - **HU23:** Como usuário quero poder ver as avaliações dos produtos para identificar produtos com melhores avaliações.
 - **HU24:** Como usuário quero poder filtrar produtos no meu histórico de compras.
 - **HU25:** Como vendedor quero poder cadastrar meus produtos com detalhes e imagens para realizar vendas.
 - **HU26:** Como vendedor quero poder editar as informações de um produto cadastrado para manter as informações atualizadas.
 - **HU27:** Como vendedor quero poder deletar um produto cadastrado para manter meu catálogo limpo e atualizado.
 - **HU28:** Como comprador quero poder avaliar produtos já comprado para ajudar outros usuário.
 - **HU29:** Como comprador quero poder cancelar compras não finalizadas que não desejo comprar mais.
 - **HU30:** Como vendedor quero poder cancelar produtos não finalizadas que não desejo desenvolver mais.
 - **HU31:** Como usuário quero receber notificações sobre cancelamentos.




# Diagrama de Contexto:


## Avaliação:
![Imagem de exemplo](Imagens/Diagrama_de_Contexto/Avaliacao.png)

## Cadastro de Produtos:
![Imagem de exemplo](Imagens/Diagrama_de_Contexto/CadastroDeProduto.png)

## Cadastro:
![Imagem de exemplo](Imagens/Diagrama_de_Contexto/Cadastro.png)

## Cancelamento:
![Imagem de exemplo](Imagens/Diagrama_de_Contexto/Cancelamento.png)

## Faturamento:
![Imagem de exemplo](Imagens/Diagrama_de_Contexto/Faturamento.png)

## Login:
![Imagem de exemplo](Imagens/Diagrama_de_Contexto/Login.png)

## Mudança de Conta:
![Imagem de exemplo](Imagens/Diagrama_de_Contexto/MudancaDeConta.png)

## Venda:
![Imagem de exemplo](Imagens/Diagrama_de_Contexto/Venda.png)

# Casos de Uso

![Imagem de exemplo](Imagens/casos_de_uso.drawio.png)

## Caso de uso 1 | UC-01 :   Gerenciar Carrinho

|Identificador|UC-01|
|-------------|-----|
|Função|Permitir que o cliente consiga fazer o gerenciamento (Inserir, Editar ou remover ) do carrinho dos produtos.|
|Atores|Cliente|
|Pré Condição|1. Estar logado. <br> 2. Produto cadastrado na plataforma.|
|Pós Condição|Carrinho atualizado para o cliente|
|Fluxo Principal|1. Cliente acessa a pagina do produto <br>2. Cliente clica no botão de adicionar no carrinho <br>3. Sistema adiciona o produto no carrinho|
|Fluxo Alternativo 1|1. Cliente Acessa a tela do carrinho <br> 2. Cliente realiza a atualização do produto <br> 3. Sistema realiza a atualização|
|Fluxo Alternativo 2|1. Cliente Acessa a tela do carrinho <br> 2. Cliente realiza a remoção do produto <br> 3. Sistema realiza a remoção|

## Caso de uso 2 | UC-02 :   Comprar produto
|Identificador|UC02|
|-------------|-----|
|Função|Permitir que o comprador adquira produtos ou serviços na plataforma.|
|Atores|Comprador, Vendedor e Gateway de Pagamento.|
|Pré Condição|1. Comprador deve estar logado. <br> 2. O produto deve estar cadastrado na plataforma |
|Pós Condição|1. Produto adicionado ao histórico de compras do comprador<br>2. Produto adicionado ao historico de venda do vendedor <br> 3. Produto entregue.|
|Fluxo Principal|1. Comprador acessa a pagina do produto. <br> 2. Comprador clica no botão de "Comprar Agora" <br>3. Sistema adiciona o produto no carrinho <br>4. Sistema inicia o processo de pagamento <br> 5. Comprador insere as informações de pagamento <br> 6. Sistema verifica a integridade dos dados <br> 7. Gateway de pagamento realiza a transação <br>8 Sistema guarda o valor até a finalização da entrega<br>9. Comprador realiza a primeira etapa de pagamento <br> 10. Comprador Inicia chat com o vendedor <br> 11. Comprador paga a segunda etapa apos entrega do produto <br> 12. Gateway de pagamento realiza a transação<br> 13. Sistema remove o produto do carrinho|
|Fluxo Alternativo 1|1. Comprador acessa o carrinho <br> 2. Comprador clica em "Prossegir para o Pagamento"<br> 3. Segue fluxo pincipal a partir do item 5|
|Fluxo Alternativo 2|1. Comprador inicial chat com o vendedor <br>2. Inicial o fluxo principal a partir do item 3|
|Fluxo de Exceção 1| 1. Comprador Cancela a compra <br> 2. Inicia processo de cancelamento|
|Fluxo de Exceção 2| 1. Vendedor cancela a venda <br>  2. Iniciar processo de cancelamento|
|Fluxo de Exceção 3| 1. Vendedor não entrega produto a tempo <br> 2. Inicia processo de cancelamento|


## Caso de uso 3 | UC-03 :  Avaliar Produto
|Identificador|UC-03|
|-------------|-----|
|Função|Avaliar produto comprado.|
|Atores|Comprador|
|Pré Condição|1. Comprador logado. <br>2. Compra realizada do determinado produto.|
|Pós Condição|Produto é rankeado a partir das avaliações.|
|Fluxo Principal|1. Sistema envia um e-mail <br>2. Comprador acessa o link recebido <br> 3. Comprador preenche os campos do formulario <br> 4. Comprador clica em "Enviar Avaliação" <br> 5. Sistema computa a avaliação |
|Fluxo Alternativo|1. Sistema envia um e-mail <br>2. Comprador não acessa o link recebido <br>3. Sistema envia outro email após 30 dias sem resposta <br>4. Comprador acessa o link recebido<br> 4. Comprador preenche os campos do formulario <br> 5. Comprador clica em "Enviar Avaliação" <br> 6. Sistema computa a avaliação |



## Caso de uso 4 | UC-04 :  Abrir Chat


|Identificador|UC-04|
|-------------|-----|
|Função|Conversa entre ambas as partes da negociação.|
|Atores|Cliente, Vendedor|
|Pré Condição| 1. Comprador Logado. <br>2. Produto cadastrado na plataforma|
|Fluxo Principal|1. Comprador acessa a pagina do produto<br> 2. Comprador clica no botão "Iniciar Chat com o Vendedor" <br> 3. Sistema cria uma instancia de chat com ambas as partes <br> 4. Vendedor e Cliente se comunicam|



## Caso de uso 5 | UC-05 :  Gerenciar perfil

|Identificador|UC-05|
|-------------|-----|
|Função|Atualizar informações do perfil|
|Atores|Cliente, Vendedor|
|Pré Condição|Estar logado|
|Pós Condição|Informações atualizadas|
|Fluxo Principal|1. Usuario acessa a pagina de configuração de conta <br> 2. Usuario realiza as mudanças <br>3. Usuario submete as modificações <br> 4. Sistema realiza a operação desejada|


## Caso de uso 6 | UC-06 : Cancelar Transação


|Identificador|UC-06|
|-------------|-----|
|Função|Cancelar a operação de venda ou compra|
|Atores|Cliente, Vendedor|
|Pré Condição|1. Usuario logado <br> 2. Primeira etapa da compra de um produto ja realizada|
|Pós Condição|Venda cancelada, historicos de compra do cliente atualizado e historico de vendas do vendedor atualizado |
|Fluxo Principal|1. Comprador Acessa o historico de compras <br> 2. Comprador clica em "Cancelar" no produto em andamento <br>3. Sistema mostra uma mensagem de confirmação<br>4. sistema inicia  pagamento ao vendedor do valor da primeira etapa de compra<br> 5. Sistema notifica vendedor sobre o cancelamento|
|Fluxo Alternativo 1|1. Vendedor acessa a pagina de vendas<br> 2. Vendedor clica no botão de "Cancelar" no produto em andamento ou em produção <br>3. Sistema mostra uma mensagem de confirmação <br>4. Sistema reembolsa o valor da primeira etapa de compra ao comprador|
|Fluxo Alternativo 2|1. Sistema verifica data de entrega <br> 2. Enviar Aviso ao vendedor <br>3. Valor é reembolsado para o comprador |



## Caso de uso 7 | UC-07 : Entregar Produto

|Identificador|UC-07|
|-------------|-----|
|Função|Entragar o produto desenvolvido pelo vendedor.|
|Atores|Vendedor, Comprador|
|Pré Condição|Compra do produto realizada.|
|Pós Condição|1. Venda concluida<br> 2. Produto entregue para o cliente <br>3. Status na tela de historico de vendas do vendedor como concluido<br>4. Segunda etapa do processo de venda realizada|
|Fluxo Principal|1. Vendedor acessa a pagina de vendas <br> 2. Vendedor clica no botão "Marcar Entregue"<br> 3. Sistema mostra uma modal com os campos para realizar a entregua <br>4. Vendedor faz o upload da entrega <br> 5. Sistema computa entrega <br> 6. Sistema inicia processo de avaliar produto|



## Caso de uso 8 | UC-08 : Virar Vendedor


|Identificador|UC-08|
|-------------|-----|
|Função|Mudar o tipo de conta de comprador para vendedor.|
|Atores|Comprador|
|Pré Condição|1. Usuário logado <br> 2. Usuário ser do tipo comprador|
|Pós Condição|Conta de comprador vira vendedor|
|Fluxo Principal|1. Comprador acessa a tela de perfil <br>2. Comprador clica no botão "Tornar-se Vendedor" <br> 3. Sistema mostra uma modal com um formulario para preencher as informações de vendedor <br> 4. Comprador preenche informações solicitadas <br> 5. Comprador submete a Solicitação <br> 6. Sistema realiza a mudança do tipo de conta|



## Caso de uso 9 | UC-09 : Gerenciar Produto

|Identificador|UC-09|
|-------------|-----|
|Função|Gerenciar os produtos (Criar, Deletar ou Atualizar)|
|Atores|Vendedor|
|Pré Condição|Vendedor logado|
|Pós Condição|Atualização feita nos produtos do vendedor|
|Fluxo Principal|1. Vendedor acessa a tela de cadastro de produto<br> 2. Sistema disponibiliza um formulario para cadastrar as informações <br> 3. Vendedor preenche o formulario <br> 4. Vendedor submete a criação do produto <br> 5. Sistema realiza a operação de criar produto <br> |
|Fluxo Alternativo 1|1. Vendedor acessa a tela de produtos cadastrados <br> 2. Vendedor seleciona produto para realizar alteração <br> 3. Sistema disponibiliza formulario para mudança <br> 4. Vendedor preenche as informações a serem atualizadas <br> 5. Vendedor submete atualização <br> 6. Sistema realiza a operação de atualizar produto |
|Fluxo Alternativo 2|1. Vendedor acessa a tela de produtos <br> 2. Vendedor clicka em Excluir <br> 3. Sistema mostra uma tela de confirmação <br> 4. Vendedor confirma <br> 5. Sistema realiza a remoção do produto|


## Caso de uso 10 | UC-10 : Visualizar histórico de compras 

|Identificador|UC-10|
|-------------|-----|
|Função|Permitir que o comprador visualize seu histórico de compras realizadas na plataforma.|
|Atores|Comprador|
|Pré Condição|Comprador deve estar logado.|
|Pós Condição|Histórico de compras exibido para o comprador.|
|Fluxo Principal|1. Comprador acessa a área de histórico de compras, clicando em "Minhas compras". <br> 2.  lista de compras realizadas, ordenadas por data mais recente. 


## Caso de uso 11 | UC-11 : Visualizar histórico de vendas 

|Identificador|UC-11|
|-------------|-----|
|Função|Permitir que o vendedor visualize seu histórico de vendas realizadas na plataforma.|
|Atores|Vendedor|
|Pré Condição| Vendedor deve estar logado.|
|Pós Condição| Histórico de vendas exibido para o vendedor.|
|Fluxo Principal|1. Vendedor acessa a área de histórico de vendas, clicando em "Minhas vendas". <br> 2. Sistema exibe lista de vendas realizadas|

# Diagrama de Classe de Dominio

```mermaid
classDiagram
    class Comprador {
        -id: int
        -nomeCompleto: string
        -cpf: string
        -dataNascimento: date
        -telefone: string
        -email: string
        -senha: string
        -ativo: bool
        -Endereço: string
    }
    class Vendedor {
        -id: int
        -nomeCompleto: string
        -cpf: string
        -dataNascimento: date
        -telefone: string
        -email: string
        -senha: string
        -ativo: bool
        -Endereço: string
        -infoTecnica: string
        -contaBancaria: string
        -portifolio: string
        -portifolioLink: string
    }
    class Produto {
        -id: int
        -nome: string
        -descricaoCurta: string
        -descricaoDetalhada: string
        -preco: float
        -comissao: float
        -desconto: float
        -precoFinal: float
        -prazoEntregaValor: int
        -prazoEntregaUnidade: string
        -inclui: string
        -naoInclui: string
        -requisitosComprador: string
        -categoria: string
        -urlImagem: string
    }

    class Carrinho {
        -id: int
    }
    class Pedido {
        -id: int
        -status: string
        -dataCriacao: date
    }
    class Pagamento {
        -id: int
        -valor: float
        -status: string
        -dataPagamento: date
        -formaPagamento: string
    }
    class Avaliacao {
        -id: int
        -nota: int
        -comentario: string
        -data: date
    }

    Vendedor "1" --o "*" Produto : cadastra
    Comprador "1" --o "1" Carrinho : possui
    Carrinho "1" --o "*" Pedido : possui
    Pedido "1" --o "1" Pagamento : possui
    Pedido "*" --o "1" Vendedor : realiza
    Pedido "1" --o "1..*" Produto : possui
    Produto "1" --o "*" Avaliacao : recebe
    Avaliacao "*" --o "1" Comprador : realiza
    
```

# Descrição das Classes

## Comprador
Representa o usuário que realiza compras na plataforma. Todo usuário inicialmente é registrado como comprador, podendo posteriormente se tornar vendedor. O comprador possui um carrinho de compras, pode realizar pedidos e fazer avaliações dos produtos adquiridos.

## Vendedor
Representa o usuário que cadastra e vende produtos na plataforma. O vendedor possui informações técnicas específicas, conta bancária para recebimentos e portfólio para demonstrar suas habilidades. Pode cadastrar múltiplos produtos e receber avaliações sobre seus produtos.

## Produto
Representa os itens ou serviços disponíveis para venda na plataforma. Cada produto possui informações detalhadas como preço, comissão para a plataforma, prazo de entrega, requisitos e descrições. Produtos com maior comissão recebem maior destaque na plataforma.

## Carrinho
Representa o carrinho de compras do comprador, onde são armazenados temporariamente os produtos que o comprador deseja adquirir. Cada comprador possui um único carrinho, que pode conter múltiplos produtos.

## Pedido
Representa uma transação de compra realizada pelo comprador. O pedido possui um status que indica seu estágio (em andamento, finalizado, cancelado) e está associado a um ou dois pagamentos (primeira e segunda parcela). Cada pedido pertence a um comprador e um vendedor.

## Pagamento
Representa as transações financeiras realizadas na plataforma. Cada pedido pode ter um ou dois pagamentos (primeira e segunda parcela). O pagamento possui informações sobre valor, status, data e forma de pagamento.

## Avaliação
Representa as avaliações feitas pelos compradores sobre os produtos adquiridos. As avaliações incluem nota e comentário, e são utilizadas para ranquear produtos e vendedores na plataforma. Um comprador não pode avaliar seus próprios produtos.


# Objetivo do Documento:

Este projeto tem como objetivo principal definir e documentar a arquitetura de software de um sistema, por meio da escolha e justificativa de padrões arquiteturais adequados à sua proposta. Busca-se organizar de forma estruturada os componentes do sistema, identificando suas camadas, serviços e relacionamentos, a fim de garantir uma arquitetura coesa, escalável e de fácil manutenção. Além disso, o documento visa detalhar os requisitos não funcionais que influenciaram as decisões arquiteturais, como desempenho, segurança, manutenibilidade e interoperabilidade, assegurando que a solução atenda às necessidades técnicas e de negócio de forma eficiente.


# Escolha de Padrões Arquiteturais:

A arquitetura escolhida foi Arquitetura em Camadas (3 camdadas), sendo elas apresentação, lógica de negócio e acesso a dados. Essa estrutura facilita a organização do sistema, separando responsabilidades e promovendo um desenvolvimento mais limpo e sustentável. 
Entre as principais vantagens dessa abordagem estão: facilidade de manutenção, possibilidade de substituir ou atualizar uma camada sem afetar as demais, desenvolvimento paralelo entre equipes e maior organização do código.


# Projeto de Arquitetura:

Descrição das camadas e seus componentes:

- Camada de Apresentação:
Responsável pela interação com o usuário, tratando a entrada e a saída de dados. Engloba interfaces gráficas (como páginas web ou aplicativos móveis), sendo encarregada de exibir informações e capturar ações do usuário, como cliques e preenchimento de formulários.

- Camada de Lógica de Negócio:
Tem como função processar as regras de negócio da aplicação. É responsável por decisões como validar dados, verificar se um usuário já existe antes do cadastro. Atua como intermediária entre a apresentação e os dados, centralizando a lógica da aplicação.

- Camada de Acesso a Dados:
Gerencia a comunicação com o banco de dados ou outros sistemas de armazenamento. Executa operações como SELECT, INSERT, UPDATE e DELETE. Sua principal responsabilidade é abstrair o acesso aos dados, permitindo que a lógica de negócio não dependa diretamente da forma como os dados são armazenados ou recuperados.


Camada de Apresentação: (Olhar nossas interfaces)
Tela de Cadastro
Tela de Login
Tela do Carrinho
Tela de Pagamento(sera que podemos juntar carrinho com pagamento?)
Tela Historico de Compras
Tela Listagem de Produtos (exibir os produtos)
Tela de Mudança de Conta
Tela de Minhas Vendas
Tela de Perfil do Usuário
Tela de Recuperação de senha
Tela de Cadastro de Produto
Tela de Produtos Cadastrados
Tela de Mensagens
Tela de Avaliação
Tela de Canceleamento


Camada de Lógica de Negócio:(Podemos olhar as nossas  regras de negocio)
Validação de login e senha
Regras de cadastro de produtos
Cálculo de preço e frete
Regras de faturamento e cancelamento
Verificação de permissões na mudança de conta
Registro e exibição de avaliações


Camada de Acesso a Dados:
Tabela de Usuários
Tabela de Produtos
Tabela de Pedidos
Tabela de Avaliações
Tabela de Transações


# Ilustração geral
```mermaid
flowchart TD
    %% Camada de Apresentação
    subgraph Apresentação
        A1[Tela de Login/Cadastro]
        A2[Tela de Cadastro de Produto]
        A3[Tela de Listagem de Produtos]
        A4[Tela de Carrinho e Pagamento]
        A5[Tela de Avaliação]
        A6[Tela de Perfil do Usuário]
    end

    %% Camada de Lógica de Negócio
    subgraph "Lógica de Negócio"
        B1[Validação de login e senha]
        B2[Regras de cadastro de produtos]
        B3[Cálculo de preço e frete]
        B4[Regras de faturamento e cancelamento]
        B5[Verificação de permissões na mudança de conta]
        B6[Registro e exibição de avaliações]
    end

    %% Camada de Acesso a Dados
    subgraph "Acesso a Dados"
        C1[(Usuários)]
        C2[(Produtos)]
        C3[(Pedidos)]
        C4[(Avaliações)]
        C5[(Transações)]
    end

    %% Conexões entre Apresentação e Lógica de Negócio
    A1 --> B1
    A1 --> B5
    A2 --> B2
    A3 --> B3
    A4 --> B3
    A4 --> B4
    A5 --> B6
    A6 --> B1
    A6 --> B5

    %% Conexões entre Lógica de Negócio e Acesso a Dados
    B1 --> C1
    B2 --> C2
    B3 --> C2
    B3 --> C3
    B4 --> C3
    B4 --> C5
    B5 --> C1
    B6 --> C4

    %% Estilo das camadas
    classDef apresentacao fill:#ffcccc,stroke:#333,stroke-width:2px;
    classDef negocio fill:#cce5ff,stroke:#333,stroke-width:2px;
    classDef dados fill:#ccffcc,stroke:#333,stroke-width:2px;

    class A1,A2,A3,A4,A5,A6 apresentacao;
    class B1,B2,B3,B4,B5,B6 negocio;
    class C1,C2,C3,C4,C5 dados;
```


# Requisitos Não Funcionais

- **RNF01:** O sistema será desenvolvido com a linguagem de programação Python.
- **RNF02:** Os dados serão armazenados em um banco de dados relacional SQL Server.
- **RNF03:** O sistema deverá atender às normas da LGPD.
- **RNF04:** O sistema deve realizar backup diariamente dos dados.
- **RNF05:** O sistema deve ser implantado em um ambiente de computação em Nuvem.
- **RNF06:** As informações serão criptografadas.
- **RNF07:** O sistema deve utilizar a ferramenta Docker.
- **RNF08:** O sistema deve ser compatível com os principais navegadores (Chrome, Firefox, Safari, Edge).
- **RNF09:** A interface deve ser responsiva e funcionar em dispositivos móveis e desktop. 
- **RNF10:** O tempo de resposta para o cadastro de um usuário será de até 3 segundos. 
- **RNF11:** O sistema deve possuir o calculo para a validação do CPF fornecido pelo usuário é válido.
- **RNF12:** O sistema deve validar a existencia da conta bancaria do usuario vendedor.
- **RNF13:** O sistema deve validar as informações do cartão de credito do comprador.
- **RNF14:** O sistema deve verificar a nova senha com a anterior para realizar a troca de senha.
- **RNF15:** O sistema tem que conter sistema de aramazenamento de arquivos, para guardar os portifolios dos vendedores.
- **RNF16:** O sistema deve atualizar as informações diretamento no banco de dados em menos de 2 segundos.
- **RNF17:** O sistema deve verificar a data das entregas todos os dias para o envio dos formularios de avaliação.
- **RNF18:** O sistema deve armazenar as avaliações e utilizar para algoritmos de recomendação.
- **RNF19:** O sistema deve validar o formato do e-mail, autenticidade do documento e segurança da senha.
- **RNF20:** O sistema deve retornar uma pesquisa feita pelo usuário em 2 segundos.
- **RNF21:** O sistema deve carregar a página do site em menos de 3 segundos.
- **RNF22:** O sistema deve processar pagamentos em menos de 10 segundos.
- **RNF23:** O sistema deve atualizar as informações diretamento no banco de dados em menos de 2 segundos.
- **RNF24:** O sistema deve notificar o comprador sobre uma venda em até 5 segundos após a confirmação da compra.
- **RNF25:** O sistema deve voltar ao ar em caso de falha em até 30 minutos.
- **RNF26:** O sistema deve utilizar arquitetura cliente servidor
- **RNF27:** O sistema deve utilizar arquitetura MVC
- **RNF28:** O sistema deve utilizar arquitetura 3 camadas

# Ilustração Detalhada

```mermaid
flowchart LR
    %% Camada de Apresentação
    subgraph Apresentação
        A1[Tela de Login/Cadastro]
        A2[Tela de Recuperação de Conta]
        A6[Tela de Perfil do Usuário]
        A9[Tela de Mudança de Conta]
        A3[Tela de Listagem de Produtos]
        A8[Tela do Produto]
        A2A[Tela de Cadastro de Produto]
        A4[Tela de Carrinho e Pagamento]
        A5[Tela de Avaliação]
        A7[Tela de Histórico de Compras]
        A10[Tela de Gerenciamento de Vendas]
        A12[Tela do Chat]
        A13[Tela de Cancelamento do Vendedor]
        A14[Tela de Cancelamento do Cliente]
        A15[Tela de Avaliação do Vendedor]
    end

    %% Camada de Lógica de Negócio
    subgraph "Lógica de Negócio"
        B1[Validação de Login e Senha]
        B11[Recuperação de Conta]
        B4[Cálculo de Preço e Pagamento]
        B6[Gerenciamento de Perfil do Usuário]
        B9[Verificação de Permissões de Mudança de Conta]
        B2[Regras de Cadastro de Produto]
        B3[Cálculo e Exibição de Produtos]
        B5[Registro e Exibição de Avaliações]
        B7[Consulta ao Histórico de Compras]
        B8[Exibição de Detalhes do Produto]
        B10[Gerenciamento de Vendas]
        B12[Controle do Chat]
        B13[Processo de Cancelamento pelo Vendedor]
        B14[Processo de Cancelamento pelo Cliente]
        B15[Registro de Avaliação do Vendedor]
    end

    %% Camada de Acesso a Dados
    subgraph "Acesso a Dados"
        C1[(Comprador)]
        C2[(Vendedor)]
        C3[(Produto)]
        C4[(Carrinho)]
        C5[(Pedido)]
        C6[(Pagamento)]
        C7[(Avaliação)]
    end

    %% Conexões entre Apresentação e Lógica de Negócio
    A2 --> B11
    A1 --> B1
    A6 --> B6
    A9 --> B9
    A3 --> B3
    A8 --> B8
    A2A --> B2
    A4 --> B4
    A5 --> B5
    A7 --> B7
    A10 --> B10
    A12 --> B12
    A13 --> B13
    A14 --> B14
    A15 --> B15

    %% Conexões entre Lógica de Negócio e Acesso a Dados
    B1 --> C1
    B1 --> C2

    B11 --> C1

    B6 --> C1

    B9 --> C1
    B9 --> C2

    B2 --> C2
    B2 --> C3

    B3 --> C3

    B4 --> C4
    B4 --> C5
    B4 --> C6

    B5 --> C1
    B5 --> C7

    B7 --> C5

    B8 --> C3

    B10 --> C2
    B10 --> C3
    B10 --> C5

    B12 --> C6

    B13 --> C5
    B13 --> C2

    B14 --> C5
    B14 --> C1

    B15 --> C7

    %% Estilo das camadas
    classDef apresentacao fill:#ffcccc,stroke:#333,stroke-width:2px;
    classDef negocio fill:#cce5ff,stroke:#333,stroke-width:2px;
    classDef dados fill:#ccffcc,stroke:#333,stroke-width:2px;

    class A1,A2,A6,A9,A3,A8,A2A,A4,A5,A7,A10,A12,A13,A14,A15 apresentacao;
    class B1,B11,B6,B9,B2,B3,B4,B5,B7,B8,B10,B12,B13,B14,B15 negocio;
    class C1,C2,C3,C4,C5,C6,C7 dados;
```