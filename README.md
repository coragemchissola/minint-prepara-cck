# MININT PREPARA — CCK

Plataforma educativa independente, estática e leve para preparação geral.

## Conteúdo
- Banco de 150 perguntas de treino em 7 áreas, sem duplicados exactos.
- Treino por disciplina e nível.
- Simulados cronometrados (10, 20, 30, 40, 60 ou 100 perguntas, limitados ao banco disponível na disciplina).
- Correcção e explicações.
- Histórico local e revisão de erros.
- Cache offline via Service Worker (após primeiro carregamento).
- Sem backend, contas, APIs ou dependências obrigatórias.

## Testar localmente
Abra `index.html` num navegador. Para testar o Service Worker/offline, sirva a pasta por HTTP (por exemplo, `python -m http.server 5000`) e abra `http://127.0.0.1:5000`.

## Publicar no GitHub Pages
1. Crie um repositório GitHub e envie todos os ficheiros desta pasta para a raiz do ramo `main`.
2. No GitHub, abra Settings → Pages.
3. Em Build and deployment, escolha Deploy from a branch, branch `main`, pasta `/ (root)`, e guarde.
4. O GitHub Pages publica o site. Depois, cada `git push` para a branch publicada actualiza o site automaticamente após o processo de publicação.

Para actualizações no telemóvel, editar os ficheiros e fazer commit/push. Não é preciso gerar um ZIP novo para cada alteração.

## Hostless
A publicação depende do serviço Hostless concreto e das opções de importação disponíveis na conta. Em geral, é necessário enviar a pasta/ZIP ou ligar o repositório GitHub, se a plataforma oferecer essa integração. Confirme as opções actuais do serviço antes de escolher.

## Fontes oficiais consultadas
- MININT — Atribuições: https://minint.gov.ao/web/atribuicoes
- MININT — Estrutura orgânica: https://minint.gov.ao/web/estrutura-organica
- Tribunal Constitucional — artigos da Constituição: https://www.tribunalconstitucional.ao/pt/artigos-da-constituicao/
- Governo de Angola — Símbolos nacionais: https://www.governo.gov.ao/angola/simbolos-nacionais

## Aviso
Não é um portal oficial do MININT, não é afiliado ao Ministério e não garante que as perguntas correspondam ao exame. O conteúdo é material didáctico de treino. Rever a legislação e o programa oficial mais recente antes da prova.

## Marca
CCK aparece discretamente no rodapé e a identidade visual usa azul e laranja.

## Melhorias V2
- Banco deduplicado: as perguntas repetidas foram removidas; o total mostrado é calculado automaticamente.
- Modo exame: sem revelar a resposta durante a prova; correcção detalhada após submissão.
- Navegação simplificada: resposta com avanço automático, botões Anterior e Saltar pergunta; sem grelha numérica sob as perguntas.
- Simulados de até 100 perguntas (limitados ao total disponível na disciplina escolhida).
- Pesquisa local de perguntas, desafio diário offline, histórico de simulados.
- Exportação/importação de progresso em JSON.
- Removida a dependência de fontes externas; cache offline actualizado.

### Verificação técnica do banco
Com Node.js instalado, execute `node tests/validate-bank.js`. Este teste valida estrutura, IDs únicos, quatro opções, resposta válida, explicação e duplicados exactos. Não certifica a exactidão factual do conteúdo nem substitui a consulta dos programas oficiais.

### Limites importantes
O progresso fica guardado apenas no armazenamento local do navegador. Exporta regularmente uma cópia. O modo offline só fica disponível depois de abrir o site online uma primeira vez e o navegador permitir service workers (normalmente em HTTPS ou localhost). Este projecto é independente e não é afiliado ao MININT.


## V4 — auditoria, leveza e navegação
- Banco ampliado para 150 perguntas em 7 áreas, com verificação estrutural e remoção de duplicados exactos.
- Navegação com avanço automático, botão Anterior e botão Saltar pergunta; sem grelha de números sob a pergunta.
- Temporizador com prazo absoluto e submissão automática quando chega a zero.
- Logótipo redimensionado para 512×512 em WebP (cerca de 20 KB), reduzindo o peso transferido.
- Service Worker actualizado e cache versionada; apenas ficheiros do próprio site entram na cache.
- Interface sem bibliotecas externas, fontes remotas ou frameworks.

## V3 — identidade visual e simulados
- Logótipo MININT PREPARA fornecido pelo criador, integrado na página inicial.
- Temporizador de exame baseado num prazo absoluto, para não perder a contagem quando o navegador fica em segundo plano.
- Avanço automático após cada resposta.
- Removida a fila de números de navegação por baixo das perguntas.
- No modo exame, é possível voltar à pergunta anterior e alterar a resposta antes da submissão.


## Actualização V5 — Canal WhatsApp
A página inicial inclui agora uma área visível “Segue o MININT PREPARA no WhatsApp”. O botão abre o canal indicado num novo separador. O cache offline foi actualizado para `minint-prepara-v5`.
