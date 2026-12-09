# Executor dos testes do Kit

Este repositório guarda só o workflow que roda `node --test` (Linux e Windows) e o `ai-rulez` do Kit Universal de agentes no GitHub Actions. Não é a fonte do projeto e não recebe contribuições.

O workflow `ci` é disparado à mão com o commit a testar. Ele baixa o código do repositório do kit com um token de curta duração do GitHub App `kit-agentes-ci` e publica o resultado naquele commit como o check run `ci-publico`.

O token do App vem da instalação em `jotaduo2-eng/kit-agentes-universal`: este repositório é só o executor. O único segredo que ele precisa é `KIT_CI_PRIVATE_KEY`, com a chave privada do App.

## Por que este repositório é público

Os runners do GitHub são gratuitos em repositório público; num repositório privado eles consomem minutos pagos da conta, e a conta ficou sem minutos em 09/12/2026. Em troca, o artefato com o código testado fica visível aqui enquanto o CI roda — e o job que fecha o check o apaga no fim do run, então ele não sobrevive à execução. A chave do App continua isolada no Environment `ci`, e os jobs que executam o código testado não recebem segredo nenhum.

## Como dispara

```bash
gh workflow run ci --repo devjotaduo/kit-agentes-universal-ci-publico --ref main -f sha=<40 caracteres hexadecimais>
```
