# Portfólio de QA — Eduardo Ilmar de Carvalho Oliveira

*Estudante de Análise e Desenvolvimento de Sistemas (ADS) · QA manual júnior em formação*

## Sobre

Estudo QA de forma prática, em paralelo à faculdade de ADS. Este documento reúne o que já produzi: relatórios de bug, casos e cenários de teste e testes de API no Postman. Os itens com apps fictícios (PedeAí e app bancário) são exercícios. O relatório do app de saúde é de um bug real que encontrei.

## Foco e conhecimentos

- Testes manuais, funcionais e não-funcionais
- Escrita de casos e cenários de teste
- Registro de bugs com pré-condição, passos, resultado esperado x obtido, contorno e severidade
- Testes de API com Postman (GET, POST, PUT, DELETE e status codes)
- Conceitos estudados: smoke, sanity, regressão, exploratório, teste baseado em risco, Shift Left e Shift Right, TDD, BDD, caixa-preta, cinza e branca, desempenho, carga, estresse, segurança e compatibilidade
- Em estudo: Git e GitHub, Python e, mais adiante, automação de testes

## 1. Relatórios de bug

### 1.1 App de saúde: registro diário não é enviado (bug real)

**Jira.** QA-4 - Projeto QA - Eduardo
**Prioridade.** Alta

**Reteste.** Testei de novo no mesmo dia e o erro continuou. Preciso sair e fazer login de novo para conseguir enviar.

**Título:** App não confirma nem envia o registro diário ao clicar em “Registrar”

**Ambiente:** Motorola Moto G24, Android 14, app versão 2.5.0, Wi-Fi

**Passos para reproduzir:**

1. Abrir o app e fazer login
2. Acessar a tela de registro diário
3. Marcar “Sim” em ocorrência no dia
4. Informar a quantidade “2”
5. Responder a pergunta da medicação (se o app pedir)
6. Clicar em “Registrar”

**Resultado esperado:** o app exibe uma mensagem confirmando o registro do dia.

**Resultado obtido:** nada acontece e o app continua na mesma tela, sem mensagem de erro e sem enviar.

**Contorno:** sair do app, fazer login de novo e reenviar. Depois disso o envio funciona.

**Frequência:** 4 de 4 tentativas, com quantidades diferentes.

**Evidência:** vídeo de tela.

**Severidade:** Alta. Bloqueia a ação principal do app, mas existe contorno. Sem o contorno seria Crítica.

### 1.2 PedeAí (app fictício): cupom perdido ao ir para o pagamento

**Título:** Cupom aplicado no carrinho é perdido ao ir para o pagamento e o pedido é cobrado sem desconto

**Ambiente:** Samsung Galaxy A54, Android 14, app versão 8.4.0, Wi-Fi, conta de teste nova

**Passos para reproduzir:**

1. Abrir o app e fazer login
2. Escolher o restaurante “Burger Central”
3. Adicionar 2 hambúrgueres (R$ 18,00 cada) ao carrinho
4. No carrinho, aplicar o cupom BEMVINDO10 (o total mostra R$ 32,40)
5. Tocar em “Ir para o pagamento”

**Resultado esperado:** a tela de pagamento mostra o total com desconto (R$ 32,40) e o cupom continua aplicado.

**Resultado obtido:** a tela de pagamento mostra R$ 36,00, sem desconto, e o cupom some da lista. Ao finalizar, o pedido é concluído com o valor de R$ 36,00.

**Contorno:** aplicar o cupom direto na tela de pagamento, ou voltar ao carrinho e reaplicar o cupom.

**Frequência:** 5 de 5 tentativas.

**Evidência:** vídeo de tela.

**Severidade:** Alta. Existe contorno e o usuário consegue perceber a diferença, mas o bug causa cobrança a mais e pode passar despercebido, então vale priorizar a correção.

### 1.3 PedeAí (app fictício): botão sem resposta quando não há endereço

**Título:** Botão “Finalizar pedido” não responde quando não há endereço cadastrado

**Ambiente:** Samsung Galaxy A54, Android 14, app versão 8.4.0, Wi-Fi

**Pré-condição:** conta sem nenhum endereço cadastrado.

**Passos para reproduzir:**

1. Abrir o app e fazer login
2. Escolher o restaurante “Pizza Real”
3. Adicionar 1 pizza de R$ 40,00 ao carrinho
4. No carrinho, tocar em “Finalizar pedido”

**Resultado esperado:** o app avisa que é preciso cadastrar um endereço (ou leva o usuário à tela de cadastro).

**Resultado obtido:** o app continua na mesma tela, sem nenhuma mensagem.

