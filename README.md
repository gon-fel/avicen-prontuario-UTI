# AVICEN — Prontuário Eletrônico do Paciente (UTI Adulto)

![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-5-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-10-F69220?style=for-the-badge&logo=pnpm&logoColor=white)

O **AVICEN** é um projeto acadêmico de Prontuário Eletrônico do Paciente (PEP) voltado à **Unidade de Terapia Intensiva (UTI) Adulto**. Nesta etapa, o repositório contém um **protótipo funcional de alta fidelidade**, projetado para integrar a comunicação multidisciplinar à beira-leito, reduzir a fragmentação de dados críticos na passagem de plantão e demonstrar fluxos assistenciais reais.

O projeto também serve como laboratório prático de **Engenharia de Software** ao longo do curso de Análise e Desenvolvimento de Sistemas (FATEC Taquaritinga), evoluindo gradualmente da validação de requisitos e interface até a futura modelagem de dados e arquitetura back-end.

> **Aviso Clínico e Legal:** Este protótipo é exclusivamente acadêmico e demonstrativo. Não é um prontuário eletrônico homologado e **não deve ser utilizado** para assistência real, tomada de decisão clínica ou armazenamento de dados reais de pacientes. Utilize apenas dados fictícios.

---

## Objetivos do Protótipo

- Representar uma visão integrada das informações clínicas e rotinas assistenciais de uma UTI.
- Demonstrar a divisão de responsabilidades e fluxos entre **Médico**, **Enfermeiro** e **Técnico de Enfermagem**.
- Validar organização visual, usabilidade à beira-leito e regras de negócio antes da implementação definitiva.
- Servir como base técnica para discussão, testes de usabilidade e evolução acadêmica.

---

## Funcionalidades Demonstradas

*Nota: Os fluxos e regras exibidos são exemplos para prototipação e não substituem protocolos clínicos validados.*

| Módulo | Fluxo Demonstrado |
| :--- | :--- |
| **Painel da UTI** | Visão geral de ocupação dos leitos, gravidade dos pacientes, prioridades e alertas clínicos. |
| **Pacientes e Prontuário** | Consulta de pacientes internados, histórico do atendimento e registro demonstrativo de sinais vitais. |
| **Admissão e Movimentação** | Cadastro fictício, alocação/transferência entre leitos, sinalização de riscos e alta/encerramento. |
| **Prescrições** | Lançamento demonstrativo de medicamentos com alertas visuais relacionados a alergias. |
| **Aprazamento** | Seleção e homologação demonstrativa de horários para administração medicamentosa. |
| **Checagem de Enfermagem** | Registro de administração ou não administração e marcação de itens da SAE. |
| **Balanço Hídrico** | Lançamento de ganhos e perdas hídricas com cálculo automático de saldos parciais e totais na tela. |
| **Dispositivos Invasivos** | Controle demonstrativo de inserção, tempo de permanência e retirada de dispositivos. |
| **Passagem de Plantão** | Compilação estruturada de sinais, dispositivos e pendências para transição segura do cuidado. |
| **Pendências** | Lista dinâmica de tarefas atribuídas conforme o perfil profissional autenticado. |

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

1. Clone o repositório e acesse a pasta do projeto:
   ```bash
   git clone [https://github.com/gon-fel/avicen-prontuario-UTI.git](https://github.com/gon-fel/avicen-prontuario-UTI.git)
   cd avicen-prontuario-UTI
   