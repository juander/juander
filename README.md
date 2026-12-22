<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/nome-escuro.svg">
  <img src="assets/nome-claro.svg" alt="Juan Paes" width="100%">
</picture>

**Engenheiro de software.** PHP e TypeScript, arquitetura, evolução de sistemas legados e sistemas com IA.

[Portfólio](https://juanpaes.pages.dev) | [LinkedIn](https://www.linkedin.com/in/juan-henrique-0588a0325) | [E-mail](mailto:juan.henrique.paes@gmail.com) | [English](README.en.md)

## Processos vêm antes da tecnologia

Antes de escolher uma solução, procuro entender o problema, achar onde o fluxo trava, aprender as regras do negócio e descobrir o que não pode mudar. Melhorar fora do gargalo não muda o resultado, por mais nova que seja a ferramenta.

## Trabalho atual

**Tech Lead em um laboratório de software da UFPE**
- Lidero a concepção e o desenvolvimento de um serviço para uma instituição de ensino do setor público: backend modular em NestJS, frontend em React e plugin Moodle em PHP.
- Projetei a integração entre Moodle e backend com webhooks assinados, processamento idempotente e reconciliação de eventos.
- Defino a arquitetura, os padrões da equipe e a infraestrutura com Docker, Kubernetes e Nginx. As decisões ficam registradas em ADRs.

**Engenheiro back-end em uma empresa de software**
- Migro um monólito em PHP por partes, com Strangler Fig, sem interromper a produção.
- Integrei recursos de IA via APIs de LLMs com o padrão Saga: se o provedor cai, as etapas são compensadas e o sistema continua funcionando.
- Montei um cluster K3s com ingress e monitoramento, e desacoplei módulos críticos em serviços que escalam com HPA.
- Reestruturei diretórios com mais de 1 milhão de arquivos, reduzindo a lentidão da primeira leitura no Ext4 e melhorando os backups com rsync.

## Projetos

| Projeto | O que é |
|---|---|
| [FitCore](https://github.com/juander/user-service) | Gestão de academias em microsserviços com eventos no RabbitMQ. Escrevi os serviços de usuários, treinos, finanças, análise e IA. Acadêmico, em equipe. |
| Votação em [TCP](https://github.com/yLukas077/tcp-vote), [UDP](https://github.com/juander/udp-vote) e [RabbitMQ](https://github.com/yLukas077/rabbit-net) | O mesmo problema em três protocolos, em Go, para comparar o custo de cada escolha. Acadêmico, em dupla. |
| [CInbora Transparecer](https://github.com/juander/cinbora-impactar-transparencia) | API do portal de transparência de ONGs, parceria do CIn-UFPE com a Prefeitura do Recife. Fui desenvolvedor e Product Owner. |
| [Redis Applications](https://github.com/juander/redis-applications) | Ranking, chat e trava em Python, para entender quando o Redis é a resposta certa. |
| [MedicalSoft](https://github.com/juander/medicalsoft) | Gestão de clínicas para desktop em C++ com Qt. Acadêmico, em dupla. |

## IA e agentes

- **Em uso:** um servidor MCP em Python com 32 ferramentas, que me deixa controlar meus gastos conversando com um assistente.
- **Código aberto:** dez [pull requests aceitos no ARTEX](https://github.com/BaaRai/ARTEX/pulls?q=is%3Apr+author%3Ajuander), plataforma de testes de segurança com vários agentes. Contribuo na interface web.
- **No dia a dia:** agentes com papéis separados para pesquisar, implementar e revisar, com aprovação humana antes de qualquer ação externa.
- **Em estudo:** Evals para medir se um agente melhorou de verdade.

## Tecnologias

- **No trabalho:** PHP, TypeScript, NestJS, React, Python, Shell, Oracle, MariaDB, Docker, Kubernetes, Nginx, Linux e OpenStack.
- **Em projetos:** Kotlin com Spring Boot, FastAPI, Laravel, Fastify, Go, C++ com Qt, RabbitMQ, Redis, PostgreSQL, MongoDB, Prometheus e Grafana.

## Formação

Bacharelado em Sistemas de Informação no Centro de Informática da UFPE, desde 2024. Fui monitor de Matemática Discreta.

<img src="github-metrics.svg" alt="Calendário de contribuições do último ano">
