# Testes de API - ViaCEP

Colecao de testes funcionais para validar comportamentos da API ViaCEP em cenarios positivos e negativos.

## Objetivo

Garantir que consultas de CEP retornem respostas consistentes para:

- entradas validas
- entradas com formato invalido
- entradas inexistentes

## Cenarios cobertos

- ✅ CEP valido e existente: 01001000
- ✅ CEP inexistente com formato correto: 99999999
- ✅ CEP com menos de 8 digitos: 12345
- ✅ CEP com letras: ABCDEFG
- ✅ CEP com hifen: 01001-000

## Estrutura do repositorio

```text
.
├── collections/
│   └── ViaCEP - Functional Tests.postman_collection.json
├── reports/
│   ├── newman-report.html
│   └── newmanReport.png
└── README.md
```

## Pre-requisitos

- Postman (para execucao manual)
- Node.js + Newman (para automacao)

Instalacao do Newman:

```bash
npm install -g newman
```

## Como executar

### Opcao 1: Postman

1. Importe o arquivo collections/ViaCEP - Functional Tests.postman_collection.json.
2. Execute a colecao pelo Collection Runner.

### Opcao 2: Newman (CLI)

No diretorio raiz do projeto, execute:

```bash
newman run "collections/ViaCEP - Functional Tests.postman_collection.json" -r html
```

## Resultado da ultima execucao

Todos os testes passaram e o comportamento esperado da API foi validado.

![Relatorio do Newman](reports/newmanReport.png)

## Tecnologias

- Postman
- Newman
- JavaScript (scripts de teste)

## Escopo do Projeto
Projeto desenvolvido como parte de estudos em Qualidade de Software.