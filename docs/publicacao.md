# Como publicar o perfil

## 1. Enviar as alterações

```bash
cd RubensCastr0
git add README.md docs assets
git commit -m "docs: atualiza README e banner do perfil"
git push origin main
```

## 2. Conferir o resultado

- Abra <https://github.com/RubensCastr0> e verifique se o README aparece no topo do perfil.
- O repositório precisa ser público e ter exatamente o mesmo nome do usuário: `RubensCastr0/RubensCastr0`.

## 3. Fixar repositórios

1. No seu perfil, clique em **Customize your pins** (ou **Pin repositories**).
2. Selecione até seis repositórios públicos, priorizando os que têm README e contexto claros.
3. Em cada repositório, ajuste descrição, tópicos (por exemplo `laravel`, `api`, `dashboard`) e um README com problema, stack e instruções de execução.

## 4. Atualizar o LinkedIn depois

Quando o perfil estiver organizado, descomente o bloco de LinkedIn no `README.md`, preencha a URL e replique a mesma headline e o mesmo resumo usados aqui.

## 5. Manutenção do README

- O banner fica em `assets/banner.svg` e é referenciado no topo do README. Para editar textos ou cores, altere o próprio SVG.
- Os badges de **PostgreSQL** e **Docker** estão marcados com `<!-- opcional: ... -->` no README: apague a linha inteira se ainda não fizerem parte do seu dia a dia.
- Para trocar a descrição ou a stack de um projeto, edite a tabela HTML da seção "Áreas de foco e projetos".
