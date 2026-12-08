# LinguoLab — Fonética do Português Brasileiro

Código-fonte organizado do **LinguoLab 5.0**, com laboratório IPA, atlas fonético, fonoteca, estação de análise de áudio, jogo Missão IPA e acervo local de gravações reais.

## Testar localmente

Abra `index.html` em um navegador moderno. O conteúdo estático e a maioria das atividades não precisam de servidor. Para testar recursos que exigem contexto seguro, hospede com HTTPS (GitHub Pages) ou execute um servidor local:

```bash
python3 -m http.server 8000
```

Depois abra `http://localhost:8000`.

## Publicar no GitHub Pages

1. Crie um repositório público no GitHub (por exemplo, `LinguoLab`).
2. Envie **o conteúdo desta pasta** para a raiz do repositório (`index.html`, `css/`, `js/`, `data/`, `docs/`, `.nojekyll`).
3. Em **Settings → Pages**, escolha **Deploy from a branch → main → / (root)**.
4. Visite `https://SEU-USUARIO.github.io/LinguoLab/`.

## Organização

- `index.html`: interface e dados JSON embutidos, necessários para funcionar também quando aberto via `file://`.
- `css/`: estilos dos módulos.
- `js/`: scripts independentes por módulo, carregados na ordem original.
- `data/`: **cópias editáveis** dos dados embutidos no `index.html` (inventários, atlas, questões, fonoteca).
- `docs/`: documentação de implantação, áudio e privacidade.

**Importante sobre os dados:** para manter compatibilidade offline, os quatro conjuntos JSON continuam embutidos no `index.html`. Quando alterar um arquivo em `data/`, atualize também o conteúdo do `<script type="application/json" id="...">` correspondente no `index.html`. Uma versão posterior pode utilizar um processo de build para sincronizar automaticamente.

## Avisos científicos

Os exemplos IPA descrevem possibilidades, não uma pronúncia universal do Brasil. Áudio sintético **não equivale** a uma gravação de segmento real. A bancada de transcrição é assistida; não identifica automaticamente cada alofone, e o reconhecimento da variedade requer análise auditiva/acústica.

## Direitos e licenciamento

Este pacote não inclui automaticamente uma licença aberta. Antes de aceitar contribuições ou reutilização externa, escolha explicitamente uma licença para o código e verifique a titularidade de todos os conteúdos, sons e gráficos. Não publique os slides da disciplina nem gravações humanas sem autorização.
