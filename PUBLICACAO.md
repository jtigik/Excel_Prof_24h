# Publicação — Excel Profissional · Turma 7032

**Resumo:** o Adobe Express **não** hospeda as páginas `revisao.html` e `prova.html` com a interatividade (JavaScript). A solução mais simples é hospedar os dois arquivos no **GitHub Pages** (gratuito) e criar, no Adobe Express, uma **página de capa da turma** com botões que abrem os links.

> Nada foi publicado nem enviado a lugar nenhum. Este arquivo só descreve o passo a passo.

---

## 1. O que a pesquisa na documentação oficial da Adobe encontrou

| Pergunta | Resposta (fonte oficial) |
|---|---|
| Uma página web do Adobe Express (*Webpage*) aceita HTML/JS personalizado ou `<iframe>`? | **Não há esse recurso documentado.** A lista de conteúdos que se adiciona a uma página é: **Foto, Texto, Botão, GIF (link do Giphy), Vídeo (Adobe Express, YouTube ou Vimeo) e Arquivos (designs do Express como imagem/grade)**, além de layouts (grade de fotos, slideshow, layout dividido, sumário, barra de navegação). Não existe bloco de “código” ou “incorporar HTML”. → <https://helpx.adobe.com/express/web/design-webpages/design-webpage.html> |
| Existe “Embed” no Express? | Existe, mas no **sentido contrário**: serve para **incorporar um design do Express em outros sites** (Notion, Wix, Squarespace, etc.), gerando um código HTML/iframe ou um link. → <https://helpx.adobe.com/express/web/publish-and-share/manage-project-links/embed-designs.html> |
| É possível **linkar** para fora? | **Sim.** O bloco **Botão** recebe um texto e uma URL; textos, imagens e formas também aceitam hiperlink (*Link options*). → <https://helpx.adobe.com/express/web/design-webpages/design-webpage.html> e <https://helpx.adobe.com/express/web/arrange-layers-and-pages/hyperlinks.html> |
| Como publicar a página? | *Share › Publish to web*, com título, créditos, autor, “permitir remix”, cabeçalho/rodapé e **proteção por senha**; depois *Create link › Copy link*. → <https://helpx.adobe.com/express/web/design-webpages/host-webpages.html> |

**Conclusão:** a expectativa se confirma — se o HTML fosse colado/convertido no Express, os exercícios e a prova perderiam a interatividade (correção imediata, placar, cronômetro, embaralhamento). O Express serve bem como **capa/portal**, e o conteúdo interativo fica no GitHub Pages.

*Limite da verificação:* a conclusão se baseia na documentação oficial (que lista os blocos disponíveis); não testei o editor logado na conta do professor. Se na conta aparecer um bloco “Embed/Código” que não consta na ajuda, vale testar com a `revisao.html` hospedada.

---

## 2. Passo a passo (≈ 15 minutos)

### Parte A — Hospedar no GitHub Pages (conta `jtigik`)

Fonte: <https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site> · <https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site> · <https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository>

1. Em github.com, clique em **+ › New repository**. Dono: `jtigik`. Nome sugerido: `excel-7032`. Visibilidade: **Public** (em conta gratuita, o repositório precisa ser público para ter Pages). Marque **Add a README** e clique em **Create repository**.
2. Na página do repositório: **Add file › Upload files** e envie **somente estes arquivos** da pasta `/workspace/excel-7032/`:
   - `revisao.html`
   - `revisao_pratica.xlsx`
   - *(no dia da prova)* `prova.html` e `prova_pratica.xlsx`
   
   ⚠️ **Não envie `gabarito_prova.xlsx`.** O GitHub Pages é público, mesmo que o repositório seja privado. Mantenha o gabarito só com o professor. Os arquivos `.html` e `.xlsx` precisam ficar **na mesma pasta**, porque os botões de download usam links relativos.
