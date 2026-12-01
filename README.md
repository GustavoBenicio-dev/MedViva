# MedViva

Protótipo de um aplicativo de consultas médicas domiciliares, com painel de gestão para a clínica.

Este repositório é um **trabalho acadêmico** e não um produto em produção. Todos os dados (pacientes, médicos, preços, consultas e valores financeiros) são fictícios.

## Sobre o trabalho

- **Instituição:** Faculdade Internacional da Paraíba, João Pessoa
- **Disciplina:** Exploração Digital e Fundamentos Tecnológicos (A3), "Da Loja da Esquina ao Negócio Digital"
- **Período:** 2026/2
- **Professores:** André Nascimento e Roberto Lucas Campos
- **Programas ligados ao trabalho:** Ânima NEST e Ânima HUB (plataforma WAY)

O objetivo da disciplina é escolher uma empresa offline de pequeno porte e propor a sua transformação digital. Este repositório guarda o MVP exigido: um protótipo navegável de uma ferramenta de gestão da transformação digital, com mais de uma tela e interação real, ligado ao diagnóstico e ao canvas do modelo de negócio.

## Integrantes

| Nome | Curso |
|---|---|
| João Wictor de Araújo Almeida | Ciência da Computação |
| Gustavo Brandão de Moura Benicio | Ciência da Computação |
| Áron Guilherme Falcão de Lima | Análise e Desenvolvimento de Sistemas |
| Fabius Maximus Araújo Santos | Análise e Desenvolvimento de Sistemas |

## A ideia

A MedViva é uma clínica que atendia apenas de forma presencial e offline. Muitos pacientes antigos, como idosos, pessoas em pós-operatório e pessoas com mobilidade reduzida, já não conseguem ir até a clínica. O app foi pensado para **quem já é paciente da clínica**: ele mantém o vínculo com esses pacientes e leva o atendimento até a casa deles, sem precisar captar clientes novos.

Problemas do modelo offline que o projeto ataca:

- Dificuldade de ir até a clínica.
- Agendamento por telefone ou WhatsApp sem confirmação, o que gera faltas (cerca de 22%) e remarcações.
- Valores pouco claros para o paciente.
- Prontuário em papel.

Metas do projeto: reduzir as faltas de 22% para 6% e o tempo de confirmação de cerca de 1 dia para 8 minutos.

## O que o protótipo faz

O app começa pelo login e cada perfil vê somente o que precisa (princípio do mínimo necessário da LGPD).

**Paciente**
- Agendamento em 4 fases: especialidade, médico, dia e horário, e pagamento (Pix ou cartão) na mesma página.
- Escolha entre consulta em domicílio ou na clínica.
- Horários livres calculados pela duração de cada consulta.
- Motivo da consulta escolhido em menu, sem digitar.
- Taxa de deslocamento calculada pela distância, com tarifa social para bairros de baixa renda.
- Minhas consultas, com remarcar, avisar atraso e cancelar.
- Histórico completo, com anotações, receitas, exames e retornos.
- Notificações e tela de dados pessoais (único perfil que vê o CPF completo).

**Médico**
- Pendentes: inicia o deslocamento (o paciente é avisado) e avisa atraso.
- Em atendimento: anotações do prontuário, prescrição, pedido de exames e retorno.
- Exames e receitas e Prontuários.
- Não vê CPF nem o valor da consulta.

**Gestão da clínica**
- Visão geral com cartões, gráfico de receita e despesas, perfil dos pacientes e visitas do dia.
- Agenda geral, com filtro por status.
- Pacientes: edição de dados (sem CPF) e envio de avisos, por exemplo quando a clínica estiver fechada.
- Digitalização: checklists das tecnologias escolhidas e da LGPD.
- Indicadores com metas editáveis por dia, semana e mês.
- Estratégia: defesa das decisões do produto, por que existem metas, previsão de lucro, ponto de equilíbrio e simulador de deslocamento.
- Acessos (LGPD): quem vê o quê.

## Tecnologias escolhidas no projeto

1. App e e-commerce (agendamento e pagamento)
2. ERP/CRM e nuvem (prontuário eletrônico e agenda)
3. IA e automação (lembretes e chatbot)
4. Ética, segurança e LGPD (item obrigatório)

