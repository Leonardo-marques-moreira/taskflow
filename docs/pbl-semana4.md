# Situação-problema: ShopRápido

## 1. Diagnóstico

| Problemas de ambiente | Problemas de deploy |
|---|---|
| A biblioteca no servidor tinha versão diferente da usada pelo desenvolvedor ("na minha máquina funciona") | O deploy para a aplicação e deixa o site fora do ar por cerca de 15 minutos |
| As dependências não eram fixadas nem empacotadas junto com o código | Existe um único servidor, sem outra cópia para receber o tráfego durante a troca |
| Os pacotes eram atualizados à mão no servidor, então o ambiente de produção não era reproduzível | Não havia rollback rápido: a versão antiga foi reinstalada manualmente em cerca de 2 horas |
| Ninguém conseguia comparar o ambiente de produção com o de desenvolvimento | A publicação foi feita na véspera da Black Friday, sem testar a versão num ambiente igual ao de produção |

## 2. Estratégia escolhida

**Rolling update.**

**Justificativa (indisponibilidade, usuários afetados e custo):**
- **Indisponibilidade:** nenhuma. Com `maxUnavailable: 0`, o Kubernetes só derruba um Pod antigo depois que o novo está pronto (readinessProbe), então o site não sai do ar como nos 15 minutos de hoje.
- **Usuários afetados:** a versão nova entra aos poucos, e o Pod com defeito não recebe tráfego enquanto não ficar pronto. Se a versão estiver quebrada, os usuários continuam sendo atendidos pelos Pods antigos.
- **Custo:** baixo. Precisa de poucos Pods extras durante a troca (`maxSurge: 1`). O blue-green exigiria dois ambientes completos ao mesmo tempo, e o canary exigiria controle de tráfego por porcentagem, o que é mais complexo para uma loja pequena.

O problema de ambiente se resolve com a imagem Docker: o código e as bibliotecas vão juntos, na mesma versão, do computador do desenvolvedor até a produção.

## 3. Rollback em menos de 1 minuto

Cada versão é uma imagem com tag fixa (v0.4, por exemplo), e o Deployment guarda o histórico de revisões. Se a versão nova der problema, basta rodar:

```bash
kubectl rollout undo deployment/taskflow
```

O Kubernetes volta para a revisão anterior em segundos, usando uma imagem que já está pronta, sem reinstalar nada. Como os Pods antigos continuam atendendo durante o rolling update, na prática o usuário nem percebe o problema.

## 4. Simulação

![Rolling update e rollback](img/k8s-rollback.png)

*Rolling update e rollback.* No laboratório, a imagem foi trocada para uma tag inexistente (`v9.9`). O Pod novo ficou em `ErrImagePull` enquanto os 3 Pods antigos continuaram `Running`. Depois, o `kubectl rollout undo` restaurou a versão anterior e o `rollout status` confirmou que terminou com sucesso.