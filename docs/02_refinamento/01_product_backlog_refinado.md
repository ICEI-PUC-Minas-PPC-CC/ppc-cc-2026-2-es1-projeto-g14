# ETAPA 2: BACKLOG DO PRODUTO REFINADO

---

## 1. Artefatos da Etapa 1

Consulte os seguintes artefatos da etapa anterior para alinhar o contexto e as decisões que fundamentam esta etapa.

| Artefato | Localização | Propósito |
| :---- | :---- | :---- |
| **Visão do Produto** | [`../01_descoberta/01_visao_do_produto.md`](../01_descoberta/01_visao_do_produto.md) | Estabelece a proposta de valor e diferencial competitivo |
| **Personas** | [`../01_descoberta/02_personas.md`](../01_descoberta/02_personas.md) | Define os públicos-alvo, dores e expectativas |
| **Product Backlog (v1)** | [`../01_descoberta/03_product_backlog.md`](../01_descoberta/03_product_backlog.md) | Lista as funcionalidades preliminares (F1 a F10) e sua priorização por ondas |

---

## 2. BACKLOG DO PRODUTO REFINADO

> **Esta tabela consolida todas as histórias de usuário** do MVP, priorizadas por funcionalidades e sequência de desenvolvimento conforme as ondas definidas na Etapa 1.

### 2.1 Legenda de prioridade e status da tabela

- **CRITICA**: Essencial para o MVP; sem ela o produto não funciona.
- **ALTA**: Muito importante; afeta significativamente a experiência do usuário ou a segurança do negócio.
- **MEDIA**: Importante; agrega valor complementar ao fluxo principal.
- **BAIXA**: Implementar se houver capacidade disponível no sprint.
- **Status**: `Nao iniciado` | `Em Progresso` | `Concluido` | `Bloqueado`

### 2.2. Tabela Consolidada

| ID | Funcionalidade | História de Usuário (Conextra) | Prioridade | Estimativa | Status |
| :---- | :---- | :---- | :---- | :---- | :---- |
| **HU-001** | FN-01 (F1) | Como um profissional autônomo (Roberto Mendes), eu quero criar uma conta com e-mail e senha forte e validá-la com código OTP de 6 dígitos, para que eu acesse a plataforma com segurança. | CRITICA | 5 | Nao iniciado |
| **HU-002** | FN-01 (F1) | Como um profissional autônomo (Roberto Mendes), eu quero enviar frente e verso do meu documento oficial e uma selfie de confirmação para análise de KYC, para que minha identidade seja verificada pela plataforma. | CRITICA | 5 | Nao iniciado |
| **HU-003** | FN-01 (F1) | Como um profissional autônomo (Roberto Mendes), eu quero cadastrar meu registro profissional (CREA, CFT ou CNPJ) e minhas especialidades técnicas, para que os clientes confiem na minha qualificação. | ALTA | 3 | Nao iniciado |
| **HU-004** | FN-01 (F1) | Como um profissional autônomo (Roberto Mendes), eu quero acompanhar o status da análise KYC e ser notificado após a aprovação, para que eu saiba quando posso enviar orçamentos. | MEDIA | 2 | Nao iniciado |
| **HU-005** | FN-02 (F2) | Como uma cliente contratante (Ana Lima), eu quero selecionar a categoria do reparo e descrever o problema em até 500 caracteres, para que os profissionais compreendam exatamente a demanda. | CRITICA | 3 | Nao iniciado |
| **HU-006** | FN-02 (F2) | Como uma cliente contratante (Ana Lima), eu quero anexar até 4 fotos ou vídeos curtos do problema ao pedido, para que o prestador avalie a gravidade sem visita prévia cobrada. | CRITICA | 3 | Nao iniciado |
| **HU-007** | FN-02 (F2) | Como uma cliente contratante (Ana Lima), eu quero informar o endereço por CEP ou geolocalização e escolher atendimento imediato ou agendado, para que profissionais compatíveis da região respondam. | CRITICA | 5 | Nao iniciado |
| **HU-008** | FN-02 (F2) | Como uma cliente contratante (Ana Lima), eu quero revisar e publicar meu pedido de serviço (ou cancelá-lo antes do aceite), para que eu receba orçamentos gratuitos com segurança. | ALTA | 2 | Nao iniciado |
| **HU-009** | FN-03 (F3) | Como um profissional autônomo (Roberto Mendes), eu quero listar pedidos abertos próximos à minha localização filtrados por categoria e distância, para que eu encontre oportunidades sem pagar por anúncios. | CRITICA | 5 | Nao iniciado |
| **HU-010** | FN-03 (F3) | Como um profissional autônomo (Roberto Mendes), eu quero visualizar descrição, mídias e região aproximada do pedido com endereço completo oculto, para que eu calcule o orçamento respeitando a privacidade da cliente. | ALTA | 3 | Nao iniciado |
| **HU-011** | FN-03 (F3) | Como um profissional autônomo (Roberto Mendes), eu quero enviar uma proposta gratuita informando valor total, prazo e observações respeitando o limite de 3 propostas por demanda, para que eu concorra de forma justa. | CRITICA | 5 | Nao iniciado |
| **HU-012** | FN-03 (F3) | Como um profissional autônomo (Roberto Mendes), eu quero acompanhar o tempo restante da proposta e poder retirá-la antes do aceite, para que eu gerencie minha agenda sem conflitos. | MEDIA | 3 | Nao iniciado |
| **HU-013** | FN-04 (F4) | Como uma cliente contratante (Ana Lima), eu quero comparar até 3 orçamentos recebidos com valor, mensagem, nota média e selo verificado, para que eu escolha a opção com melhor custo-benefício. | CRITICA | 3 | Nao iniciado |
| **HU-014** | FN-04 (F4) | Como uma cliente contratante (Ana Lima), eu quero consultar o perfil público completo do prestador com portfólio e avaliações recentes, para que eu contrate com segurança comprovada. | ALTA | 3 | Nao iniciado |
| **HU-015** | FN-04 (F4) | Como uma cliente contratante (Ana Lima), eu quero aceitar a proposta escolhida ou recusar as demais, encerrando novos envios de orçamento no aceite, para que a contratação seja atômica. | CRITICA | 5 | Nao iniciado |
| **HU-016** | FN-05 (F5) | Como uma cliente contratante (Ana Lima), eu quero conferir o resumo de custos e pagar via saldo da carteira ou Pix, para que o valor total fique retido em custódia segura. | CRITICA | 5 | Nao iniciado |
| **HU-017** | FN-05 (F5) | Como uma cliente contratante (Ana Lima), eu quero ser alertada quando o saldo da carteira for insuficiente e recarregar o valor faltante via Pix, para que eu não perca a contratação aceita. | ALTA | 3 | Nao iniciado |
| **HU-018** | FN-05 (F5) | Como um profissional autônomo (Roberto Mendes), eu quero visualizar na carteira a confirmação da retenção do valor em custódia antes do deslocamento, para que eu tenha garantia de recebimento. | CRITICA | 3 | Nao iniciado |
| **HU-019** | FN-05 (F5) | Como uma cliente contratante (Ana Lima), eu quero receber estorno automático integral para o saldo disponível se um pedido de emergência expirar ou for cancelado antes da execução, para que meu saldo não fique preso. | ALTA | 5 | Nao iniciado |
| **HU-020** | FN-06 (F6) | Como cliente (Ana Lima) ou profissional (Roberto Mendes), eu quero trocar mensagens de texto em tempo real no chat exclusivo da ordem de serviço, para que alinhemos detalhes sem expor telefone pessoal. | CRITICA | 5 | Nao iniciado |
| **HU-021** | FN-06 (F6) | Como cliente (Ana Lima) ou profissional (Roberto Mendes), eu quero visualizar no topo do chat o resumo fixo do serviço e eventos do sistema, para que ambos mantenhamos o contexto da contratação. | MEDIA | 2 | Nao iniciado |
| **HU-022** | FN-06 (F6) | Como cliente (Ana Lima) ou profissional (Roberto Mendes), eu quero enviar fotos complementares no chat e receber notificações de novas mensagens, para que nenhum detalhe operacional seja perdido. | ALTA | 3 | Nao iniciado |
| **HU-023** | FN-07 (F7) | Como um profissional autônomo (Roberto Mendes), eu quero registrar check-in no local e anexar fotos do estado inicial ("Antes"), para que haja comprovação prévia das condições do imóvel. | ALTA | 3 | Nao iniciado |
| **HU-024** | FN-07 (F7) | Como um profissional autônomo (Roberto Mendes), eu quero capturar e enviar as 4 fotos obrigatórias de conclusão ("Depois"), para que a entrega seja documentada antes da liberação do pagamento. | CRITICA | 5 | Nao iniciado |
| **HU-025** | FN-07 (F7) | Como uma cliente contratante (Ana Lima), eu quero revisar na ordem de serviço as fotos enviadas pelo profissional antes de informar o PIN, para que eu valide visualmente a qualidade do trabalho. | ALTA | 3 | Nao iniciado |
| **HU-026** | FN-08 (F8) | Como uma cliente contratante (Ana Lima), eu quero visualizar o PIN de 4 dígitos (e QR Code equivalente) exclusivamente na tela do meu pedido pago, para que apenas eu autorize a liberação do valor. | CRITICA | 3 | Nao iniciado |
| **HU-027** | FN-08 (F8) | Como um profissional autônomo (Roberto Mendes), eu quero inserir o PIN de 4 dígitos informado pela cliente (ou ler seu QR Code) após enviar as 4 fotos obrigatórias, para que a conclusão seja validada. | CRITICA | 5 | Nao iniciado |
| **HU-028** | FN-08 (F8) | Como um profissional autônomo (Roberto Mendes), eu quero receber o valor líquido (descontada a comissão de 12% a 15%) na carteira disponível após o PIN e solicitar saque Pix, para que eu receba rapidamente. | CRITICA | 5 | Nao iniciado |
| **HU-029** | FN-09 (F9) | Como uma cliente contratante (Ana Lima), eu quero avaliar o profissional com nota de 1 a 5 estrelas e comentário opcional após a conclusão, para que outros clientes conheçam a qualidade do serviço. | ALTA | 3 | Nao iniciado |
| **HU-030** | FN-09 (F9) | Como um profissional autônomo (Roberto Mendes), eu quero avaliar a cliente nos critérios obrigatórios de atendimento após o pagamento, para que a reputação da comunidade seja bidirecional e justa. | MEDIA | 3 | Nao iniciado |
| **HU-031** | FN-09 (F9) | Como cliente (Ana Lima) ou profissional (Roberto Mendes), eu quero que as avaliações fiquem ocultas até ambos avaliarem ou expirar o prazo, para que não haja retaliação ou viés nas notas. | ALTA | 3 | Nao iniciado |
| **HU-032** | FN-10 (F10) | Como cliente (Ana Lima) ou profissional (Roberto Mendes), eu quero abrir um chamado de mediação informando o motivo e anexando provas caso ocorra impasse ou problema com o PIN, para que o suporte intervenha. | ALTA | 5 | Nao iniciado |
| **HU-033** | FN-10 (F10) | Como cliente (Ana Lima) ou profissional (Roberto Mendes), eu quero que o valor em custódia seja bloqueado automaticamente com geração de protocolo único ao abrir disputa, para que ninguém seja lesado durante a análise. | CRITICA | 5 | Nao iniciado |
| **HU-034** | FN-10 (F10) | Como cliente (Ana Lima) ou profissional (Roberto Mendes), eu quero acompanhar o status do protocolo e receber o desfecho financeiro (estorno ou liberação) no extrato, para que haja transparência total. | MEDIA | 3 | Nao iniciado |

