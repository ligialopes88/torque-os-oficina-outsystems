<!-- ATENÇÃO (remover antes de entregar): confirmar quais itens de IA/regras de status/Timer foram de fato construídos no ODC Studio e apagar da seção 3, 6 e 9 o que não existir. -->
# Torque — Gestão inteligente de ordens de serviço para oficinas mecânicas

Aplicação low-code construída em **OutSystems** que substitui o caderno, a planilha e o WhatsApp no dia a dia de uma oficina mecânica. Cada ordem de serviço (OS) é classificada e priorizada por IA no momento em que é aberta, e o gestor acompanha tudo em um painel de indicadores.

> Trabalho da disciplina **Desenvolvimento de Aplicações Web Low Code** — UniFECAF.
> Autora: Lígia Lopes

## 1. Problema

Pequenas oficinas controlam as ordens de serviço em caderno, planilha e conversas de WhatsApp. O resultado: relato do cliente perdido, carro parado sem prazo, orçamento que ninguém cobra e nenhuma visão do que dá lucro. O atendente gasta tempo reescrevendo o que o cliente disse, e o gestor não sabe o que está atrasado.

## 2. Solução

O atendente cadastra o cliente e o veículo e abre a OS com o relato do cliente. A IA lê o relato e devolve:

- tipo de serviço;
- prioridade (problemas de segurança, como freio, sobem para Alta);
- resumo técnico para o mecânico;
- até 3 perguntas de diagnóstico;
- itens prováveis de orçamento, **sem preços** (quem decide o preço é sempre uma pessoa).

A OS segue um fluxo com regras: **Aberta → Diagnóstico → Orçamento → Em execução → Pronta → Entregue** (ou **Cancelada**, com motivo obrigatório).

## 3. Funcionalidades

- Cadastro de clientes e veículos
- Abertura de OS com classificação automática por IA
- Fluxo de status com regras de negócio e histórico automático
- Itens da OS (peças e mão de obra) e valor total
- Alerta por e-mail de diagnóstico atrasado e de orçamento sem resposta (Timer)
- Dois perfis: **Atendente** (suas OS e as sem responsável) e **Gestor** (tudo, painel, reatribuição e descontos)
- Painel com: OS por status, faturamento por tipo de serviço, taxa de aprovação de orçamentos e OS atrasadas
- Registro (LogIA) de toda chamada à IA, para auditoria

## 4. Arquitetura (Canvas OutSystems)

| Camada | Módulo | Responsabilidade |
|---|---|---|
| Interface | `Torque_App` | Telas, formulários, navegação e papéis |
| Core | `Torque_Core` | Entidades, regras de negócio e fluxo de status |
| Core | `Torque_Indicadores` | Consultas agregadas para o painel |
| Foundation | `Torque_IA_Connector` | Integração REST com a API de IA |
| Foundation | `Torque_Notificacoes` | Envio de e-mails |
| Foundation | `Torque_Tema` | Identidade visual e componentes de tela |

As dependências vão sempre de cima para baixo (Interface → Core → Foundation).

### Modelo de dados

`Cliente` 1—N `Veiculo` 1—N `OrdemServico` 1—N (`ItemOS`, `Interacao`, `LogIA`). Entidades estáticas: `Status`, `Prioridade`, `TipoServico`.

## 5. Tecnologias

- OutSystems (Reactive Web App), Server Actions, Timers, Roles, REST
- OutSystems UI
- **Forge:** OutSystems Charts (gráficos de rosca, pizza e barras do painel)
- API de IA (JSON estruturado), chave guardada como segredo na Foundation

## 6. IA e automação

- **IA:** ação `ClassificarOS` envia só o relato e marca/modelo/ano/km. **Nenhum nome, telefone ou placa é enviado.**
- A resposta é validada pelo Core. Se a IA falhar, a OS é salva com prioridade Média e um aviso, e o fluxo não trava.
- **Automação sem IA:** Timer de hora em hora que sinaliza diagnóstico atrasado e orçamento parado.

## 7. Acessibilidade e uso responsável

- Status comunicado por texto e ícone, não só por cor
- Navegação por teclado e componentes do OutSystems UI
- Minimização de dados e revisão humana de toda sugestão da IA
- Permissões validadas no Core, não só na tela

## 8. Prints

<!-- Inserir os prints em /prints e listar aqui -->
- `prints/01-login.png`
- `prints/02-lista-os.png`
- `prints/03-nova-os-ia.png`
- `prints/04-detalhe-os.png`
- `prints/05-painel.png`

## 9. Como testar

1. Acesse o app: https://personal-vedjoygp-dev.outsystems.app/Torque/
2. Na tela de login, use o botão de usuário de exemplo **Log in as Matthew Shelton (Admin)** (não precisa de senha). Os perfis **Atendente** e **Gestor** também estão configurados.
3. Cadastre um cliente e um veículo.
4. Abra uma OS com o relato: *"o carro puxa para a direita ao frear e faz barulho na roda da frente"*.
5. Confira a classificação da IA: prioridade **Alta**, tipo **Freios**, resumo técnico e perguntas.
6. Avance o status até **Orçamento** (exige itens com preço) e depois **Em execução** (exige aprovação do cliente registrada).
7. Entre como **Gestor** e abra o painel de indicadores.

## 10. Vídeo pitch

`<LINK DO VÍDEO — preencher>`
