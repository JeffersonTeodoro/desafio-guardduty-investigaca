# 🛡️ Investigação de Segurança com Amazon GuardDuty

## Do Alerta à Resposta — Engenharia de Prompt e Inteligência Artificial

Este projeto foi desenvolvido como parte do Desafio Criativo da DIO, com o objetivo de construir um prompt capaz de transformar alertas do Amazon GuardDuty em investigações organizadas, com hipóteses, evidências e recomendações de resposta.

## 🎯 Objetivo

Desenvolver um prompt estruturado para auxiliar na análise de possíveis incidentes de segurança em ambientes AWS, utilizando Inteligência Artificial para organizar informações e apoiar decisões técnicas.

## ☁️ Tecnologias e conceitos

- Amazon Web Services (AWS)
- Amazon GuardDuty
- AWS CloudTrail
- Amazon EC2
- Amazon VPC
- VPC Flow Logs
- Engenharia de Prompt
- Inteligência Artificial
- Cybersecurity
- Incident Response

## 🔍 Cenário investigado

**Achado:** UnauthorizedAccess:EC2/SSHBruteForce

O cenário aborda tentativas repetidas de autenticação SSH direcionadas a uma instância EC2, que podem indicar uma tentativa de acesso não autorizado.

## 🧠 Metodologia

O prompt foi construído em três etapas:

1. Identificação do achado e definição do público-alvo.
2. Contextualização do ambiente, formato da resposta e regras de confiabilidade.
3. Consolidação do prompt, execução de testes e refinamento.

## 🧪 Testes planejados

- Teste 01: Investigação de SSH Brute Force.
- Teste 02: Verificação de informações desconhecidas.
- Teste 03: Análise de uso de credencial root durante migração planejada.

Os resultados serão documentados individualmente na pasta `testes`.

## 🛡️ Resultado esperado

Produzir uma investigação que diferencie fatos de hipóteses, indique evidências a consultar, avalie riscos e apresente recomendações justificadas de resposta a incidentes.

## ⚠️ Observação

O cenário inicial é hipotético e utilizado exclusivamente para fins educacionais. Nenhuma consulta ou alteração real em infraestrutura AWS é afirmada neste projeto.

## 👨‍💻 Autor

Jefferson França Teodoro

GitHub: https://github.com/JeffersonTeodoro

---

Projeto educacional desenvolvido para o Desafio Criativo da DIO.
