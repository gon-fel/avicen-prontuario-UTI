# AVICEN — Prontuário Eletrônico do Paciente (UTI Adulto)

![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-5-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-10-F69220?style=for-the-badge&logo=pnpm&logoColor=white)

O **AVICEN** é um projeto acadêmico de Prontuário Eletrônico do Paciente (PEP) voltado à **Unidade de Terapia Intensiva (UTI) Adulto**. Nesta etapa, o repositório contém um **protótipo funcional de alta fidelidade**, projetado para integrar a comunicação multidisciplinar à beira-leito, reduzir a fragmentação de dados críticos na passagem de plantão e simular fluxos assistenciais.

O projeto também serve como laboratório prático de **Engenharia de Software** ao longo do curso de Análise e Desenvolvimento de Sistemas (FATEC Taquaritinga), evoluindo gradualmente da validação de requisitos e interface até a futura modelagem de dados e arquitetura back-end.

> **Aviso Clínico e Legal:** Este protótipo é exclusivamente acadêmico e demonstrativo. Não é um prontuário eletrônico homologado e **não deve ser utilizado** para assistência real, tomada de decisão clínica ou armazenamento de dados reais de pacientes. Utilize apenas dados fictícios.

---

## Objetivos do Protótipo

- Representar uma visão integrada das informações clínicas e rotinas assistenciais de uma UTI.
- Demonstrar a divisão de responsabilidades e fluxos entre **Médico**, **Enfermeiro** e **Técnico de Enfermagem**.
- Avaliar a organização visual, a usabilidade e as regras de negócio propostas antes da implementação definitiva.
- Servir como base técnica para discussão, testes de usabilidade e evolução acadêmica.

---

## Funcionalidades Demonstradas

*Nota: Os fluxos e regras exibidos são exemplos para prototipação e não substituem protocolos clínicos validados.*

- **Interface:** temas claro e escuro, ajuste de tamanho de texto e layout adaptável. Há ajustes de responsividade pendentes em algumas telas.
- **Painel da UTI:** ocupação, prioridades e Safety Huddle demonstrativo de pacientes, exames, equipamentos e infraestrutura.
- **Pacientes e prontuário:** busca, filtros e prontuário em abas, com alertas de alergias e comorbidades e registro demonstrativo de sinais vitais.
- **Admissão e movimentação:** admissão a partir de dados fictícios da Recepção ou do NIR, alocação e transferência entre leitos. Na alta, o médico registra a decisão, o enfermeiro organiza o destino e o técnico confirma o transporte; no óbito, o prontuário fica restrito à consulta da evolução de óbito.
- **Prescrições:** médico registra itens de dietas, medicamentos, exames e cuidados especiais; o protótipo verifica correspondências demonstrativas com alergias. A prescrição tem versões locais e histórico de consulta.
- **Aprazamento e checagem:** o enfermeiro define e homologa horários. Após a homologação, os três perfis podem checar ou registrar a não administração na grade; esta exige motivo e justificativa. Itens suspensos e prescrições suspensas ou expiradas ficam bloqueados para checagem.
- **Balanço hídrico:** grade horária de entradas e saídas, totais realizados e previstos e homologação pelo enfermeiro. Valores previstos exigem confirmação para se tornarem realizados.
- **Dispositivos invasivos:** registros demonstrativos de inserção e retirada e consulta de dispositivos ativos ou retirados.
- **Evoluções:** anotações por perfil, filtro de histórico e validação demonstrativa da anamnese pelo enfermeiro.
- **Exames:** tabela de consulta de resultados e laudos, com hemograma e ilustrações fictícias de exames de imagem. O registro de resultados e laudos ainda não está disponível.
- **Passagem de plantão:** revisão por paciente, rascunhos locais e relatório único para impressão ou PDF com dados dos pacientes ativos e anotações manuais. A transmissão e o aceite continuam sendo simulações opcionais.
- **Pendências:** tarefas demonstrativas atribuídas ao perfil e profissional selecionados.

---

## Stack Tecnológica

### Versão Atual (Protótipo Front-end)
- **React 19** + **TypeScript**
- **Vite** (build e servidor de desenvolvimento)
- **Tailwind CSS 4** (estilização e layout responsivo)
- **pnpm** (gerenciamento de pacotes)

