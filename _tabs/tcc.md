---
title: TCC
icon: fas fa-graduation-cap
order: 5
---

# Telemetria de uso do kworkflow com OpenTelemetry

**Aluno:** Octávio Gomes Carneiro\
**Orientador:** David de Barros Tadokoro\
**Coorientador:** Paulo Roberto Miranda Meirelles

Trabalho de Formatura Supervisionado (MAC0499), Bacharelado em Ciência da Computação, IME-USP, 2026.

> Monografia sob revisão até 04/01/2027.
{: .prompt-warning }

## Resumo

O kworkflow (kw), ferramenta para o desenvolvimento do kernel Linux, registra o próprio uso num banco local, e os autores o apresentam como plataforma de pesquisa. Esses registros não saem da máquina do usuário, e o que a pesquisa quer medir vai mudar. Este trabalho projeta e demonstra um mecanismo extensível e opt-in de coleta de dados de uso para ferramentas de linha de comando de vida curta, aplicado ao kw, e decide como os dados saem da máquina, não quais coletar. Um disparador de envio no kw dispara em segundo plano um cliente em Python, que descobre no esquema do banco do kw o que enviar e o manda pelo OpenTelemetry a um Collector só configurado. Um backend próprio guarda atributos que não conhece de antemão e responde a consultas agregadas. O consentimento, a exclusão de campos escolhida pelo usuário, a granularidade de semana no tempo e um identificador aleatório da instalação valem no cliente. Com dados de uso simulados de 30 instalações, o backend guardou exatamente o que os clientes marcaram como enviado, e nada se perdeu com o backend parado. A lista de módulos do `kw build` e do deploy, fonte nova, passou pelo caminho sem código novo fora do kw. O disparador acrescentou a cada comando, em mediana, menos de 5 milissegundos. O trabalho aponta o que falta para o uso real.

**Palavras-chave:** telemetria de uso, OpenTelemetry, kworkflow, kernel Linux, privacidade, extensibilidade.

## Material

- [Monografia (PDF)](/tcc/monografia.pdf)
- **Monografia:** versões mais recentes nas [releases do tcc-public](https://github.com/O-Carneiro/tcc-public/releases) ([repositório](https://github.com/O-Carneiro/tcc-public), com texto, código e validação)
- **Plugin do kw (kw_tele):** [releases](https://github.com/O-Carneiro/kw_telemetry/releases) ([repositório](https://github.com/O-Carneiro/kw_telemetry), com o cliente, o Collector e o backend)
- **Código do projeto:** [meu fork do kworkflow, branch `telemetry`](https://github.com/O-Carneiro/kworkflow/tree/telemetry)
- [Proposta do TCC](/posts/proposta-TCC/)
