# Olá, eu sou o Maicon 👋

Engenheiro de software em Guararapes, SP. Crio produtos web e mobile de ponta a ponta, da API ao aplicativo, quase sempre com **TypeScript, Node.js, React e React Native**.

Desenvolvo SaaS e aplicativos e sou o criador da [MWPSoftware](https://mwps.com.br).

Também ajudo na concepção dos produtos, atuando como **arquiteto geral da solução, em produto e tecnologia**.

[Site](https://mwps.com.br) · [LinkedIn](https://www.linkedin.com/in/maicon-w-passos-044a91156/)

## Produtos no ar

O código destes é privado, mas dá para usar todos.

| Produto | O que faz | Feito com |
| --- | --- | --- |
| [**Melhor Horário**](https://melhorhorario.com) | Agendamento online para negócios, com gestão da equipe e lembretes por push e WhatsApp | Node.js, Express, PostgreSQL, React, React Native |
| [**meucarro.app**](https://meucarro.app) | Controle de gastos e upgrades do carro, com valor estimado a partir da FIPE e anúncio de venda | Astro, React, React Native, Prisma, Three.js |
| [**Gabis**](https://gabis.app) | Acompanhamento de séries, com sugestões do que assistir por IA | Astro, React, React Native, MongoDB, Redis |
| [**Security Pass**](https://securitypass.com.br) | Cofre de senhas com 2FA e extensão para o Chrome | Astro, React, Prisma, MongoDB |
| [**Infradesk**](https://infradesk.app) | App de service desk, desenvolvido em equipe: chamados com kanban, aprovação de despesas, gestão de ativos e chat interno | React Native, Expo, TypeScript |

Apps para baixar:

- **Melhor Horário:** [Android](https://play.google.com/store/apps/details?id=app.melhorhorario.com) · [iOS](https://apps.apple.com/br/app/melhor-hor%C3%A1rio/id6808065094)
- **Melhor Horário Business:** [Android](https://play.google.com/store/apps/details?id=business.melhorhorario.com) · [iOS](https://apps.apple.com/br/app/melhor-hor%C3%A1rio-business/id6828490204)
- **Infradesk:** [Android](https://play.google.com/store/apps/details?id=app.infradesk) · [iOS](https://apps.apple.com/br/app/infradesk/id1516108747)

## Código aberto para ler

### [Catálogo de produtos](https://github.com/MaiconWPassos/catalogo)

Um sistema pequeno, levado até o cluster, para estudar cache-aside com Redis e PostgreSQL. Comece pelo repositório `catalogo`, que explica o desenho e as decisões.

- [**catalogo-api**](https://github.com/MaiconWPassos/catalogo-api): Express e TypeScript, com o domínio isolado de framework e banco. Os testes falham se a cobertura cair abaixo de 100%.
- [**catalogo-web**](https://github.com/MaiconWPassos/catalogo-web): Astro com SSR e React. A tela mostra se a resposta veio do Redis ou do Postgres.
- [**catalogo-infra-k8s**](https://github.com/MaiconWPassos/catalogo-infra-k8s): Kubernetes, Envoy Gateway e deploy por GitOps com Argo CD.

### [Maicar](https://github.com/MaiconWPassos/maicar)

Protótipo de um serviço para guardar documentos sensíveis sem deixar nenhum arquivo público, feito para um desafio técnico de arquitetura com uma empresa fictícia. API em Laravel, worker em Python e React, com links que expiram, antivírus, marca d'água e auditoria de acessos. O README explica as decisões e o caminho até a produção.

### [Pulse FX](https://github.com/MaiconWPassos/pulse-fx)

Terminal de câmbio e indicadores econômicos com dados do Banco Central e do FRED. NestJS, Astro, React e PostgreSQL, com observabilidade em Grafana, Prometheus e OpenTelemetry.

### [Emissão simulada de NF-e](https://github.com/MaiconWPassos/test-winover-nfe)

Desafio técnico: API em NestJS com fila assíncrona, validação de XML por XSD e um mock da SEFAZ.

### [video-motion-kit](https://github.com/MaiconWPassos/video-motion-kit)

Instalador que reúne 19 skills de agentes de IA para produção de vídeo e motion graphics, vindas de projetos abertos e de uma adaptação própria.

## Com o que trabalho

| Área | Ferramentas |
| --- | --- |
| **Stack principal** | **TypeScript**, no backend, na web e no mobile |
| **Backend** | Node.js, NestJS, Express, Prisma, Python, PHP com Laravel e Lumen |
| **Web** | React, Astro, Tailwind CSS, TanStack Query, Zustand |
| **Mobile** | React Native, Expo, NativeWind |
| **IA** | Python, LLMs, RAG com LangChain, fine-tuning, tool calling, agentes de IA |
| **Dados** | PostgreSQL, MySQL, Oracle, SQL Server, MongoDB, Redis, bancos vetoriais para IA |
| **Infra** | Docker, Kubernetes, Argo CD, GitHub Actions |
| **Qualidade** | Jest, Vitest, Testing Library, Cypress, Playwright |
| **Observabilidade** | Sentry, OpenTelemetry, Grafana |
