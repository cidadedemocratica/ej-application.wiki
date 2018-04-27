# Guia de Uso de Docker do `ejplatform`

## Resumo das mudanças

* O diretório `compose` foi atualizado e substituido para `docker`;
* Todos os `.yml` de configuração do `docker-compose` foram atualizados e movidos para seus respectivos contextos no diretório `docker`;
* `ej-server` agora possui a seguinte herança de imagens Docker:

    1. `ej-server:base`: Possui todas as dependências definidas em `requirements/base.txt` e todos os scripts definidos em `docker/base/script` (ex: `runserver.sh`, `gunicorn.sh`, `test.sh`, `run_celery.sh`, etc) na raíz do docker (`/`);

        1. `ej-server:base-test`: Além dos recursos de `ej-server:base`, possui todas as dependências definidas em `requirements/test.txt`. Essa imagem é utilizada para executar os testes locais e para o ambiente de desenvolvimento;
        1. `ej-server:base-production`: Além dos recursos de `ej-server:base`, possui todas as dependências definidas em `requirements/production.txt`;

            1. `ej-server:develop`: Além dos recursos de `ej-server:base-production`, possui o ambiente de homologação devidamente configurado;

                1. `ej-nginx:develop`: Copia os arquivos estáticos de `ej-server:develop` para seu ambiente nginx.
            1. `ej-server:latest`: Além dos recursos de `ej-server:base-production`, possui o ambiente de produção devidamente configurado;

                1. `ej-nginx:latest`: Copia os arquivos estáticos de `ej-server:latest` para seu ambiente nginx.


## Ambiente Local

### Subir ambiente sem iniciar serviços `django`

```bash
sudo docker-compose -f docker/local/idle.yml up -d
```

### Subir ambiente iniciando todos os serviços

```bash
sudo docker-compose -f docker/local/start.yml up -d
```

## Lidando com Atualizações

### Atualizações nos _Scripts_

1. Confirme o desejo de modificação com o time de desenvolvimento, visto que as atualizações irão perpetuar em todos os ambientes quando estes forem atualizados;
1. Garanta que esteja na última versão da _branch_ `base`:

    ```bash
    git fetch origin
    git checkout base
    git pull origin base
    ```
1. Crie o commit com a mudança no _script_;
1. Opte por testar o(s) _script_(s) atualizando localmente as imagens que este(s) _script_(s) são utilizados. Exemplo: Alterei o _script_ `runserver.sh` e ele utilizado no ambiente local, portanto:

    ```bash
    sudo docker-compose -f docker/base/base.build.yml build
    sudo docker-compose -f docker/base/test.build.yml build
    sudo docker-compose -f docker/local/start.yml up
    ```
1. Dê _push_ na _branch_ `base` com a modificação.

### Atualizações no `requirements/base.txt`

1. Confirme o desejo de modificação com o time de desenvolvimento, visto que as atualizações irão perpetuar em todos os ambientes quando estes forem atualizados;
1. Garanta que esteja na última versão da _branch_ `base`:

    ```bash
    git fetch origin
    git checkout base
    git pull origin base
    ```
1. Crie o commit com a mudança nas dependências;
1. Verifique a instalação da(s) nova(s) dependência(s):

    ```bash
    sudo docker-compose -f docker/base/base.build.yml build
    ```
1. Dê _push_ na _branch_ `base` com a modificação.

### Atualizações no `requirementes/test.txt`

1. Confirme o desejo de modificação com o time de desenvolvimento, visto que as atualizações irão perpetuar em todos os ambientes locais quando estes forem atualizados;
1. Garanta que esteja na última versão da _branch_ `base_test`:

    ```bash
    git fetch origin

    git checkout base
    git pull origin base

    git checkout base_test
    git pull origin base_test

    git merge base
    ```
1. Crie o commit com a mudança nas dependências;
1. Verifique a instalação da(s) nova(s) dependência(s):

    ```bash
    sudo docker-compose -f docker/base/test.build.yml build
    ```
1. Dê _push_ na _branch_ `base_test` com a modificação.

### Atualizações no `requirementes/production.txt`

1. Confirme o desejo de modificação com o time de desenvolvimento, visto que as atualizações irão perpetuar em todos os ambientes de produção/homologação quando estes forem atualizados;
1. Garanta que esteja na última versão da _branch_ `base_production` e sincronizada com a _branch_ `base`:

    ```bash
    git fetch origin

    git checkout base
    git pull origin base

    git checkout base_production
    git pull origin base_production

    git merge base
    ```
1. Crie o commit com a mudança nas dependências;
1. Verifique a instalação da(s) nova(s) dependência(s):

    ```bash
    sudo docker-compose -f docker/base/production.build.yml build
    ```
1. Dê _push_ na _branch_ `base_production` com a modificação.
