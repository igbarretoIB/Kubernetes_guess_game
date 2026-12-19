# O problema e a proposta do exercício

## Reimplementação em Kubernetes

A aplicação é reimplementada em Kubernetes com k3d.
O acesso deve ser pela porta do frontend, podendo usar port-forward, NodePort,
Ingress ou Gateway API; este projeto usa **port-forward**, sem Ingress.
O backend deve ter HPA e as imagens do aluno devem estar no Docker Hub sem
exigir reconstrução pelo avaliador. O chart Helm é um diferencial opcional.
Os arquivos de implantação ficam em `k8s/`, e a documentação deve explicar
os componentes e permitir reproduzir a instalação pelo README. O enunciado
estabelece nota máxima de 70% se o sistema não funcionar seguindo o README
sem correções.

O k3d pode ser instalado na própria máquina ou utilizado na máquina do curso.
Consulte o [guia Kubernetes](../kubernetes/kubernetes.md) e as
[evidências de construção e testes](../kubernetes/construcao-testes.md).
Confirme o acesso às imagens públicas e reproduza a instalação a partir do
README antes da entrega.