---

## 2.3. ESPECIFICAÇÃO DETALHADA DAS HISTÓRIAS DE USUÁRIO

---

### FN-01: Cadastro Profissional e Validação Documental (KYC) — [F1 / Onda 1]

> **Valor de Negócio:** Estabelece a base de confiança do marketplace, garantindo que apenas prestadores com identidade e qualificação técnica verificadas possam enviar orçamentos, eliminando perfis falsos e aumentando a segurança do cliente contratante.

#### HU-001: Criar conta e confirmar e-mail por código OTP

**Descrição (Padrão Connextra):**

```
Como um profissional autônomo (Roberto Mendes),
eu quero criar uma conta de acesso informando nome completo, e-mail e senha forte e validar meu e-mail via código OTP de 6 dígitos,
para que eu possa acessar a plataforma com segurança e iniciar minha verificação profissional.
```

**Dependências:**

- [x] Nenhuma (história independente)

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** CRITICA

**Validação INVEST:** Independente (ponto de entrada do sistema), Negociável (provedor de envio OTP), Valiosa (habilita acesso autenticado seguro), Estimável (5 pts), Pequena (fluxo de cadastro + OTP), Testável (critérios BDD objetivos).

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Criar conta de usuário e validar e-mail por OTP

  Cenário 1: Cadastro e verificação de OTP com dados válidos
    Dado que o usuário está na tela de cadastro
    E o e-mail "roberto@eletrica.com" ainda não possui conta registrada
    Quando o usuário preenche:
      | Campo | Valor |
      | Nome Completo | Roberto Mendes |
      | E-mail | roberto@eletrica.com |
      | Senha | Eletrica@2026 |
      | Confirmação de Senha | Eletrica@2026 |
    E aceita os Termos de Uso e Política de Privacidade
    E clica em "Cadastrar"
    E informa o código OTP de 6 dígitos válido dentro de 10 minutos
    Então o sistema cria a conta autenticada
    E marca o e-mail como verificado
    E redireciona o usuário para a seleção de perfil

  Cenário 2: Tentativa de cadastro com e-mail já utilizado [Exceção]
    Dado que o e-mail "roberto@eletrica.com" já está cadastrado no sistema
    Quando o usuário tenta criar uma nova conta com o mesmo e-mail
    Então o sistema impede o cadastro
    E exibe a mensagem de erro "Este e-mail já está cadastrado"

  Cenário 3: Senha abaixo dos requisitos mínimos de segurança [Validação]
    Dado que o usuário está preenchendo o formulário de cadastro
    Quando informa uma senha com menos de 8 caracteres ou sem caracteres especiais
    E clica em "Cadastrar"
    Então o sistema bloqueia o envio
    E exibe a mensagem "A senha deve conter no mínimo 8 caracteres com letras, números e símbolo"

  Cenário 4: Código OTP inválido ou expirado [Exceção]
    Dado que o usuário recebeu o código OTP de 6 dígitos
    Quando digita um código incorreto ou após o prazo de 10 minutos
    Então o sistema recusa a confirmação
    E exibe "Código inválido ou expirado"
    E disponibiliza a opção "Reenviar código" após a contagem de 60 segundos
```

---

#### HU-002: Enviar documentos de identidade e selfie para KYC

**Descrição (Padrão Connextra):**

```
Como um profissional autônomo (Roberto Mendes),
eu quero enviar fotos da frente e do verso do meu documento oficial (RG ou CNH) e uma selfie de confirmação,
para que a plataforma comprove minha identidade real antes de liberar meu perfil para atendimento.
```

**Dependências:**

- [x] Depende de: HU-001

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** CRITICA

**Validação INVEST:** Independente dentro do fluxo KYC após autenticação, Negociável (tipos de documento aceitos), Valiosa (mitiga fraudes de identidade), Estimável (5 pts), Pequena (upload privado para storage), Testável (upload, formatos e bloqueios).

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Envio de documentos e selfie para KYC

  Cenário 1: Envio completo de documento frente, verso e selfie
    Dado que o profissional está autenticado na etapa de verificação KYC
    Quando captura ou anexa a frente do documento, o verso do documento e a selfie em formato JPG ou PNG de até 5 MB cada
    E clica em "Enviar Documentos para Análise"
    Então o sistema armazena os arquivos no bucket privado exclusivo do usuário
    E altera o status do KYC para "Em análise"

  Cenário 2: Tentativa de avanço sem uma das imagens obrigatórias [Validação]
    Dado que o profissional enviou apenas a frente do documento
    Quando tenta concluir a etapa de envio sem anexar o verso ou a selfie
    Então o sistema mantém o botão de envio desabilitado
    E indica os itens pendentes para conclusão

  Cenário 3: Arquivo em formato não suportado ou acima do tamanho limite [Exceção]
    Dado que o profissional tenta anexar um arquivo PDF ou imagem acima de 5 MB
    Quando seleciona o arquivo para upload
    Então o sistema rejeita o arquivo
    E exibe a mensagem "Envie apenas imagens JPG ou PNG de até 5 MB"
```

---

#### HU-003: Cadastrar registro profissional e especialidades técnicas

**Descrição (Padrão Connextra):**

```
Como um profissional autônomo (Roberto Mendes),
eu quero informar meu registro profissional (CREA, CFT ou CNPJ) e selecionar minhas categorias de atuação,
para que meu perfil exiba comprovação técnica e receba apenas chamados compatíveis com minha área.
```

**Dependências:**

- [x] Depende de: HU-002

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** ALTA

