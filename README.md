# gs-version-publisher

Sistema completo para **versionamento de código** via GitHub, **automação com GitHub Actions** para gerar arquivos `.gs` (Google Apps Script), HTML e outros artefatos, publicação automática de versões e exibição via Google Apps Script web app (`/exec`).

## ✨ Primeiro Passo Concluído: Tela Nova de Gerenciamento

A **tela nova** foi criada com sucesso! Uma interface moderna e completa para gerenciar todo o fluxo:

- ✅ Status do conector GitHub (centralpersa-hash)
- ✅ Versionamento de código com commit direto
- ✅ Trigger manual de GitHub Actions
- ✅ Lista de versões publicadas com links para `/exec`
- ✅ Preview de mudanças
- ✅ Criação de branches
- ✅ Métricas em tempo real

**Acesse a tela:**
- [tela-nova.html](https://github.com/centralpersa-hash/gs-version-publisher/blob/main/tela-nova.html) (abra no navegador para ver a interface completa)

## 🚀 Como funciona

1. **Versionamento**: Use o formulário para enviar código/alterações → commit automático no GitHub via conector.
2. **GitHub Action**: Dispara workflow que processa o código e gera `.gs` + `.html` + outros arquivos necessários.
3. **Publicação**: A Action publica a versão no projeto Google Apps Script.
4. **Exibição**: O script Google serve a tela (ou a versão específica) via URL `/exec?version=v1.x`.

## Próximos Passos
- [ ] Criar `.github/workflows/build-and-deploy-gs.yml`
- [ ] Configurar secrets (GAS_PROJECT_ID, GAS_DEPLOYMENT_TOKEN, etc.)
- [ ] Criar o Google Apps Script base (`Code.gs` + `tela.html`)
- [ ] Deploy inicial do web app

---

**Repositório criado em:** 09/05/2026
**Conector GitHub:** Ativo (centralpersa-hash)

Feito com ❤️ por Grok + Conectores xAI