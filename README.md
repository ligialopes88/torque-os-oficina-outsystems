# Torque — Gestão de ordens de serviço para oficinas mecânicas

Aplicação low-code construída na plataforma **OutSystems Developer Cloud (ODC)** para substituir caderno, planilha e WhatsApp no controle de ordens de serviço (OS) de uma oficina mecânica.

> Trabalho da disciplina **Desenvolvimento de Aplicações Web Low Code** — UniFECAF.
> Autora: Lígia Lopes

**App publicado (demo):** https://personal-ccezjknn-dev.outsystems.app/Torque/
**Vídeo pitch:** https://youtu.be/qKqi3OYl6jQ

## 1. Problema

Pequenas oficinas costumam controlar as ordens de serviço em caderno, planilha e conversas de WhatsApp. O resultado: o relato do cliente se perde, o carro fica parado sem prazo definido e o dono não enxerga o que está aberto, em execução ou já entregue, nem quanto cada tipo de serviço rende.

## 2. Solução

O Torque centraliza clientes, veículos e ordens de serviço em um só lugar. O atendente cadastra o cliente e o veículo e abre a OS com o relato do problema, o tipo de serviço, a prioridade, o responsável e o prazo de entrega. O gestor acompanha tudo em um painel com indicadores e gráficos.

## 3. Funcionalidades (o que o app faz hoje)

- Cadastro de **clientes** e **veículos** (placa, cliente vinculado).
- **Ordens de serviço**: abertura e edição com veículo, tipo de serviço, descrição do problema, prioridade, status, responsável, data de abertura, previsão de entrega e valor final.
- **Lista de OS** com busca e filtros por tipo de serviço, prioridade e status, e ordenação por coluna.
- **Fluxo de status** da OS (Aberta, Em execução, Pronta, Entregue, entre outros).
- **Painel (Dashboard)** com indicadores: OS abertas, OS em execução, receita entregue, chamadas de IA e falhas de e-mail; e gráficos de OS por status, por prioridade e por tipo de serviço.
- **Registro de chamadas de IA** (tela *Ai Logs* e entidade própria), para auditoria.
- **Papéis de acesso**: Administrador, Atendente e Gerente.
- Dados de exemplo já carregados (clientes, veículos e ordens de serviço) para testar sem cadastrar nada.

## 4. IA e automação

**Estado atual (transparência):** a estrutura para IA está pronta, mas a chamada a um modelo de IA ainda **não está conectada**.

- Já existem na OS os campos **Resumo técnico**, **Perguntas de diagnóstico** e **Itens prováveis**, pensados para receber a sugestão da IA a partir do relato do cliente.
- Já existem a entidade e a tela de **registro de chamadas de IA** e o indicador "Chamadas de IA" no painel.
- Hoje esses campos são preenchidos manualmente. Nenhuma sugestão automática é gerada ao salvar a OS.

**Evolução planejada:** ao salvar uma OS, enviar só o relato e os dados do veículo (sem nome, telefone ou placa) para uma API de IA via REST, receber tipo de serviço, prioridade, resumo técnico, até 3 perguntas de diagnóstico e itens prováveis de orçamento (sem preço), e gravar cada chamada no registro de IA. Toda sugestão passa por revisão humana. Se a IA falhar, a OS é salva normalmente.

## 5. Arquitetura

Aplicação **Reactive Web** gerada e publicada no ODC, em uma aplicação única:

| Camada | Conteúdo |
|---|---|
| Interface | Telas: Dashboard, Customers, Vehicles, Service Orders (lista e formulário), Ai Logs |
| Dados | Entidades: Cliente, Veículo, Ordem de Serviço, Item da OS, Registro de IA |
| Acesso | Papéis: Administrador, Atendente, Gerente |

**Evolução proposta (Canvas em camadas):** separar em módulos de interface, núcleo de regras (fluxo de status e indicadores) e fundação (integração de IA e notificações), com dependências sempre de cima para baixo.

## 6. Tecnologias

- OutSystems Developer Cloud (Reactive Web App, entidades, papéis, telas)
- OutSystems UI
- **Forge:** OutSystems Charts (gráficos do painel)
- Geração inicial com o **Mentor**, a ferramenta de IA do OutSystems, e ajustes no ODC

## 7. Prints

| Tela | Arquivo |
|---|---|
| Visão do app no ODC (telas, dados e papéis) | `prints/01-mentor-visao-do-app.png` |
| Lista de ordens de serviço | `prints/02-lista-os.png` |
| Nova ordem de serviço (formulário) | `prints/03-nova-os.png` e `prints/04-nova-os-final-do-form.png` |
| Painel com indicadores e gráficos | `prints/05-painel.png` |

## 8. Como testar

O app publicado exige login do OutSystems, e não foi possível criar um usuário de teste a tempo da entrega. Por isso a demonstração completa está no **vídeo pitch** e nos **prints** da pasta `prints/`.

Fluxo mostrado no vídeo:

1. **Dashboard:** indicadores e gráficos.
2. **Service Orders:** busca, filtros e **Add Service Order** para criar uma OS.
3. **Customers** e **Vehicles:** cadastro e edição.
4. **Ai Logs:** registro de chamadas de IA.

## Limitações conhecidas

- A **IA não está conectada**: os campos de resumo técnico, perguntas de diagnóstico e itens prováveis existem, mas não são preenchidos automaticamente (ver seção 4).
- O acesso ao app publicado depende de login do OutSystems e não há usuário de teste para avaliação externa.
- Se a previsão de entrega ficar em branco, o app grava a data "1 Jan 1900" (defeito de validação ainda não corrigido).
- A arquitetura em módulos separados (seção 5) é uma proposta de evolução, não o estado atual.

## 9. Acessibilidade e uso responsável

- Status comunicado por texto e cor, com navegação por teclado dos componentes do OutSystems UI.
- Minimização de dados no uso futuro de IA e revisão humana de toda sugestão.
