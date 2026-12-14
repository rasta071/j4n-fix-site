# J4N Fix — Site institucional e página de planos

Projeto em React + Vite, com layout responsivo em tema dark glass e acentos verdes. Os checkouts Essential, Performance e Ultimate apontam para os links Kiwify configurados em `src/config/siteConfig.js`.

## Requisitos

- Node.js 20.19+ ou 22.12+ (recomendado Node 22)
- npm

## Rodar localmente

```bash
npm install
npm run dev
```

## Validar e gerar a versão de produção

```bash
npm run build
npm run preview
```

O build final é gerado em `dist/`.

## Configurações que precisam ser concluídas antes de divulgar

Edite `src/config/siteConfig.js`:

- `SITE_CONFIG.support.email`: informe somente um e-mail de suporte que já esteja funcionando.
- `SITE_CONFIG.support.discordUrl`: informe somente um convite/canal oficial ativo. Se ficar vazio, o link não aparece no rodapé.
- `SITE_CONFIG.domain`: informe o domínio real depois de configurá-lo.
- Confira os três checkouts Kiwify e faça uma compra de teste controlada antes de abrir vendas.
- As descrições em `FEATURE_CATEGORIES` devem ser comparadas com a versão real do aplicativo. Os módulos estão marcados para validação porque este repositório do site não comprova que os comandos nativos funcionam.
- Confirme o fluxo de entrega da KEY, instalador, ativação, reembolso e cancelamento antes de anunciar entrega automática.
- Complete a política de privacidade com os dados efetivamente tratados pelo site, aplicativo e backend, incluindo finalidades, retenção e canal de contato.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub chamado `j4n-fix-site` (ou ajuste o nome conforme preferir).
2. Envie o conteúdo desta pasta para a branch `main` (o `package.json` deve ficar na raiz do repositório).
3. Abra **Settings → Pages** e escolha **GitHub Actions** como fonte de publicação.
4. Faça um `push` para `main` ou execute manualmente o workflow **Deploy J4N Fix Site to GitHub Pages** na aba **Actions**.
5. Aguarde o workflow terminar. O GitHub exibirá a URL pública em **Settings → Pages**.

O workflow `.github/workflows/deploy.yml` instala as dependências, executa o build e publica `dist/` automaticamente.

## Observações comerciais importantes

- Essential: R$ 29,90, pagamento único.
- Performance: R$ 49,90, pagamento único.
- Ultimate: R$ 20,00 por mês, assinatura recorrente.
- Os três links de checkout ficam centralizados em `src/config/siteConfig.js`.
- A prévia no Hero é ilustrativa; ela não comprova status de licença nem aplicação real de ajustes do Windows.
- Não publique avaliações fictícias, contatos de exemplo ou recursos não testados.