**Contorno:** cadastrar um endereço antes de finalizar. Depois disso o botão funciona normalmente.

**Frequência:** 3 de 3 tentativas.

**Evidência:** vídeo de tela.

**Severidade:** Alta. Bloqueia a finalização do pedido sem avisar o motivo. Não é Crítica porque existe um contorno simples.

## 2. Casos de teste (app bancário, exercício)

### 2.1 Envio de Pix com chave inexistente

**Passos:**

1. Acessar o app e fazer login
2. Ir até a tela do Pix
3. Preencher o campo com uma chave Pix que não existe (ex.: chave123naoexiste@teste.com)
4. Clicar em “Enviar”

**Resultado esperado:** o sistema exibe uma mensagem de erro informando que a chave é inexistente, e a transferência não é concluída.

### 2.2 Envio de Pix com valor maior que o saldo

**Passos:**

1. Acessar o app e fazer login
2. Ir até a tela do Pix
3. Preencher o campo com um valor maior que o saldo
4. Clicar em “Enviar”

**Resultado esperado:** o sistema exibe uma mensagem de erro informando que o valor do Pix é maior que o saldo existente.

## 3. Cenários de teste

### 3.1 Carga no registro diário (app de saúde)

Simular 100 usuários registrando o dia ao mesmo tempo e observar:

- se todos os 100 registros foram salvos corretamente;
- se o tempo de resposta fica abaixo de 3 segundos;
- se a taxa de erros é 0% e o sistema não cai.

### 3.2 Segurança no acesso ao histórico

Tentar abrir o histórico sem estar logado e observar se o app bloqueia o acesso, não exibe nenhum dado do histórico e pede login e senha.

### 3.3 Compatibilidade em tela pequena

Abrir o app em um celular de tela pequena e observar se os campos de login e senha e o botão “Enviar” aparecem inteiros, sem partes cortadas, e se dá para tocar neles normalmente.

## 4. Cenário em BDD (Dado / Quando / Então)

**Cenário:** Realizar Pix com chave inexistente

- **Dado** que o usuário está logado no app
- **E** está na tela de enviar Pix
- **Quando** ele preenche a chave Pix com uma chave que não existe
- **E** aperta “Enviar Pix”
- **Então** o app exibe a mensagem “Chave Pix inexistente”
- **E** a transferência não é realizada

## 5. Testes de API no Postman

API pública de prática (ReqRes). Por ser uma API de demonstração, ela simula as respostas e não valida dados de verdade, o que expliquei em cada ponto abaixo.

| Requisição | Status | Observação |
|---|---|---|
| GET /api/users?page=2 | 200 | Lista de usuários da página 2, com 6 por página |
| GET /api/users?page=1&per_page=3 | 200 | Vieram 3 usuários e o total de páginas passou a ser 4 |
| POST /api/users (nome e cargo) | 201 | A API devolveu o dado enviado, mais um id e a data de criação |
| POST /api/users (corpo vazio) | 201 | Teste negativo. O esperado era erro 400, mas a API aceitou. É limitação do ambiente de demonstração |
| PUT /api/users/2 | 200 | Devolveu os dados atualizados e a data de atualização |
| DELETE /api/users/2 | 204 | Sucesso sem conteúdo |
| GET /api/users/23 | 404 | Usuário inexistente, com corpo vazio |
| GET /api/users/2 (depois do DELETE) | 200 | O usuário ainda aparece, porque a API simula a exclusão. Limitação do ambiente, e não um bug |

## 6. Relatório de bug de API (Postman)

**Título:** API aceita cadastro de usuário com corpo vazio e retorna 201

**Ambiente:** Postman, API pública de prática (ReqRes), endpoint `https://reqres.in/api/users`

**Pré-condição:** Postman aberto e acesso à internet. Não é preciso autenticação.

**Passos para reproduzir:**

1. Abrir o Postman e criar uma nova requisição
2. Escolher o método POST
3. Colar a URL `https://reqres.in/api/users`
4. Na aba Body, deixar o corpo completamente vazio
5. Clicar em Send

**Resultado esperado:** a API rejeita o pedido com status 400, porque faltam os campos obrigatórios (nome e cargo).

**Resultado obtido:** a API responde 201 (criado) e devolve um id e a data de criação, sem nenhum dado de usuário e sem mensagem de erro.

**Frequência:** observado na execução do teste.

**Evidência:** print da resposta do Postman, com o status 201 e o corpo da resposta.

**Severidade:** Baixa neste caso, porque a API é de demonstração e não valida dados de propósito (limitação do ambiente). Em um sistema real, aceitar um cadastro vazio seria um bug de validação de dados, com severidade a definir conforme o impacto, geralmente Média.
