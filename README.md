# BASE DEV

**Da ideia ao sistema real.**

BASE DEV e uma pipeline estrategica para equipes pequenas transformarem ideias em sistemas prontos para desenvolvimento. A ferramenta guia o projeto por etapas de pensamento de produto, validacao critica, planejamento e geracao de estrutura final.

## Proposito

Antes de programar, a equipe precisa entender o problema, validar a ideia e organizar a execucao. O BASE DEV existe para transformar uma conversa inicial em um plano claro, compartilhado e acionavel.

Fluxo principal:

```text
IDEIA
-> EXPANSAO DA VISAO
-> VALIDACAO CRITICA
-> PLANEJAMENTO
-> ESTRUTURA FINAL
-> DESENVOLVIMENTO
```

## Funcionalidades

- Login simples por perfil com `localStorage`
- Perfis internos: Visionario, Critico e Estrategista
- Pipeline visual com progresso por etapa
- Registro rapido da ideia inicial
- Expansao criativa da visao do produto
- Checklist e alertas de validacao critica
- Planejamento estrategico com MVP, stack, roadmap e tarefas
- Separacao de tarefas em Fazer Agora, Fazer Depois e Futuro
- Geracao automatica da estrutura final do projeto
- Copia, exportacao e geracao de documento em texto
- Persistencia local dos dados no navegador
- Interface responsiva em tema escuro

## Perfis de Teste

| Perfil | Usuario | Senha |
| --- | --- | --- |
| Visionario | `teste1` | `123456` |
| Critico | `teste2` | `123456` |
| Estrategista | `teste3` | `123456` |

## Etapas da Pipeline

1. **Ideia Inicial**: define nome, problema, tipo do sistema, usuario e objetivo.
2. **Visionario**: amplia possibilidades, diferenciais, futuro e monetizacao.
3. **Critico**: valida riscos, complexidade, escopo e experiencia do usuario.
4. **Estrategista**: organiza MVP, modulos, stack, roadmap e tarefas.
5. **Estrutura Final**: consolida tudo em um documento pronto para desenvolvimento.
6. **Desenvolvimento**: orienta os primeiros passos tecnicos.

## Tecnologias

- HTML5
- CSS3
- JavaScript puro
- localStorage

Esta primeira versao nao usa backend, banco de dados, framework ou dependencias externas.

## Como Executar

Abra o arquivo abaixo diretamente no navegador:

```text
index.html
```

Tambem funciona abrindo diretamente:

```text
templates/index.html
```

## Versao Web Para Compartilhar

O projeto esta pronto para hospedagem estatica. Depois de enviar para o GitHub e ativar o GitHub Pages, o link publico esperado sera:

```text
https://souzatech809.github.io/base-dev/
```

Esse link pode ser enviado para qualquer pessoa abrir no navegador, sem instalar nada e sem usar localhost.

Como publicar pelo GitHub Pages:

1. Envie este projeto para o repositorio `Souzatech809/base-dev`.
2. No GitHub, abra `Settings` -> `Pages`.
3. Em `Build and deployment`, selecione `GitHub Actions`.
4. Faca um push para `main` ou `master`.
5. Aguarde a Action `Deploy static site to GitHub Pages` terminar.

O app continua funcionando offline depois que a pagina carregar no navegador enquanto os arquivos estiverem em cache, e os dados ficam salvos no navegador da propria pessoa via `localStorage`.

Para abrir como aplicativo desktop no Windows:

```bash
npm install
npm run desktop
```

Para gerar os executaveis do Windows:

```bash
npm run build:desktop
```

Os arquivos finais ficam na pasta `dist/`:

- `BASE DEV Setup 1.0.0.exe`: instalador do Windows.
- `BASE DEV 1.0.0.exe`: versao portatil, abre direto sem instalacao.

Depois de gerados, esses arquivos podem ser enviados para outra pessoa por pendrive, Google Drive, WhatsApp, email ou qualquer outro meio. O app funciona offline e os dados continuam salvos localmente no computador pelo `localStorage` do Electron.

## Repositorio

Remote esperado:

```text
https://github.com/Souzatech809/base-dev.git
```

## Status

Primeira versao funcional e padronizada como **BASE DEV**.
