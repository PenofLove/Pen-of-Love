# Pen of Love — fichas de agentes

Site estático, sem instalação ou banco de dados. O arquivo `index.html` contém HTML, CSS, JavaScript e a base de personagens.

## Publicação (GitHub Pages)
1. Crie um repositório público chamado `pen-of-love` no GitHub, com README inicial.
2. Na aba Code, Add file > Upload files. Envie `index.html` (e opcionalmente este README), na raiz. Confirme em Commit changes.
3. Settings > Pages > Build and deployment > Source: Deploy from a branch. Branch: main, pasta /(root). Save.
4. Quando a publicação concluir, abra o endereço exibido em Settings > Pages.
5. A ficha do Mario fica em `https://SEU-USUARIO.github.io/pen-of-love/?ficha=mario-nascimento`.

## Atualização
Para acrescentar personagens, edite o objeto `characters` no início do JavaScript, dando uma chave única a cada ficha. Depois substitua o index.html no mesmo repositório. As URLs permanecem iguais enquanto as chaves não mudarem.

## Dados e privacidade
HP, SAN e PE começam no máximo e são salvos por personagem no localStorage do navegador. Não existe login, sincronização entre dispositivos ou backup na nuvem. A ficha estática é pública; não inclua dados pessoais reais ou segredos do mestre. Limpar dados do site pode apagar os status. O navegador pode bloquear a persistência na prévia local.

## Fonte
Mario Nascimento.pdf, páginas 1–2. Valores e efeitos transcritos. A linha solta 18/x0 no cabeçalho da coluna de crítico não foi associada a uma arma. A Flash Bang tem um fragmento de frase sem início; foi transcrito o efeito mecânico completo que aparece. NEX e afinidade não informados, não foram inventados. Quantidades de equipamento são para consulta, não contadores. A ação Ataque especial apenas desconta 2 PE, não rola dados.
