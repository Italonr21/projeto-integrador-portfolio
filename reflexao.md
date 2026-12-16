# Reflexão Crítica — Projeto Integrador Git e GitHub

## 1. Três conceitos de alta complexidade aprendidos

1. **Merge de Branches e Pull Requests:** Isolar entregas em branches (`feat/`, `docs/`) e integrar na `main` sem sobrescrever alterações da dupla.
2. **Rastreabilidade entre Issues e PRs:** Vincular tarefas aos Pull Requests via `Closes #N` para fechar demandas automaticamente no histórico.
3. **Controle de Histórico (`git log`, `git restore`, `git revert`):** Desfazer alterações locais antes do commit ou reverter commits públicos sem apagar o histórico compartilhado.

## 2. Três funcionalidades de aplicação imediata na rotina técnica

1. **Conventional Commits (`feat:`, `fix:`, `docs:`, `style:`):** Padronizar mensagens curtas para rastrear alterações rapidamente em projetos acadêmicos e de código.
2. **Branches por Tarefa:** Separar cada funcionalidade ou ajuste em uma branch própria para manter a `main` sempre estável.
3. **GitHub Pages:** Publicar páginas estáticas direto do repositório para validar e apresentar protótipos sem configurar servidor externo.

## 3. Dúvidas e pontos para aprofundamento futuro

- Como configurar GitHub Actions (CI/CD) para validar arquivos automaticamente antes do merge.
- Quando usar `git rebase` em vez de `git merge` para manter o histórico linear em equipes maiores.