<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="src/assets/marca/logo-enactus-brasil-footer.svg" />
  <img src="src/assets/marca/logo-enactus-brasil.svg" alt="Logo Enactus Brasil" width="220" />
</picture>

# SocialTech

Página educativa sobre descarte correto de resíduos orgânicos, acessada pelo QR Code da lixeira de compostagem da UCB.

[![CI](https://github.com/Blima-P/SocialTech/actions/workflows/ci.yml/badge.svg)](https://github.com/Blima-P/SocialTech/actions/workflows/ci.yml)
[![Deploy](https://github.com/Blima-P/SocialTech/actions/workflows/deploy-pages.yml/badge.svg)](https://github.com/Blima-P/SocialTech/actions/workflows/deploy-pages.yml)

**[Acessar o site](https://blima-p.github.io/SocialTech/)** · [Estudo de caso](https://blima-p.github.io/Portfolio/projetos/socialtech.html)

Gostou do projeto? Deixe uma ⭐ aqui no repositório.

</div>

## Sobre

Projeto de extensão da Universidade Católica de Brasília (Campus Taguatinga) em parceria com o Enactus UCB, na UC _Extensão - Cooperação: Humanismo Solidário, Redes e Comunidades_ (2026/2).

O descarte inadequado de resíduos orgânicos contamina materiais recicláveis e contribui para a superlotação dos aterros do Distrito Federal. A ideia é simples: quem está na frente da lixeira escaneia o QR Code e descobre, pelo celular, o que pode e o que não pode ser descartado ali.

A página reúne:

- ciclo do resíduo: coletor → compostagem → Horto Botânico → Laboratório de Tecnologia de Alimentos → Gastronomia e Nutrição;
- guia "Pode / Não pode";
- local atual da lixeira, que faz rodízio pelo campus;
- formulário de avaliação do projeto.

ODS trabalhados: 12 (principal), 11, 13 e 17.

## Em números

Contagem de 01/12/2026, conferível nas abas do repositório:

- **131 pull requests** mergeados;
- **94 issues** fechadas;
- **9 decisões de arquitetura** registradas ([ADRs](docs/arquitetura.md#11-decisões-de-arquitetura-adr));
- **5 suítes de teste no navegador** (Playwright): acessibilidade, elementos obrigatórios, fluxos críticos, página 404 e segurança;
- CI com formatação, lint, tipos, build, verificação de links e revisão de dependências.

O processo e as decisões estão contados no [estudo de caso do portfólio](https://blima-p.github.io/Portfolio/projetos/socialtech.html).

## Tecnologias

[Astro](https://astro.build) e TypeScript, gerando um site estático publicado no GitHub Pages. O conteúdo fica em arquivos JSON e Markdown e pode ser editado sem programar pelo [Pages CMS](https://pagescms.org) ([guia de edição](docs/guia-edicao-conteudo.md)).

## Rodando localmente

Requer Node.js 22.22 ou superior. A versão exata usada no CI está no arquivo
`.nvmrc`; com o nvm instalado, execute `nvm use`.

```bash
npm ci
npm run dev      # http://localhost:4321/SocialTech/
npm run verify   # formatação, lint, tipos, build, verificação do site e testes do verificador/painel
npm run test:e2e # testes no navegador (o CI também roda links e revisão de dependências)
```

O verificador exige `dist/404.html` e confere as âncoras internas na página de
destino, inclusive os atalhos da 404 para a página inicial. Também exige que cada
nome de `src/content/guia.json` apareça no HTML inicial, citando os itens ausentes.
Para testar só essas regras, rode `npm run test:verificador` (testes nativos do
Node, sem pacote novo).

## Documentação

- [Especificação e plano do MVP](docs/sdd/): o projeto segue Spec-Driven Development
- [CONTRIBUTING.md](CONTRIBUTING.md): branches, commits e PRs
- [AGENTS.md](AGENTS.md): regras para agentes de IA
- [SECURITY.md](SECURITY.md): política e relato privado de vulnerabilidades
- [Tarefas em aberto](https://github.com/Blima-P/SocialTech/issues)

## Equipe

| Estudante                                                     | Curso                   |
| ------------------------------------------------------------- | ----------------------- |
| [Pedro Braga de Lima](https://github.com/Blima-P) (mantenedor) | Engenharia de Software  |
| [Alberth Durães Cavalcanti](https://github.com/alber-th) (mantenedor) | Engenharia de Software |
| [Nicole Reinaldo de Carvalho](https://github.com/nicole21carvalho) | Engenharia de Software |
| [Luiz Fernando Gomes de Almeida](https://github.com/LuizDev1) | Engenharia de Software  |
| Lívia Fernandes Ribeiro Bezerra                               | Engenharia de Software  |
| Lucas de Souza Martins Araújo                                 | Engenharia de Software  |
| Maria Clara Ferreira dos Santos                               | Engenharia de Software  |
| Maria Clara Paiva Oliveira Camelo                             | Engenharia de Software |
| Wemerson Conceição Silva                                      | Engenharia de Software  |
| Marcos Gabriel de Albuquerque da Silva                        | Ciência da Computação   |

As contribuições de código registradas no GitHub estão no [histórico de contribuições](https://github.com/Blima-P/SocialTech/graphs/contributors).

Coordenador: Prof. Marcus Vinicius Vasconcelos Cerqueira · Professora da UC: Profa. Juliana Olinda Martins Pequeno

## Licença

O código-fonte está disponível sob a [licença MIT](LICENSE). Logos, fotografias, cartazes, QR Codes e demais materiais de identidade visual não são relicenciados pela MIT e permanecem sujeitos aos direitos de seus respectivos titulares.
