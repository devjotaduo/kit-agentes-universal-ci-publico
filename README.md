# Executor privado dos testes do Kit

Este repositório guarda só o workflow que roda `node --test` (Linux e Windows) e o `ai-rulez` do Kit Universal de agentes no GitHub Actions. Não é a fonte do projeto e não recebe contribuições.

O workflow `ci` é disparado à mão com o commit a testar. Ele baixa o código do repositório do kit com um token de curta duração do GitHub App `kit-agentes-ci` e publica o resultado naquele commit como o check run `ci-publico`.

## Por que este repositório é privado

O espelho público `devjotaduo/kit-agentes-universal-ci` publica, a cada disparo, um artefato com o código do repositório privado do Kit. Aqui o artefato nasce privado: o check sai igual, no mesmo pull request e com o mesmo nome.

## O que precisa estar configurado

- O App `kit-agentes-ci` instalado neste repositório, com acesso ao repositório de origem.
- O segredo `KIT_CI_PRIVATE_KEY`, com a chave privada do App.