O protótipo em si usa apenas HTML, CSS e JavaScript puros, em um único arquivo, sem bibliotecas e sem servidor.

## Como usar

1. Baixe o arquivo `medviva.html`.
2. Abra no navegador (Chrome, Edge, Firefox ou Safari). Não precisa instalar nada.

Os dados reiniciam sempre que a página é recarregada, pois o protótipo não tem banco de dados.

### Contas de teste

Todas com a senha `123`:

| E-mail | Perfil |
|---|---|
| maria@teste.com | Paciente |
| carlos@teste.com | Médico (Dr. Carlos Mendes) |
| luiza@teste.com | Médica (Dra. Luiza Prado) |
| helena@teste.com | Gestão da clínica |

Para testar o cadastro, use um código de paciente de `MV-002` a `MV-006`. Só pacientes já cadastrados pela clínica podem criar conta.

## Como o código está organizado

O arquivo `medviva.html` tem um índice no topo do JavaScript, com 9 seções numeradas:

| Seção | Conteúdo |
|---|---|
| 1. Dados fictícios | clínica, preços, bairros, médicos, pacientes, contas, consultas, metas |
| 2. Estado da tela | passo do agendamento, aba atual, filtros |
| 3. Funções ajudantes | dinheiro, horários livres, deslocamento, cálculo de lucro |
| 4. Gráficos | receita e perfil dos pacientes |
| 5. Ações | o que cada botão faz |
| 6. Telas do paciente | uma função por tela |
| 7. Telas do médico | uma função por tela |
| 8. Telas da gestão | uma função por tela |
| 9. Menu e desenho | login e montagem da página |

Regra principal: toda ação altera os dados (seção 1) e depois chama `render()`, que redesenha a tela. Se algo mudou e não apareceu, provavelmente faltou chamar `render()`.

### Onde mexer

| Quero mudar | Onde |
|---|---|
| Cores | início do arquivo, em `:root` |
| Médicos, preços e duração da consulta | seção 1, `MEDICOS` |
| Taxa de deslocamento e tarifa social | seção 1, `TAXA_KM`, `TAXA_MIN`, `DESCONTO_SOCIAL` |
| Bairros e faixas de renda | seção 1, `BAIRROS` |
| Custos e repasse (previsão de lucro) | seção 1, `FIXOS`, `REPASSE_MEDICO`, `CUSTO_BASE`, `CUSTO_KM` |
| Pacientes e códigos de cadastro | seção 1, `PACIENTES` |
| Contas de teste | seção 1, `CONTAS` |
| Metas dos indicadores | seção 1, `METAS` |
| Quem vê o quê (LGPD) | seção 8, `telaAcessos` |
| Nova aba | criar a função da tela e adicionar uma linha em `MENU` (seção 9) |
| Novo ícone | adicionar uma linha em `ICONES` (seção 3) e usar `svgIcone('nome')` |

## Premissas e limitações

- Os valores das consultas são **estimativas** do grupo e ainda precisam ser validados com uma clínica real. Para clínico geral particular, as faixas de mercado costumam ficar entre R$ 150 e R$ 400.
- O repasse de 50% ao médico, os custos fixos e o custo de deslocamento da previsão de lucro são **suposições** do grupo.
- A distância em km é informada manualmente. Em uma versão real, ela viria de um serviço de mapas.
- Não há banco de dados, pagamento real, envio de mensagens real nem criptografia. Esses itens estão na lista de próximos passos do projeto.
- O login é apenas uma simulação, sem segurança real.

## Próximos passos

- Banco de dados e login real.
- Pagamento por Pix e cartão por meio de um gateway.
- Integração com WhatsApp Business para lembretes e chatbot.
- Migração das fichas de papel para o prontuário eletrônico.
- Criptografia, política de privacidade e treinamento da equipe em LGPD.
- Validação do modelo com uma clínica e médicos reais.

## Aviso

Projeto desenvolvido para fins educacionais. Os nomes, CPFs, telefones e endereços que aparecem no protótipo são inventados. Qualquer semelhança com pessoas reais é coincidência.