**Validação INVEST:** Independente da etapa de documentos após criação do perfil, Negociável (lista de conselhos aceitos), Valiosa (diferencia profissionais qualificados), Estimável (3 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Cadastro de registro profissional e especialidades

  Cenário 1: Cadastro de registro profissional válido e especialidades
    Dado que o profissional está na etapa de dados técnicos do KYC
    Quando informa um número de CREA, CFT ou CNPJ válido
    E seleciona pelo menos uma especialidade (ex.: "Elétrica")
    E clica em "Salvar e Avançar"
    Então o sistema vincula o registro e as especialidades ao perfil do profissional

  Cenário 2: Nenhuma especialidade selecionada [Validação]
    Dado que o profissional preencheu o registro profissional
    Quando tenta avançar sem selecionar nenhuma categoria de atendimento
    Então o sistema bloqueia o avanço
    E exibe "Selecione ao menos uma especialidade de atuação"

  Cenário 3: Registro com formato inválido [Validação]
    Dado que o profissional informa um CNPJ ou registro com caracteres insuficientes
    Quando clica em "Salvar e Avançar"
    Então o sistema valida a máscara e os dígitos verificadores
    E exibe "Número de registro ou CNPJ inválido"
```

---

#### HU-004: Acompanhar status da análise KYC e aprovação

**Descrição (Padrão Connextra):**

```
Como um profissional autônomo (Roberto Mendes),
eu quero consultar o status da minha verificação KYC e receber notificação quando meu perfil for aprovado,
para que eu saiba exatamente quando estou habilitado a enviar propostas de orçamento.
```

**Dependências:**

- [x] Depende de: HU-002

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** MEDIA

**Validação INVEST:** Independente para consulta de status, Negociável (canal de notificação), Valiosa (reduz ansiedade do onboarding), Estimável (2 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Acompanhamento de status do KYC

  Cenário 1: Visualização do status em análise após envio
    Dado que o profissional concluiu o envio dos documentos do KYC
    Quando acessa a tela de verificação profissional
    Então o sistema exibe o status "Em análise" e bloqueia o envio de orçamentos até a aprovação

  Cenário 2: Perfil aprovado pelo servidor e exibição do selo verificado
    Dado que a análise do KYC do profissional foi aprovada pelo servidor
    Quando o profissional abre o aplicativo
    Então o sistema exibe o status "Aprovado" com o selo "Profissional Verificado"
    E habilita o acesso ao painel de pedidos abertos

  Cenário 3: Tentativa de alteração direta do status pelo aplicativo [Segurança]
    Dado que um usuário com KYC pendente tenta enviar requisição direta para alterar seu próprio status
    Quando a requisição chega ao banco de dados
    Então as políticas de segurança (RLS/trigger) bloqueiam a alteração
    E mantêm o status inalterado
```

#### Especificação de Interface para a Funcionalidade (Wireframe):

> **Localização da imagem:** `docs/02_refinamento/img/wireframe-fn01-cadastro-kyc.png`

![Wireframe - Cadastro Profissional e Validação KYC](./img/wireframe-fn01-cadastro-kyc.png)

---

### FN-02: Criação e Publicação de Pedido de Serviço Residencial — [F2 / Onda 1]

> **Valor de Negócio:** É a porta de entrada de demanda do marketplace; permite que clientes descrevam problemas domésticos com clareza visual e localização precisa, elevando a assertividade dos orçamentos e a taxa de conversão.

#### HU-005: Selecionar categoria e descrever o problema do serviço

**Descrição (Padrão Connextra):**

```
Como uma cliente contratante (Ana Lima),
eu quero escolher a categoria do serviço residencial e descrever detalhadamente o problema em até 500 caracteres,
para que apenas prestadores da especialidade correta entendam o que precisa ser reparado.
```

**Dependências:**

- [x] Depende de: HU-001

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** CRITICA

**Validação INVEST:** Independente como passo 1 do wizard de pedido, Negociável (categorias disponíveis), Valiosa (estrutura a demanda), Estimável (3 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Seleção de categoria e descrição do pedido

  Cenário 1: Preenchimento válido da categoria e descrição
    Dado que a cliente acessa o fluxo "Novo Pedido"
    Quando seleciona a categoria "Elétrica"
    E preenche a descrição "Disjuntor do chuveiro desarmando ao ligar no modo quente."
    Então o contador exibe a quantidade de caracteres usados dentro do limite de 500
    E habilita o avanço para a etapa de mídia ou endereço

  Cenário 2: Descrição vazia ou muito curta [Validação]
    Dado que a cliente selecionou a categoria "Elétrica"
    Quando tenta avançar com menos de 10 caracteres na descrição
    Então o sistema exibe "Descreva o problema com pelo menos 10 caracteres"
    E impede o avanço

  Cenário 3: Limite máximo de 500 caracteres [Validação]
    Dado que a cliente está digitando a descrição do problema
    Quando o texto atinge 500 caracteres
    Então o campo impede a inserção de caracteres adicionais
    E mantém o contador em "500/500"
```

---

#### HU-006: Anexar fotos e vídeos descritivos ao pedido

**Descrição (Padrão Connextra):**

```
Como uma cliente contratante (Ana Lima),
eu quero anexar até 4 fotos ou vídeos curtos do problema antes de publicar meu pedido,
para que o profissional consiga formular um orçamento gratuito e realista à distância.
```

**Dependências:**

- [x] Depende de: HU-005

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** CRITICA

**Validação INVEST:** Independente da etapa de endereço, Negociável (limite de mídias), Valiosa (elimina visita prévia cobrada), Estimável (3 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Anexar mídias descritivas ao pedido

  Cenário 1: Adição de fotos dentro do limite permitido
    Dado que a cliente está no passo de anexos do pedido
    Quando seleciona 2 fotos da galeria ou câmera
    Então o sistema exibe as miniaturas com contador "(2/4)" e opção de remoção em cada item

  Cenário 2: Remoção de mídia anexada antes da publicação
    Dado que existem 2 fotos anexadas ao rascunho do pedido
    Quando a cliente toca no botão de remover da primeira miniatura
    Então a foto é removida do rascunho
    E o contador é atualizado para "(1/4)"

  Cenário 3: Tentativa de exceder o limite de 4 arquivos [Exceção]
    Dado que a cliente já anexou 4 arquivos ao pedido
    Quando tenta adicionar um quinto arquivo
    Então o sistema desabilita o botão "+ Adicionar"
    E exibe o aviso "Limite máximo de 4 arquivos atingido"
```

---

#### HU-007: Informar endereço por CEP/GPS e escolher urgência

**Descrição (Padrão Connextra):**

```
Como uma cliente contratante (Ana Lima),
eu quero preencher o endereço via busca automática de CEP ou localização atual e definir se o serviço é "Para Agora" ou "Agendar",
para que o sistema direcione o pedido aos prestadores adequados à urgência e região.
```

**Dependências:**

- [x] Depende de: HU-005

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** CRITICA

**Validação INVEST:** Independente da etapa de fotos, Negociável (provedor de CEP), Valiosa (viabiliza cálculo de distância e agenda), Estimável (5 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Endereço e modo de urgência do pedido

  Cenário 1: Autopreenchimento de endereço por CEP válido
    Dado que a cliente está na tela de localização do pedido
    Quando digita o CEP "01305-100" e aciona a busca
    Então o sistema consulta o serviço de CEP e preenche automaticamente logradouro, bairro, cidade e UF
    E solicita apenas o preenchimento de número e complemento

  Cenário 2: Seleção do modo "Agendar" com data e horário futuro
    Dado que o endereço obrigatório está preenchido
    Quando a cliente seleciona o modo "Agendar" e escolhe uma data e faixa horária futura
    Então o sistema registra a preferência de agendamento e habilita a revisão final

  Cenário 3: Seleção do modo "Para Agora" (Emergência)
    Dado que o endereço obrigatório está preenchido
    Quando a cliente seleciona "Para Agora"
    Então o sistema exibe o aviso de prioridade imediata e registra o modo emergencial no pedido

  Cenário 4: CEP inexistente ou campos obrigatórios vazios [Exceção]
    Dado que a cliente informa um CEP inexistente "00000-000"
    Quando aciona a busca de CEP
    Então o sistema exibe "CEP não encontrado. Preencha os campos manualmente"
    E exige rua, número e bairro para permitir avançar
```

---

#### HU-008: Revisar, publicar e cancelar pedido aberto

**Descrição (Padrão Connextra):**

```
Como uma cliente contratante (Ana Lima),
eu quero revisar todos os dados do pedido antes de publicar e poder cancelá-lo enquanto estiver aberto sem proposta aceita,
para que eu tenha controle total sobre minhas solicitações publicadas.
```

**Dependências:**

- [x] Depende de: HU-006, HU-007

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** ALTA

**Validação INVEST:** Independente para fechamento do wizard, Negociável, Valiosa (evita publicações erradas), Estimável (2 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Revisão, publicação e cancelamento de pedido

  Cenário 1: Publicação de pedido revisado com sucesso
    Dado que a cliente está na tela "Revisão do Pedido" com descrição, endereço e modo válidos
    Quando clica em "Publicar Pedido de Serviço"
    Então o sistema grava o pedido com status "Aberto"
    E oculta o endereço completo (número e complemento) na listagem pública

  Cenário 2: Cancelamento de pedido ainda em status "Aberto"
    Dado que a cliente possui um pedido com status "Aberto" e nenhuma proposta aceita
    Quando acessa os detalhes do pedido e confirma "Cancelar Pedido"
    Então o status muda para "Cancelado"
    E o pedido deixa de aceitar novos orçamentos

  Cenário 3: Falha de conexão durante a publicação [Exceção]
    Dado que o dispositivo da cliente está sem acesso à internet no momento do envio
    Quando clica em "Publicar Pedido de Serviço"
    Então o sistema exibe "Sem conexão. Tente novamente"
    E preserva os dados preenchidos na tela para nova tentativa
```

#### Especificação de Interface para a Funcionalidade (Wireframe):

> **Localização da imagem:** `docs/02_refinamento/img/wireframe-fn02-pedidos-servico.png`

![Wireframe - Criação e Publicação de Pedido de Serviço](./img/wireframe-fn02-pedidos-servico.png)

---

### FN-03: Envio de Propostas de Orçamento Gratuitas (Limite de 3 por Demanda) — [F3 / Onda 2]

> **Valor de Negócio:** Diferencial competitivo central que atrai profissionais ao eliminar a cobrança antecipada por contato e garante ao cliente no máximo 3 propostas qualificadas, evitando spam comercial.

#### HU-009: Listar pedidos abertos por categoria e proximidade

**Descrição (Padrão Connextra):**

```
Como um profissional autônomo (Roberto Mendes),
eu quero visualizar uma lista de pedidos abertos compatíveis com minhas especialidades e próximos à minha localização,
para que eu encontre oportunidades reais de serviço sem pagar taxas de anúncio.
```

**Dependências:**

- [x] Depende de: HU-003, HU-008

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** CRITICA

**Validação INVEST:** Independente na visão do prestador, Negociável (raio padrão de busca), Valiosa (conecta oferta à demanda), Estimável (5 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Listagem de oportunidades para profissionais

  Cenário 1: Exibição de pedidos compatíveis para prestador verificado
    Dado que Roberto está com KYC "Aprovado" e especialidade "Elétrica"
    Quando acessa a aba "Oportunidades"
    Então o sistema lista os pedidos com status "Aberto" da categoria "Elétrica" ordenados por proximidade
    E exibe a contagem atual de vagas de orçamento (ex.: "1/3 vagas")

  Cenário 2: Ocultação de pedidos que já atingiram 3 orçamentos ou foram encerrados
    Dado que um pedido já recebeu 3 orçamentos válidos
    Quando a lista de oportunidades é atualizada
    Então o pedido não fica disponível para envio de nova proposta por outros prestadores

  Cenário 3: Profissional com KYC ainda pendente tenta buscar pedidos [Exceção]
    Dado que o profissional ainda possui KYC "Em análise"
    Quando acessa o painel de oportunidades
    Então o sistema exibe aviso de verificação pendente e bloqueia o envio de propostas
```

---

#### HU-010: Analisar detalhes do pedido respeitando minimização de dados

**Descrição (Padrão Connextra):**

```
Como um profissional autônomo (Roberto Mendes),
eu quero visualizar fotos, descrição e bairro aproximado do pedido antes de orçar, sem acessar o endereço exato do cliente,
para que eu estime custos com segurança preservando a privacidade residencial da cliente.
```

**Dependências:**

- [x] Depende de: HU-009

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** ALTA

**Validação INVEST:** Independente da tela de listagem após seleção de um item, Negociável, Valiosa (garante LGPD e privacidade antes do aceite), Estimável (3 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Visualização segura dos detalhes do pedido

  Cenário 1: Visualização de descrição, mídias e região aproximada
    Dado que Roberto selecionou um pedido aberto na lista
    Quando abre "Detalhes do Chamado"
    Então o sistema exibe o relato da cliente, as fotos/vídeos anexados e apenas bairro/cidade e distância aproximada
    E não exibe rua exata, número, complemento nem telefone pessoal

  Cenário 2: Ampliação de fotos anexadas pela cliente
    Dado que o chamado possui 2 fotos do disjuntor
    Quando Roberto toca em uma das miniaturas
    Então o aplicativo abre a imagem em tela cheia para inspeção detalhada

  Cenário 3: Tentativa de acesso direto aos dados sensíveis antes do aceite [Segurança]
    Dado que Roberto não teve sua proposta aceita e paga para o pedido
    Quando uma consulta tenta buscar a tabela restrita de endereço completo
    Então as políticas de acesso do banco retornam vazio para os campos privados
```

---

#### HU-011: Enviar proposta gratuita respeitando trava de 3 orçamentos

**Descrição (Padrão Connextra):**

```
Como um profissional autônomo (Roberto Mendes),
eu quero enviar gratuitamente minha proposta com valor total, previsão de execução e observações, respeitando o limite atômico de 3 propostas por pedido,
para que eu conquiste serviços sem pagar por orçamento enviado.
```

**Dependências:**

- [x] Depende de: HU-010

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** CRITICA

**Validação INVEST:** Independente no subfluxo de cotação, Negociável (faixa de comissão exibida), Valiosa (núcleo da proposta de valor), Estimável (5 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Envio de orçamento gratuito com limite de 3 propostas

  Cenário 1: Envio de orçamento válido dentro do limite de vagas
    Dado que o pedido de Ana possui menos de 3 propostas e Roberto ainda não enviou proposta para ele
    Quando Roberto informa valor "150,00", previsão "2 horas" e observação "Inclui disjuntor novo"
    E clica em "Enviar Orçamento para Cliente"
    Então o sistema grava a proposta gratuitamente, incrementa o contador de propostas do pedido e notifica Ana

  Cenário 2: Tentativa simultânea do quarto profissional após limite preenchido [Exceção]
    Dado que o pedido atingiu 3 propostas exatamente antes da confirmação de Roberto
    Quando Roberto clica em "Enviar Orçamento para Cliente"
    Então a trava atômica no banco recusa a inserção
    E exibe a mensagem "Este pedido já atingiu o limite máximo de 3 orçamentos"

  Cenário 3: Tentativa de enviar proposta duplicada ou com valor inválido [Validação]
    Dado que Roberto está preenchendo o formulário de orçamento
    Quando informa valor menor ou igual a zero ou tenta enviar segunda proposta para o mesmo pedido
    Então o sistema bloqueia o envio e exibe mensagem explicativa
```

---

#### HU-012: Acompanhar prazo e retirar proposta pendente

**Descrição (Padrão Connextra):**

```
Como um profissional autônomo (Roberto Mendes),
eu quero acompanhar o status e o prazo de expiração da minha proposta e poder retirá-la enquanto não houver aceite,
para que eu mantenha minha disponibilidade atualizada e libere a vaga caso não possa mais atender.
```

**Dependências:**

- [x] Depende de: HU-011

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** MEDIA

**Validação INVEST:** Independente após envio da proposta, Negociável, Valiosa (evita cancelamentos tardios pós-aceite), Estimável (3 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Acompanhamento e retirada de proposta

  Cenário 1: Visualização do tempo restante para resposta
    Dado que Roberto enviou uma proposta com status "Pendente"
    Quando acessa a tela da proposta enviada
    Então o sistema exibe o valor enviado, status "Aguardando resposta" e o contador regressivo de validade

  Cenário 2: Retirada voluntária antes do aceite da cliente
    Dado que a proposta de Roberto está "Pendente" e ainda não foi aceita por Ana
    Quando Roberto clica em "Retirar Proposta" e confirma a ação
    Então o status da proposta passa para "Retirada" (`withdrawn`)
    E a vaga de orçamento no pedido é liberada

  Cenário 3: Tentativa de retirar proposta já aceita pela cliente [Exceção]
    Dado que Ana acabou de aceitar a proposta de Roberto
    Quando Roberto aciona "Retirar Proposta"
    Então o sistema recusa a operação e informa "Esta proposta já foi aceita pela cliente"
```

#### Especificação de Interface para a Funcionalidade (Wireframe):

> **Localização da imagem:** `docs/02_refinamento/img/wireframe-fn03-envio-orcamentos.png`

![Wireframe - Envio de Propostas de Orçamento Gratuitas](./img/wireframe-fn03-envio-orcamentos.png)

---

### FN-04: Comparação e Aceite de Proposta de Orçamento — [F4 / Onda 2]

> **Valor de Negócio:** Viabiliza a conversão do marketplace, dando transparência total de preços, notas e qualificações para a cliente escolher e formalizar a contratação de forma segura e atômica.

#### HU-013: Comparar orçamentos recebidos no pedido

**Descrição (Padrão Connextra):**

```
Como uma cliente contratante (Ana Lima),
eu quero visualizar lado a lado os até 3 orçamentos recebidos com valor, mensagem, nota média e selo de verificação,
para que eu tome uma decisão rápida e bem informada sem surpresas de preço.
```

**Dependências:**

- [x] Depende de: HU-011

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** CRITICA

**Validação INVEST:** Independente na visão da cliente, Negociável (critérios de ordenação), Valiosa (coração da experiência de escolha), Estimável (3 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Comparação de propostas de orçamento

  Cenário 1: Listagem de até 3 propostas no pedido
    Dado que o pedido de Ana recebeu 3 orçamentos válidos
    Quando Ana abre a tela "Detalhes do Serviço"
    Então o sistema exibe os 3 cartões de proposta contendo foto, nome, nota média, quantidade de avaliações, selo "Profissional Verificado", valor proposto e mensagem do prestador

  Cenário 2: Pedido ainda sem orçamentos recebidos [Estado vazio]
    Dado que o pedido acabou de ser publicado e possui 0 propostas
    Quando Ana abre a tela do pedido
    Então o sistema exibe o estado "Aberto - Aguardando Propostas" e informa que até 3 profissionais podem enviar orçamentos

  Cenário 3: Proposta retirada pelo profissional antes do aceite [Atualização]
    Dado que um dos profissionais retirou sua proposta antes do aceite
    Quando Ana visualiza ou atualiza a lista de orçamentos
    Então a proposta retirada não aparece mais disponível para aceite
```

---

#### HU-014: Consultar perfil público completo do profissional

**Descrição (Padrão Connextra):**

```
Como uma cliente contratante (Ana Lima),
eu quero abrir o perfil público do profissional para conferir sua biografia, especialidades, portfólio de fotos e avaliações recentes,
para que eu valide sua competência técnica antes de aceitar o orçamento.
```

**Dependências:**

- [x] Depende de: HU-013

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** ALTA

**Validação INVEST:** Independente (tela de consulta), Negociável, Valiosa (reduz insegurança de contratar desconhecidos), Estimável (3 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Consulta ao perfil público do profissional

  Cenário 1: Exibição completa de perfil verificado
    Dado que Ana visualizou a proposta de Roberto Mendes
    Quando clica no botão "Ver Perfil"
    Então o sistema exibe foto, selo "Verificado", nota média, total de serviços concluídos, descrição profissional, especialidades, galeria "Antes/Depois" e avaliações recentes

  Cenário 2: Profissional ainda sem histórico de serviços concluídos
    Dado que o profissional recém-aprovado no KYC ainda não possui avaliações
    Quando Ana abre seu perfil público
    Então o sistema exibe o selo "Profissional Verificado" e indica "Novo na plataforma - Sem avaliações ainda"

  Cenário 3: Ocultação de dados privados no perfil público [Privacidade]
    Dado que Ana está visualizando o perfil público de Roberto
    Quando a tela é carregada
    Então documentos de KYC, CPF, endereço residencial e telefone pessoal não são exibidos
```

---

#### HU-015: Aceitar ou recusar proposta de forma atômica

**Descrição (Padrão Connextra):**

```
Como uma cliente contratante (Ana Lima),
eu quero aceitar a proposta mais adequada (ou recusar propostas que não atendam), encerrando automaticamente o recebimento de novos orçamentos no aceite,
para que a contratação seja formalizada sem risco de duplo aceite.
```

**Dependências:**

- [x] Depende de: HU-013

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** CRITICA

**Validação INVEST:** Independente da tela de checkout (encaminha para ela), Negociável, Valiosa (define o vencedor do pedido), Estimável (5 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Aceite e recusa de propostas

  Cenário 1: Aceite atômico de uma proposta válida
    Dado que o pedido está "Aberto" e possui a proposta pendente de Roberto por R$ 150,00
    Quando Ana clica em "Aceitar" e confirma na tela "Confirmar Aceite"
    Então o sistema marca a proposta de Roberto como "Aceita"
    E altera o pedido para "Aguardando Pagamento"
    E encerra as demais propostas concorrentes automaticamente
    E direciona Ana para o pagamento em custódia

  Cenário 2: Recusa explícita de uma proposta
    Dado que Ana recebeu uma proposta que não deseja contratar
    Quando clica em "Recusar Proposta" e confirma
    Então a proposta muda para "Recusada" e o pedido continua aberto para outros orçamentos até o limite de 3

  Cenário 3: Tentativa de aceitar proposta que acabou de ser retirada [Exceção]
    Dado que Roberto retirou a proposta segundos antes da confirmação de Ana
    Quando Ana confirma o aceite
    Então o servidor recusa a transação atômica e exibe "Esta proposta não está mais disponível"
```

#### Especificação de Interface para a Funcionalidade (Wireframe):

> **Localização da imagem:** `docs/02_refinamento/img/wireframe-fn04-comparacao-aceite.png`

![Wireframe - Comparação e Aceite de Proposta de Orçamento](./img/wireframe-fn04-comparacao-aceite.png)

---

### FN-05: Retenção do Pagamento em Custódia Financeira (Escrow) — [F5 / Onda 2]

> **Valor de Negócio:** Elimina o risco de calote para ambas as partes e viabiliza a retenção segura e a futura cobrança da comissão de 12% a 15% apenas sobre serviços efetivamente concluídos.

#### HU-016: Pagar e reter valor do serviço em custódia

**Descrição (Padrão Connextra):**

```
Como uma cliente contratante (Ana Lima),
eu quero visualizar o resumo transparente de custos e pagar o valor do serviço com o saldo da carteira para retê-lo em custódia,
para que o profissional tenha garantia de pagamento sem receber antes da entrega.
```

**Dependências:**

- [x] Depende de: HU-015

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** CRITICA

**Validação INVEST:** Independente da tela de saldo insuficiente, Negociável (meios de recarga), Valiosa (protege transação financeira), Estimável (5 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Retenção de pagamento em custódia

  Cenário 1: Pagamento bem-sucedido com saldo disponível na carteira
    Dado que Ana aceitou a proposta de R$ 150,00 e possui R$ 200,00 de saldo disponível na carteira
    Quando acessa o checkout e clica em "Confirmar Pagamento em Custódia"
    Então o sistema debita R$ 150,00 do saldo disponível (`available_balance`) e transfere para saldo em custódia (`escrow_balance`)
    E registra a operação contábil no ledger com chave de idempotência única
    E muda o status do pedido para "Pago / Em Andamento"

  Cenário 2: Prevenção contra cobrança duplicada (idempotência) [Exceção]
    Dado que o pagamento da ordem já foi confirmado e retido em custódia
    Quando ocorre clique duplo ou reenvio de requisição com a mesma chave de idempotência
    Então o sistema não realiza novo débito na carteira
    E mantém exatamente uma retenção vinculada à ordem

  Cenário 3: Falha no servidor durante a transação [Exceção]
    Dado que ocorre erro inesperado durante o registro no banco de dados
    Quando a transação é abortada
    Então o rollback atômico garante que o saldo disponível não seja alterado sem registro correspondente
```

---

#### HU-017: Alertar saldo insuficiente e guiar recarga via Pix

**Descrição (Padrão Connextra):**

```
Como uma cliente contratante (Ana Lima),
eu quero ser informada do valor exato que falta quando meu saldo for insuficiente e gerar uma recarga Pix pelo valor faltante,
para que eu conclua o pagamento da contratação sem abandonar o pedido.
```

**Dependências:**

- [x] Depende de: HU-016

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** ALTA

**Validação INVEST:** Independente como fluxo auxiliar de recarga, Negociável, Valiosa (evita perda de conversão no checkout), Estimável (3 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Trava de saldo insuficiente e recarga Pix

  Cenário 1: Exibição da trava de saldo com cálculo do valor faltante
    Dado que o valor do serviço é R$ 150,00 e o saldo disponível de Ana é R$ 50,00
    Quando Ana tenta confirmar o pagamento em custódia
    Então o sistema bloqueia a retenção por `INSUFFICIENT_FUNDS`
    E exibe o painel com Valor (R$ 150,00), Seu Saldo (R$ 50,00), Faltam (R$ 100,00) e botão "Adicionar R$ 100,00 Agora"

  Cenário 2: Recarga via Pix Sandbox creditada na carteira
    Dado que Ana clicou em "Adicionar R$ 100,00 Agora" e gerou o código Pix Copia e Cola
    Quando a confirmação do webhook Pix é recebida pelo servidor
    Então o saldo disponível de Ana passa para R$ 150,00 e é lançado no extrato em tempo real

  Cenário 3: Código Pix expirado antes do pagamento [Exceção]
    Dado que o código Pix gerado expirou sem confirmação bancária
    Quando Ana retorna à tela de recarga
    Então o sistema informa a expiração e permite gerar um novo código Pix sem alterar o saldo
```

---

#### HU-018: Exibir confirmação de custódia garantida ao profissional

**Descrição (Padrão Connextra):**

```
Como um profissional autônomo (Roberto Mendes),
eu quero visualizar na ordem de serviço e na minha carteira a confirmação de que o pagamento está retido em custódia,
para que eu me desloque até o endereço da cliente com certeza de recebimento.
```

**Dependências:**

- [x] Depende de: HU-016

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** CRITICA

**Validação INVEST:** Independente na visão do prestador, Negociável, Valiosa (dá segurança ao prestador antes do deslocamento), Estimável (3 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Confirmação de custódia para o profissional

  Cenário 1: Exibição de garantia financeira na ordem e na carteira
    Dado que Ana concluiu o pagamento em custódia de R$ 150,00
    Quando Roberto abre a ordem de serviço ou sua Carteira
    Então o sistema exibe "Pagamento Retido e Garantido: R$ 150,00" e lista o lançamento futuro correspondente
    E libera a visualização do endereço completo para o deslocamento

  Cenário 2: Ordem aceita mas ainda sem pagamento concluído [Validação]
    Dado que a proposta foi aceita, mas Ana ainda não efetuou a retenção em custódia
    Quando Roberto consulta a ordem
    Então o sistema exibe o status "Aguardando Pagamento da Cliente"
    E recomenda aguardar a confirmação antes de iniciar o trajeto

  Cenário 3: Atualização em tempo real após pagamento da cliente
    Dado que Roberto está com a tela da ordem ou carteira aberta
    Quando Ana finaliza o pagamento em custódia
    Então o status é atualizado via canal em tempo real sem necessidade de reiniciar o aplicativo
```

---

#### HU-019: Estornar automaticamente valor em custódia por expiração ou cancelamento

**Descrição (Padrão Connextra):**

```
Como uma cliente contratante (Ana Lima),
eu quero receber estorno automático e integral para o saldo disponível da carteira se o pedido de emergência expirar sem atendimento ou for cancelado antes da execução,
para que meu dinheiro nunca fique retido sem serviço prestado.
```

**Dependências:**

- [x] Depende de: HU-016

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** ALTA

**Validação INVEST:** Independente (regra de proteção e estorno), Negociável (janelas de expiração), Valiosa (confiança financeira e conformidade), Estimável (5 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Estorno automático de custódia

  Cenário 1: Estorno automático de emergência expirada sem resposta
    Dado que um pedido em modo "Para Agora" possui R$ 150,00 retidos em custódia
    Quando o tempo limite de resposta expira sem aceite ou deslocamento do prestador
    Então o servidor transfere R$ 150,00 de `escrow_balance` de volta para `available_balance` de Ana
    E registra o estorno no ledger e no extrato da carteira

  Cenário 2: Cancelamento autorizado antes do início da execução
    Dado que a ordem está paga, mas o serviço ainda não iniciou check-in nem execução
    Quando a cliente cancela o atendimento conforme política vigente
    Então o valor retido em custódia é estornado integralmente ao saldo disponível da cliente

  Cenário 3: Tentativa de cancelamento unilateral com execução já iniciada [Exceção]
    Dado que o profissional já realizou check-in no local e iniciou o serviço
    Quando a cliente tenta cancelar diretamente sem mediação
    Então o sistema impede o estorno direto e orienta a abertura de suporte/mediação
```

#### Especificação de Interface para a Funcionalidade (Wireframe):

> **Localização da imagem:** `docs/02_refinamento/img/wireframe-fn05-custodia-pagamento.png`

![Wireframe - Retenção do Pagamento em Custódia Financeira](./img/wireframe-fn05-custodia-pagamento.png)

---

### FN-06: Chat em Tempo Real Vinculado à Ordem de Serviço — [F6 / Onda 3]

> **Valor de Negócio:** Reduz ruídos operacionais sobre portaria, horários e detalhes técnicos dentro de um canal auditável no próprio app, protegendo dados de contato pessoal e servindo como registro em eventuais disputas.

#### HU-020: Trocar mensagens de texto em tempo real no chat da ordem

**Descrição (Padrão Connextra):**

```
Como cliente (Ana Lima) ou profissional (Roberto Mendes),
eu quero enviar e receber mensagens de texto em tempo real em uma conversa vinculada exclusivamente à ordem de serviço contratada,
para que possamos combinar acesso e horário sem expor telefone pessoal.
```

**Dependências:**

- [x] Depende de: HU-015

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** CRITICA

**Validação INVEST:** Independente após vínculo da OS, Negociável, Valiosa (canal seguro de comunicação), Estimável (5 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Envio e recebimento de mensagens em tempo real

  Cenário 1: Troca de mensagens entre cliente e profissional vinculados à OS
    Dado que Ana e Roberto possuem a ordem #8942 contratada
    Quando Ana digita "Autorizei sua entrada na portaria do bloco B" e clica em "Enviar"
    Então a mensagem é persistida no banco e exibida imediatamente na tela de Roberto com horário de envio

  Cenário 2: Tentativa de envio de mensagem vazia ou apenas espaços [Validação]
    Dado que o campo de mensagem está vazio ou contém apenas espaços
    Quando o usuário toca no botão enviar
    Então o sistema não envia nem registra mensagem vazia

  Cenário 3: Bloqueio de acesso ao chat por terceiro não vinculado à ordem [Segurança]
    Dado que um usuário não é o cliente nem o profissional da ordem #8942
    Quando tenta consultar ou enviar mensagem nessa conversa
    Então as regras de RLS bloqueiam leitura e escrita
```

---

#### HU-021: Exibir resumo do serviço e eventos do sistema no chat

**Descrição (Padrão Connextra):**

```
Como cliente (Ana Lima) ou profissional (Roberto Mendes),
eu quero visualizar no cabeçalho do chat o resumo da ordem de serviço e mensagens automáticas de mudança de status,
para que tenhamos referência clara do combinado durante toda a conversa.
```

**Dependências:**

- [x] Depende de: HU-020

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** MEDIA

**Validação INVEST:** Independente de melhorias visuais de mensagem, Negociável, Valiosa (clareza operacional), Estimável (2 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Contexto da ordem e eventos do sistema no chat

  Cenário 1: Exibição de card fixo com dados da ordem no topo do chat
    Dado que a ordem #8942 é "Troca de Disjuntor" agendada para "15/10 às 14:30"
    Quando qualquer das partes abre o chat da ordem
    Então o cabeçalho fixo exibe o título do serviço e a data/hora combinada

  Cenário 2: Registro automático de mensagem de sistema após pagamento
    Dado que o pagamento em custódia da ordem #8942 foi confirmado
    Quando a tela de chat é carregada
    Então uma mensagem destacada de sistema exibe "Pagamento de R$ 150,00 confirmado em custódia"

  Cenário 3: Impedimento de falsificação de mensagem de sistema por usuário [Segurança]
    Dado que um usuário envia uma mensagem comum de texto
    Quando a mensagem é salva
    Então ela é exibida como mensagem do remetente e nunca com badge de evento do sistema
```

---

#### HU-022: Enviar fotos no chat e receber alertas de novas mensagens

**Descrição (Padrão Connextra):**

```
Como cliente (Ana Lima) ou profissional (Roberto Mendes),
eu quero anexar fotos pelo chat da ordem e receber alertas dentro do app quando chegarem novas mensagens,
para que dúvidas visuais sejam resolvidas rapidamente antes da execução.
```

**Dependências:**

- [x] Depende de: HU-020

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** ALTA

**Validação INVEST:** Independente do chat básico de texto, Negociável, Valiosa (agilidade no alinhamento técnico), Estimável (3 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Envio de imagens e notificações no chat

  Cenário 1: Envio de imagem válida pelo chat da ordem
    Dado que Ana está na tela do chat da ordem #8942
    Quando toca no botão de anexo, escolhe uma imagem JPG/PNG válida e confirma o envio
    Então o sistema faz upload seguro no bucket da ordem e exibe a imagem na conversa para ambas as partes

  Cenário 2: Notificação de nova mensagem quando o destinatário está em outra tela
    Dado que Roberto está na tela inicial do aplicativo
    Quando Ana envia uma nova mensagem no chat da ordem #8942
    Então o sino/aba de notificações de Roberto exibe indicador de mensagem não lida com atalho direto para o chat

  Cenário 3: Cancelamento de envio de anexo ou formato inválido [Exceção]
    Dado que o usuário seleciona um arquivo fora dos formatos de imagem permitidos
    Quando tenta anexar ao chat
    Então o sistema bloqueia o envio e exibe "Selecione apenas imagens válidas (JPG ou PNG)"
```

#### Especificação de Interface para a Funcionalidade (Wireframe):

> **Localização da imagem:** `docs/02_refinamento/img/wireframe-fn06-chat-servico.png`

![Wireframe - Chat em Tempo Real Vinculado à Ordem de Serviço](./img/wireframe-fn06-chat-servico.png)

---

### FN-07: Registro de Evidências Fotográficas (Antes e Depois) — [F7 / Onda 3]

> **Valor de Negócio:** Protege clientes e profissionais com comprovação visual irrefutável do estado inicial e do serviço finalizado, reduzindo disputas infundadas e alimentando o portfólio do prestador.

#### HU-023: Registrar check-in no local e fotos do estado inicial ("Antes")

**Descrição (Padrão Connextra):**

```
Como um profissional autônomo (Roberto Mendes),
eu quero registrar o check-in ao chegar ao endereço da cliente e anexar fotos do estado inicial ("Antes"),
para que eventuais avarias prévias fiquem documentadas antes de eu iniciar o reparo.
```

**Dependências:**

- [x] Depende de: HU-018

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** ALTA

**Validação INVEST:** Independente da etapa final de conclusão, Negociável, Valiosa (segurança jurídica no início do serviço), Estimável (3 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Check-in e registro de evidências iniciais

  Cenário 1: Check-in no local e envio de foto inicial "Antes"
    Dado que a ordem #8942 está paga em custódia e Roberto chegou ao endereço
    Quando Roberto aciona "Check-in no Local" e anexa ao menos uma foto do estado inicial
    Então o sistema registra o horário de início da execução, inicia o cronômetro da ordem e salva as fotos marcadas como "Antes"

  Cenário 2: Tentativa de check-in sem permissão de localização ou sem ordem paga [Exceção]
    Dado que a ordem ainda não foi paga em custódia
    Quando Roberto tenta iniciar a execução
    Então o sistema bloqueia o check-in até a confirmação do pagamento

  Cenário 3: Visualização das fotos "Antes" vinculadas à ordem [Rastreabilidade]
    Dado que Roberto anexou fotos do estado inicial
    Quando ocorre consulta aos registros da ordem #8942
    Então as fotos permanecem vinculadas com timestamp de captura imutável
```

---

#### HU-024: Capturar as 4 fotos obrigatórias de conclusão ("Depois")

**Descrição (Padrão Connextra):**

```
Como um profissional autônomo (Roberto Mendes),
eu quero enviar as 4 fotos obrigatórias de conclusão ("Visão Geral", "Detalhes da Peça", "Outro Ângulo" e "Ambiente Limpo"),
para que a entrega seja comprovada e o fluxo avance para a validação do PIN.
```

**Dependências:**

- [x] Depende de: HU-023

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** CRITICA

**Validação INVEST:** Independente da etapa de digitação do PIN (pré-requisito explícito), Negociável (quantidade/rótulos por categoria), Valiosa (garante padrão de entrega), Estimável (5 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Checklist das 4 fotos obrigatórias de conclusão

  Cenário 1: Preenchimento completo dos 4 slots obrigatórios
    Dado que Roberto finalizou o reparo e abriu a tela "Evidências do Serviço"
    Quando captura ou anexa uma foto válida em cada um dos 4 slots ("Visão Geral", "Detalhes da Peça", "Outro Ângulo", "Ambiente Limpo")
    Então o contador exibe "Fotos obrigatórias (4/4)"
    E o botão "Finalizar Serviço" é habilitado

  Cenário 2: Tentativa de finalizar com checklist incompleto [Validação]
    Dado que apenas 3 das 4 fotos obrigatórias foram anexadas
    Quando Roberto visualiza a tela de evidências
    Então o botão "Finalizar Serviço" permanece desabilitado
    E exibe a indicação "3/4" até o preenchimento do último slot

  Cenário 3: Remoção e substituição de foto antes do envio
    Dado que Roberto capturou as 4 fotos, mas uma ficou desfocada
    Quando toca no ícone de remover da foto desejada
    Então o slot volta ao estado vazio, o contador retorna para "3/4" e o botão é desabilitado até nova captura
```

---

#### HU-025: Revisar evidências Antes e Depois na tela da cliente

**Descrição (Padrão Connextra):**

```
Como uma cliente contratante (Ana Lima),
eu quero visualizar na tela do meu pedido as fotos "Antes" e "Depois" enviadas pelo profissional antes de entregar meu PIN,
para que eu tenha certeza de que o serviço e a limpeza foram entregues conforme combinado.
```

**Dependências:**

- [x] Depende de: HU-024

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** ALTA

**Validação INVEST:** Independente na visão da cliente, Negociável, Valiosa (dá segurança para liberar pagamento), Estimável (3 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Revisão das evidências pela cliente

  Cenário 1: Exibição do comparativo Antes e Depois para a cliente
    Dado que Roberto concluiu o envio das 4 fotos obrigatórias na ordem #8942
    Quando Ana abre a tela da ordem para conferência
    Então o sistema exibe as miniaturas rotuladas de "Antes" e "Depois" com opção de ampliação

  Cenário 2: Aprovação visual direcionando para exibição do PIN
    Dado que Ana conferiu as 4 fotos de conclusão
    Quando clica em "Aprovar Entrega e Exibir PIN"
    Então o sistema exibe o código PIN de 4 dígitos para conclusão presencial

  Cenário 3: Cliente identifica serviço incompleto pelas evidências [Exceção]
    Dado que Ana visualiza as fotos enviadas e constata que o reparo não foi concluído
    Quando clica em "Reportar Problema / Disputa"
    Então o sistema não exibe/libera o PIN ao prestador e direciona para a abertura de mediação
```

#### Especificação de Interface para a Funcionalidade (Wireframe):

> **Localização da imagem:** `docs/02_refinamento/img/wireframe-fn07-evidencias-fotograficas.png`

![Wireframe - Registro de Evidências Fotográficas (Antes e Depois)](./img/wireframe-fn07-evidencias-fotograficas.png)

---

### FN-08: Liberação do Pagamento em Custódia por PIN Presencial — [F8 / Onda 3]

> **Valor de Negócio:** Garante a prova presencial de entrega sem atritos, autoriza o repasse líquido ao prestador com cobrança transparente da comissão (12%–15%) e conclui o ciclo econômico da plataforma.

#### HU-026: Exibir PIN de 4 dígitos exclusivamente para a cliente

**Descrição (Padrão Connextra):**

```
Como uma cliente contratante (Ana Lima),
eu quero visualizar um código PIN único de 4 dígitos (e seu QR Code equivalente) apenas na tela do meu pedido pago,
para que ninguém consiga liberar o dinheiro em custódia sem minha autorização presencial.
```

**Dependências:**

- [x] Depende de: HU-016

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** CRITICA

**Validação INVEST:** Independente para geração/exibição segura do PIN, Negociável, Valiosa (controle de segurança da cliente), Estimável (3 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Exibição restrita do PIN de liberação

  Cenário 1: Geração e exibição do PIN para a cliente contratante
    Dado que a ordem #8942 foi paga em custódia por Ana
    Quando Ana acessa os detalhes da ordem ou aprova as evidências
    Então o sistema exibe o código PIN de 4 dígitos e o QR Code correspondente apenas para sua conta

  Cenário 2: Bloqueio de acesso ao PIN pelo profissional via API/banco [Segurança]
    Dado que Roberto é o profissional contratado na ordem #8942
    Quando uma consulta tenta ler o campo PIN diretamente no banco
    Então as políticas restritivas de coluna/tabela (ADR-0007) negam o retorno do PIN ao prestador

  Cenário 3: Exibição de alerta orientando uso presencial do PIN
    Dado que o PIN está visível na tela de Ana
    Quando a tela é renderizada
    Então exibe o aviso "Informe este código ao profissional apenas após conferir o serviço concluído"
```

---

#### HU-027: Validar código PIN ou QR Code informado pela cliente

**Descrição (Padrão Connextra):**

```
Como um profissional autônomo (Roberto Mendes),
eu quero digitar o PIN de 4 dígitos informado pela cliente (ou ler o QR Code na tela dela) após concluir as evidências,
para que o servidor valide a entrega presencial e encerre a ordem de serviço.
```

**Dependências:**

- [x] Depende de: HU-024, HU-026

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** CRITICA

**Validação INVEST:** Independente como etapa de validação presencial, Negociável, Valiosa (gatilho oficial de conclusão), Estimável (5 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Validação do PIN presencial pelo profissional

  Cenário 1: Validação de PIN correto após envio das 4 fotos
    Dado que Roberto já enviou as 4 fotos obrigatórias da ordem #8942 e o PIN válido é "7391"
    Quando Roberto digita "7391" (ou escaneia o QR Code correspondente) e confirma
    Então o servidor valida o PIN, marca a ordem como "Concluída" e dispara a liberação da custódia

  Cenário 2: Digitação de PIN incorreto [Exceção]
    Dado que Roberto está na tela "Liberar Pagamento"
    Quando informa o código incorreto "0000"
    Então o servidor rejeita a validação, mantém o valor em custódia e exibe "PIN incorreto. Verifique com a cliente"

  Cenário 3: Acesso à opção de impasse quando a cliente não possui ou recusa o código [Exceção]
    Dado que Roberto está no local, mas a cliente não tem ou se recusa a informar o código
    Quando clica em "Tive um problema / Cliente sem código"
    Então o sistema direciona Roberto para o fluxo seguro de mediação (FN-10) preservando a custódia
```

---

#### HU-028: Creditar valor líquido na carteira do profissional e solicitar saque Pix

**Descrição (Padrão Connextra):**

```
Como um profissional autônomo (Roberto Mendes),
eu quero receber o crédito líquido em minha carteira disponível imediatamente após a validação do PIN (descontada a comissão de 12% a 15%) e solicitar saque via Pix,
para que eu usufrua dos meus ganhos com transparência financeira.
```

**Dependências:**

- [x] Depende de: HU-027

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** CRITICA

**Validação INVEST:** Independente na camada contábil após gatilho do PIN, Negociável (percentual da comissão), Valiosa (monetização e remuneração), Estimável (5 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Liquidação líquida e saque Pix do profissional

  Cenário 1: Crédito líquido após validação do PIN
    Dado que o valor retido em custódia na ordem #8942 era R$ 150,00 com taxa de comissão de 12% (R$ 18,00)
    Quando o PIN é validado com sucesso
    Então o ledger debita R$ 150,00 do `escrow_balance` da cliente, registra a comissão de R$ 18,00 e credita R$ 132,00 no saldo disponível da carteira de Roberto

  Cenário 2: Solicitação de saque Pix dentro do saldo disponível
    Dado que Roberto possui R$ 332,00 disponíveis em carteira e chave Pix cadastrada
    Quando solicita saque de R$ 200,00
    Então o sistema registra o saque e atualiza o saldo disponível para R$ 132,00

  Cenário 3: Tentativa de saque maior que o saldo disponível [Validação]
    Dado que Roberto possui R$ 132,00 disponíveis
    Quando tenta sacar R$ 500,00
    Então o sistema bloqueia a operação e exibe "Valor solicitado superior ao saldo disponível"
```

#### Especificação de Interface para a Funcionalidade (Wireframe):

> **Localização da imagem:** `docs/02_refinamento/img/wireframe-fn08-liberacao-pin.png`

![Wireframe - Liberação do Pagamento por PIN Presencial](./img/wireframe-fn08-liberacao-pin.png)

---

### FN-09: Avaliação Mútua Bidirecional em Sistema Cego — [F9 / Onda 4]

> **Valor de Negócio:** Constrói reputação autêntica para clientes e profissionais através de avaliações cegas, evitando notas retaliatórias e elevando a qualidade contínua dos atendimentos no marketplace.

#### HU-029: Avaliar profissional após conclusão do serviço

**Descrição (Padrão Connextra):**

```
Como uma cliente contratante (Ana Lima),
eu quero atribuir notas de 1 a 5 estrelas por critério e escrever um comentário opcional sobre o profissional após o término do serviço,
para que outros usuários conheçam a qualidade do trabalho realizado.
```

**Dependências:**

- [x] Depende de: HU-027

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** ALTA

**Validação INVEST:** Independente da avaliação feita pelo profissional, Negociável, Valiosa (alimenta o ranking de confiança), Estimável (3 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Avaliação do profissional pela cliente

  Cenário 1: Envio de avaliação com notas e comentário opcional
    Dado que a ordem #8942 foi concluída via PIN
    Quando Ana atribui notas de 1 a 5 estrelas nos critérios obrigatórios (Qualidade, Pontualidade, Limpeza), escreve "Serviço rápido e organizado" e clica em "Enviar Avaliação"
    Então o sistema registra a avaliação vinculada à ordem #8942 e exibe mensagem de confirmação

  Cenário 2: Tentativa de envio com critério obrigatório não pontuado [Validação]
    Dado que Ana deixou o critério "Pontualidade" sem estrelas selecionadas
    Quando tenta clicar em "Enviar Avaliação"
    Então o botão permanece desabilitado ou exibe "Selecione todos os critérios obrigatórios"

  Cenário 3: Tentativa de avaliar a mesma ordem duas vezes [Exceção]
    Dado que Ana já enviou sua avaliação para a ordem #8942
    Quando tenta submeter uma segunda avaliação para a mesma ordem
    Então o banco recusa a duplicidade e informa "Você já avaliou este serviço"
```

---

#### HU-030: Avaliar cliente após pagamento em critérios definidos

**Descrição (Padrão Connextra):**

```
Como um profissional autônomo (Roberto Mendes),
eu quero avaliar a cliente nos 5 critérios de atendimento (simpatia, educação, recepção, comunicação e pontualidade) após receber pelo serviço,
para que a reputação na plataforma reflita o comportamento de ambos os lados.
```

**Dependências:**

- [x] Depende de: HU-027

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** MEDIA

**Validação INVEST:** Independente da avaliação da cliente, Negociável, Valiosa (protege prestadores contra clientes problemáticos), Estimável (3 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Avaliação da cliente pelo profissional

  Cenário 1: Envio completo dos 5 critérios pelo profissional
    Dado que Roberto recebeu o pagamento da ordem #8942
    Quando preenche as estrelas para Simpatia, Educação, Recepção, Comunicação e Pontualidade e clica em "Enviar Avaliação"
    Então o sistema salva a avaliação e redireciona Roberto para a tela de agradecimento

  Cenário 2: Critério obrigatório ausente bloqueia o envio [Validação]
    Dado que Roberto preencheu apenas 4 dos 5 critérios obrigatórios
    Quando visualiza o rodapé da tela "Avaliar Cliente"
    Então o sistema exibe "Selecione todos os critérios para enviar" e mantém o botão desabilitado

  Cenário 3: Envio sem comentário opcional [Validação]
    Dado que Roberto pontuou todos os 5 critérios e deixou o campo de comentário vazio
    Quando clica em "Enviar Avaliação"
    Então o sistema aceita normalmente e grava a avaliação sem exigir texto
```

---

#### HU-031: Ocultar avaliações em sistema cego até envio mútuo

**Descrição (Padrão Connextra):**

```
Como cliente (Ana Lima) ou profissional (Roberto Mendes),
eu quero que a avaliação enviada pela outra parte permaneça oculta até que ambos tenham avaliado (ou até encerrar o prazo da janela),
para que ninguém dê nota baixa por retaliação ou influência prévia.
```

**Dependências:**

- [x] Depende de: HU-029, HU-030

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** ALTA

**Validação INVEST:** Independente na regra de visibilidade/publicação, Negociável (prazo da janela cega, ex.: 7 dias), Valiosa (integridade do sistema de reputação), Estimável (3 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Publicação por sistema cego das avaliações

  Cenário 1: Avaliação oculta enquanto apenas uma parte avaliou
    Dado que Ana enviou sua avaliação na ordem #8942, mas Roberto ainda não enviou a dele dentro do prazo
    Quando Roberto acessa o aplicativo antes de avaliar
    Então a nota e o comentário de Ana permanecem ocultos para Roberto

  Cenário 2: Liberação simultânea após ambas as partes avaliarem
    Dado que Ana já havia avaliado a ordem #8942
    Quando Roberto envia sua avaliação
    Então ambas as avaliações são publicadas imediatamente e passam a compor a média pública dos perfis

  Cenário 3: Expiração do prazo da janela cega [Regra temporal]
    Dado que apenas Ana avaliou e o prazo limite de 7 dias após a conclusão expirou
    Quando o job de expiração é executado
    Então a avaliação de Ana é publicada automaticamente e o prazo de Roberto é encerrado
```

#### Especificação de Interface para a Funcionalidade (Wireframe):

> **Localização da imagem:** `docs/02_refinamento/img/wireframe-fn09-avaliacao-mutua.png`

![Wireframe - Avaliação Mútua Bidirecional em Sistema Cego](./img/wireframe-fn09-avaliacao-mutua.png)

---

### FN-10: Suporte e Mediação de Disputas com Bloqueio de Custódia — [F10 / Onda 4]

> **Valor de Negócio:** Fornece salvaguarda jurídica e operacional para casos de exceção (impasse no PIN, serviço inacabado ou avaria), resolvendo conflitos com base em provas auditáveis (fotos, chat e check-in).

#### HU-032: Abrir chamado de suporte ou mediação com evidências

**Descrição (Padrão Connextra):**

```
Como cliente (Ana Lima) ou profissional (Roberto Mendes),
eu quero abrir um chamado de suporte ou disputa a partir de uma ordem ativa informando o motivo e anexando provas,
para que a equipe da plataforma analise o impasse com imparcialidade.
```

**Dependências:**

- [x] Depende de: HU-016

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** ALTA

**Validação INVEST:** Independente como fluxo de exceção, Negociável (categorias de motivo), Valiosa (canal formal de resolução de conflito), Estimável (5 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Abertura de chamado de suporte e disputa

  Cenário 1: Abertura de disputa a partir da ordem ou impasse no PIN
    Dado que existe uma ordem paga #8942 e ocorreu desacordo na conclusão ou ausência do PIN
    Quando o usuário seleciona o motivo, escreve o relato detalhado, anexa evidências e clica em "Abrir Chamado de Mediação"
    Então o sistema registra o ticket de suporte vinculado à ordem #8942 e exibe o número de protocolo

  Cenário 2: Tentativa de abrir disputa sem motivo ou relato [Validação]
    Dado que o usuário está na tela de abertura de disputa
    Quando deixa o campo de motivo ou relato vazio e tenta enviar
    Então o sistema bloqueia o envio e exibe "Informe o motivo e descreva o ocorrido"

  Cenário 3: Impedimento de abrir duas disputas abertas simultâneas na mesma ordem [Exceção]
    Dado que já existe uma disputa com status "Em mediação" para a ordem #8942
    Quando uma das partes tenta abrir nova disputa para a mesma ordem
    Então o sistema redireciona para o protocolo já existente
```

---

#### HU-033: Bloquear automaticamente o saldo em custódia e gerar protocolo

**Descrição (Padrão Connextra):**

```
Como cliente (Ana Lima) ou profissional (Roberto Mendes),
eu quero que o valor da ordem fique bloqueado em custódia e vinculado a um protocolo único assim que uma disputa for aberta,
para que nenhuma das partes movimente o dinheiro antes da decisão da mediação.
```

**Dependências:**

- [x] Depende de: HU-032

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** CRITICA

**Validação INVEST:** Independente na regra de bloqueio financeiro, Negociável, Valiosa (impede fraude ou saque indevido durante conflito), Estimável (5 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Congelamento automático de custódia durante disputa

  Cenário 1: Bloqueio da custódia e geração de protocolo único
    Dado que a ordem #8942 possui R$ 150,00 em custódia
    Quando o chamado de mediação é criado
    Então o sistema altera a ordem para "Em Disputa", gera protocolo único (ex.: `#DSP-8492`) e congela os R$ 150,00 no `escrow_balance`
    E preserva em registro imutável as fotos Antes/Depois, histórico do chat e check-in

  Cenário 2: Bloqueio de liberação por PIN enquanto houver disputa ativa [Segurança]
    Dado que a ordem #8942 está em status "Em Disputa"
    Quando qualquer tentativa de validação de PIN ou cancelamento comum é enviada
    Então o servidor bloqueia a operação até o encerramento oficial da mediação

  Cenário 3: Exibição destacada do valor bloqueado na carteira do prestador
    Dado que a ordem está em mediação com protocolo `#DSP-8492`
    Quando Roberto consulta "Próximos Lançamentos" na carteira
    Então o item aparece destacado como "Em Mediação - R$ 150,00 (#DSP-8492)" e fora do saldo disponível para saque
```

---

#### HU-034: Acompanhar protocolo e aplicar desfecho financeiro da mediação

**Descrição (Padrão Connextra):**

```
Como cliente (Ana Lima) ou profissional (Roberto Mendes),
eu quero acompanhar o andamento do protocolo de mediação e receber notificação da decisão final com registro no extrato,
para que eu tenha transparência total sobre o estorno ao cliente ou liberação ao profissional.
```

**Dependências:**

- [x] Depende de: HU-033

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** MEDIA

**Validação INVEST:** Independente como tela de acompanhamento e resolução, Negociável, Valiosa (fecha o ciclo de disputa com rastreabilidade contábil), Estimável (3 pts), Pequena, Testável.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Acompanhamento e resolução da disputa

  Cenário 1: Resolução favorável à cliente (estorno integral)
    Dado que o protocolo `#DSP-8492` está "Em Mediação" com R$ 150,00 bloqueados
    Quando a mediação conclui pelo estorno à cliente
    Então o ledger devolve R$ 150,00 ao saldo disponível de Ana, encerra o protocolo como "Resolvido" e notifica ambas as partes

  Cenário 2: Resolução favorável ao profissional (liberação líquida)
    Dado que o protocolo `#DSP-8492` está "Em Mediação" com comprovação completa de execução
    Quando a mediação conclui pela liberação ao prestador
    Então o ledger credita o valor líquido na carteira de Roberto descontando a comissão da plataforma e notifica ambas as partes

  Cenário 3: Consulta da linha do tempo do protocolo pelo usuário
    Dado que o usuário possui um protocolo de disputa aberto ou encerrado
    Quando acessa "Meus Chamados" e seleciona `#DSP-8492`
    Então o sistema exibe a linha do tempo de etapas, evidências vinculadas e decisão final registrada
```

#### Especificação de Interface para a Funcionalidade (Wireframe):

> **Localização da imagem:** `docs/02_refinamento/img/wireframe-fn10-mediacao-disputas.png`

![Wireframe - Suporte e Mediação de Disputas](./img/wireframe-fn10-mediacao-disputas.png)