3. Em *Commit changes*, escreva uma mensagem curta e confirme. (A documentação sugere criar uma nova branch quando a branch atual é a padrão; para um repositório só de conteúdo, pode commitar direto na `main`.)
4. Vá em **Settings › Pages** (menu lateral “Code, planning, and automation”). Em *Build and deployment › Source*, escolha **Deploy from a branch**, selecione a branch **main**, pasta **/ (root)** e clique em **Save**.
5. Aguarde até ~10 minutos (prazo informado pelo GitHub). Em **Settings › Pages**, clique em **Visit site**. Os endereços esperados são:
   - `https://jtigik.github.io/excel-7032/revisao.html`
   - `https://jtigik.github.io/excel-7032/prova.html`
   - `https://jtigik.github.io/excel-7032/revisao_pratica.xlsx` (download direto)
   
   *(Esses endereços seguem o padrão `https://<usuário>.github.io/<repositório>/<arquivo>` descrito pelo GitHub; confirme abrindo-os após a publicação.)*
6. Teste em um celular e em um computador: responda uma questão (deve aparecer o certo/errado e a explicação) e clique no botão de baixar a planilha.

### Parte B — Capa da turma no Adobe Express

Fonte: <https://helpx.adobe.com/express/web/design-webpages/design-webpage.html> · <https://helpx.adobe.com/express/web/design-webpages/host-webpages.html>

1. No Adobe Express: **+ › Webpage** e escolha um modelo (ou *Create from scratch*).
2. Escreva o **título** (ex.: “Excel Profissional · Turma 7032”) e o **subtítulo** (“Senac Lindóia · Prof. Jeferson Tigik”). Em **Themes**, use azul `#004A8D` e laranja `#F7941D` para combinar com as páginas.
3. Use **+ › Text** para um parágrafo curto: o que há na revisão, a data da prova e que as fórmulas seguem o Excel em português, com `;`.
4. Use **+ › Button** e preencha (*texto do botão* + *URL*):
   - “📘 Revisão Final” → `https://jtigik.github.io/excel-7032/revisao.html`
   - “📝 Prova Final” → `https://jtigik.github.io/excel-7032/prova.html` *(crie esse botão só no dia da prova)*
   - “⬇ Planilha da revisão” → `https://jtigik.github.io/excel-7032/revisao_pratica.xlsx`
   - *(no dia da prova)* “⬇ Planilha da prova” → `https://jtigik.github.io/excel-7032/prova_pratica.xlsx`
5. **Share › Publish to web**. Preencha *Title* e *Credits*, deixe **Header/footer** conforme preferir (**Password protection** é opcional) e clique em **Create link**; depois **Copy link**. Esse é o link único para os alunos.
6. Para alterar depois: edite a página e use **Republish** (o mesmo link continua valendo); para tirar do ar, **Unpublish**.

---

## 3. Cuidados

- **Prova antecipada:** quem tem o link do `prova.html` consegue abri-la. Por isso, suba `prova.html` e `prova_pratica.xlsx` (e crie o botão no Express) **apenas no dia da prova**, e remova depois, se quiser.
- **Gabarito no código:** o `prova.html` corrige no navegador, então as respostas estão dentro do arquivo. Elas estão codificadas (base64), o que impede só a leitura casual, não a leitura por alguém com conhecimento técnico. Use a prova presencial/supervisionada, ou considere a nota da parte prática e a conferência do resultado impresso/PDF pelo professor.
- **Senha do Express:** a proteção por senha do Adobe Express vale só para a página de capa; os links do GitHub Pages continuam abertos para quem os conhecer.
- **Atualizações:** para corrigir algo, gere de novo com `gerador/gerar_tudo.sh` e substitua o arquivo no repositório (**Add file › Upload files** com o mesmo nome; o Pages republica sozinho).

## Prova final (versão com 20 questões e 2 horas)
- A prova tem 20 questões objetivas e o cronômetro vem em 120 min. Conceito pela escala A/B/C/D do Senac Lindóia.
- As respostas ficam apenas ofuscadas (base64) dentro do prova.html: publique a prova somente no dia da aplicação e **nunca** envie gabarito_prova.xlsx ao GitHub/Pages.
- A parte prática é **uma única tarefa** integrada (100 pontos, 14 itens de correção) na planilha `prova_pratica.xlsx` (abas Instruções, Tarefa e Vendedores). Os critérios e a solução ficam no `gabarito_prova.xlsx`, que não deve ser publicado.