### Horizonte Futuro (Planejamento Acadêmico)
Back-end em **Python/Django**, banco de dados relacional **PostgreSQL** e hospedagem em nuvem (**Microsoft Azure**) são tecnologias previstas para estudo e implementação nas próximas fases do curso, ainda não presentes nesta versão.

---

## Como Executar Localmente

### Pré-requisitos
- **Node.js 22**
- **pnpm 10**

*(As versões exatas do ambiente também estão especificadas no arquivo [`.mise.toml`](./.mise.toml)).*

### Instalação e Execução

Clone o repositório e acesse a pasta do projeto:

```bash
git clone https://github.com/gon-fel/avicen-prontuario-UTI.git
cd avicen-prontuario-UTI
```

Na pasta do projeto, execute:

```bash
pnpm install
pnpm dev
```

Abra no navegador o endereço local informado pelo Vite no terminal.

No PowerShell do Windows, caso a execução de scripts esteja bloqueada, use `pnpm.cmd install`, `pnpm.cmd dev` e `pnpm.cmd build`.

Para gerar uma versão de produção e testar a compilação:

```bash
pnpm build
```

### Acesso demonstrativo

Na tela inicial, use uma das contas fictícias abaixo. O perfil é definido pela conta; a validação é apenas demonstrativa e não oferece segurança real.

| Perfil | Usuário | Senha demonstrativa |
| --- | --- | --- |
| Médico | `medico` | `medico123` |
| Enfermeiro | `enfermeiro` | `enfermeiro123` |
| Técnico | `tecnico` | `tecnico123` |

## Persistência e limitações

- Algumas informações, incluindo lançamentos e homologações do balanço hídrico, são guardadas no `localStorage` do navegador. Isso permite demonstrar persistência local, mas não cria um banco de dados institucional nem sincroniza dados entre navegadores ou profissionais. Limpar os dados do site no navegador pode apagar esses registros.
- Outros dados existem somente enquanto a tela ou sessão está aberta, como a resposta clínica aos alertas e a simulação de transmissão e aceite do plantão. O rascunho do plantão pode ser salvo localmente.
- Para exportar a passagem, revise e salve o rascunho de cada paciente ativo durante a visita à tela. A revisão é reiniciada ao sair da tela, mas os rascunhos permanecem no navegador. Medicações em infusão e pendências do relatório são anotações manuais; os dados apresentados devem ser conferidos.
- Não há backend, autenticação real, controle de acesso seguro, assinatura digital certificada, trilha de auditoria inviolável ou integração com dispositivos e sistemas hospitalares.
- Os exemplos de exames e imagens são fictícios e não diagnósticos; o histórico de prescrição não reconstrói os horários de versões anteriores.
- Horários e regras clínicas são demonstrativos e podem depender do relógio e dos dados locais do navegador.
- O protótipo não substitui avaliação de profissionais, validação institucional, requisitos legais ou protocolos assistenciais.

## Estrutura principal

```text
src/
  App.tsx       Telas, fluxos e regras demonstrativas do protótipo
  index.css     Estilos globais e configuração visual
  main.tsx      Inicialização da aplicação React
public/         Arquivos públicos utilizados pela aplicação
```

## Documentação relacionada

- `ATUALIZACOES_PRIORIDADE_2.md` e `ATUALIZACOES_PRIORIDADE_3.md`: registros de alterações e limitações dos fluxos demonstrativos.
- `AGENTS.md`, quando disponível localmente: instruções de desenvolvimento e estrutura do projeto.

## Próximas etapas

As próximas etapas serão definidas pela equipe conforme a avaliação acadêmica e o avanço do curso. Entre os temas previstos para estudo e evolução estão aprofundar requisitos e modelagem, desenvolver componentes do sistema, persistência em banco de dados, segurança e implantação. Também estão previstos testes no protótipo e o registro dos problemas encontrados para consulta na implementação futura. As tecnologias e a arquitetura definitivas ainda precisam ser avaliadas e não são uma promessa de implementação ou prazo.

## Contexto acadêmico

Projeto Integrador do curso Superior de Tecnologia em Análise e Desenvolvimento de Sistemas da FATEC Taquaritinga. O AVICEN busca conectar a análise de um problema realista de software com o aprendizado progressivo de Engenharia de Software e das demais disciplinas do curso.
