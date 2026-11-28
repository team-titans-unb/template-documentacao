# Template de Documentação

<div align="center">
  <img src="docs/assets/titans.png" alt="Capa" width="50%">
</div>

---

## Sobre

Repositório template para a documentação dos projetos da Equipe Titans. Ele já vem com o MkDocs Material nas cores da Titans, as páginas no padrão da equipe (Home, projeto, estudos e ferramentas), fórmulas, diagramas, o quadro Kanban do GitHub Projects na Home e o deploy automático para o GitHub Pages.

## Primeiros passos

1. Na página deste repositório no GitHub, clique em **Use this template → Create a new repository**. Use o padrão de nome da equipe, `p_<projeto>` (ex.: `p_rover`, `p_vsss`).
2. No `mkdocs.yml`, troque todos os campos marcados com `TROCAR`: `site_name`, `site_url`, `repo_url`, `repo_name`, `site_description`, o nome da aba **Projeto** e o número do Kanban (`extra.kanban.project`).
3. Renomeie a pasta `docs/pages/projeto/` para o nome do robô ou da versão (ex.: `docs/pages/bioV2/`) e atualize os caminhos no `nav`.
4. Preencha os campos marcados em vermelho (`<mark>[...]</mark>`) nas páginas, começando pela Home (`docs/index.md`).
5. Configure o Kanban (veja abaixo) ou, se o projeto não tiver um, apague o bloco `extra.kanban` do `mkdocs.yml` e o marcador `<!-- kanban -->` da Home.
6. Em **Settings → Pages**, escolha **Deploy from a branch** com a branch `gh-pages`. Ela é criada pelo primeiro deploy do GitHub Actions.
7. Atualize este README com a descrição do projeto.

## Rodando localmente

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

O site abre em <http://127.0.0.1:8000>. No macOS, o comando `pip` só existe dentro do ambiente virtual. Fora dele, use `pip3`.

## Quadro Kanban na Home

O hook [`hooks/kanban.py`](hooks/kanban.py) busca o quadro do GitHub Projects durante o build e coloca no lugar do marcador `<!-- kanban -->`. O projeto é escolhido no `mkdocs.yml`:

```yaml
extra:
  kanban:
    org: team-titans-unb
    project: 17   # número da URL github.com/orgs/team-titans-unb/projects/17
```

- **Localmente:** usa o `gh` logado (`gh auth login`) ou a variável `KANBAN_TOKEN`. Sem token, aparece só um link para o quadro.
- **No GitHub Actions:** precisa do secret `KANBAN_TOKEN` no repositório (*Settings → Secrets and variables → Actions*), com um token *classic* com o escopo `read:project` (ou um *fine-grained* da organização com **Projects: Read**). O `GITHUB_TOKEN` padrão do Actions não tem acesso a Projects da organização.
- O site é regerado a cada 3 horas (e pode ser disparado à mão em *Actions → Run workflow*), então o quadro tem até 3 horas de atraso.
- Se o quadro não puder ser carregado, a página mostra um aviso e o site é publicado normalmente.

## Estrutura

| Caminho | Conteúdo |
| :--- | :--- |
| `docs/index.md` | Home: sobre, projetos atuais, estudos, Kanban e integrantes |
| `docs/pages/projeto/` | Páginas do robô: visão geral, mecânica, eletrônica, controle e software |
| `docs/pages/estudos/` | Aba de estudos e o modelo para novos estudos |
| `docs/ferramentas.md` | Ferramentas usadas e a justificativa de cada uma |
| `docs/overrides/` | Estilos da Titans (cores, tabelas e Kanban) |
| `hooks/kanban.py` | Busca o quadro do GitHub Projects no build |
| `.github/workflows/deploy.yml` | Deploy automático para o GitHub Pages |

## Como contribuir

O padrão de branches, commits, issues e pull requests está no [Guia de Contribuição](CONTRIBUTING.md).

## Licença

Este projeto é distribuído sob a licença [GNU GPL v3](LICENSE).

---

## Histórico de Versões

| Versão | Descrição | Autor(es) | Data de Produção | Revisor(es) |
| :----: | --------- | --------- | :--------------: | :--------------: |
| `1.0` | Criação do template de documentação a partir do padrão do repositório do rover | [Luiz](https://github.com/luizfaria1989) | 22/11/2026 | — |
