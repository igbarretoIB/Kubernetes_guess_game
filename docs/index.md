
# Guess Game

Bem-vindo à documentação do **Guess Game**, uma aplicação web desenvolvida
como exercício prático de desenvolvimento de software, integração de
tecnologias, conteinerização e orquestração com Kubernetes.

O projeto implementa um jogo de adivinhação de palavras, disponibilizando
uma interface web para criação e resolução de desafios.

## Autor

* **Aluno:** Igor Augusto Campos Barreto
* **Professor:** Fernando Augusto Medeiros Silva
* **Disciplina:** Conteinerização e Orquestração com Kubernetes 
  
## Objetivos do projeto

- Desenvolver uma aplicação web com arquitetura frontend/backend.
- Implementar uma API REST utilizando Python e Flask.
- Construir uma interface interativa utilizando React e TypeScript.
- Implementar mecanismos de persistência de dados.
- Executar a aplicação em Kubernetes com k3d e Helm.
- Aplicar autoscaling ao backend Kubernetes com HPA.
- Aplicar práticas de testes automatizados e documentação técnica.

## Tecnologias utilizadas

| Camada | Tecnologias |
|---|---|
| Backend | Python, Flask |
| Frontend | React, TypeScript |
| API | HTTP, REST, JSON |
| Persistência | PostgreSQL e repositórios |
| Servidor web | Nginx |
| Conteinerização | Imagens de containers utilizadas pelo k3d |
| Orquestração Kubernetes | k3d, k3s, Helm e HPA |
| Testes backend | Pytest |
| Testes frontend | Jest |
| Testes E2E | Cypress |
| Documentação | MkDocs Material |

## Navegação

Utilize o menu lateral para explorar a arquitetura, os componentes,
os testes, os endpoints da API e os procedimentos de execução.
Para instalar a aplicação, comece pelo [guia do usuário](guia_do_usuario.md)
ou pelo [guia Kubernetes](kubernetes/kubernetes.md). O container de
documentação é independente do cluster da aplicação.
