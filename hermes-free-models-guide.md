# Hermes Agent: Como usar modelos gratuitos do OpenRouter (sem pagar nada)

**Atualizado:** Junho 2026 — Hermes Desktop GUI no Windows

---

## O problema

O Hermes Agent (Desktop GUI) vem configurado com o catálogo curado da Nous Research, que inclui poucos modelos gratuitos do OpenRouter. Mesmo modelos `:free` disponíveis na API do OpenRouter não aparecem no picker porque o catálogo remoto da Nous os filtra.

Este guia mostra como desbloquear os melhores modelos gratuitos do OpenRouter no Hermes.

---

## Modelos gratuitos suportados

Após este guia, você terá acesso a estes modelos no picker:

| Modelo | Parâmetros | Notas |
|---|---|---|
| `openai/gpt-oss-120b:free` | 120B | Excelente para código e raciocínio |
| `openai/gpt-oss-20b:free` | 20B | Mais rápido, bom para tarefas simples |
| `google/gemma-4-31b-it:free` | 31B | Bom equilíbrio velocidade/qualidade |
| `nvidia/nemotron-3-super-120b-a12b:free` | 120B (12A) | MoE, muito capaz |
| `nvidia/nemotron-3-ultra-550b-a55b:free` | 550B (55A) | MoE, top-tier gratuito |
| `meta-llama/llama-3.3-70b-instruct:free` | 70B | Clássico, bem testado |
| `poolside/laguna-m.1:free` | — | Modelo leve |

> **Nota:** O `nousresearch/hermes-3-llama-3.1-405b:free` não aparece porque a API do OpenRouter não reporta suporte a *tools* para ele, então o Hermes o filtra automaticamente.

---

## Passo a passo

### 1. Desabilitar o catálogo remoto da Nous

O Hermes usa um catálogo remoto que tem poucos modelos gratuitos. Vamos desabilitá-lo para forçar o uso da lista local (fallback).

No terminal (Git Bash):

```bash
hermes config set model_catalog.enabled false
```

Isso edita `C:\Users\SEU_USUARIO\AppData\Local\hermes\config.yaml` e adiciona:

```yaml
model_catalog:
  enabled: false
```

### 2. Adicionar seus modelos favoritos no fallback hardcoded

O arquivo `models.py` do Hermes contém a lista `OPENROUTER_MODELS` que é usada quando o catálogo remoto está desabilitado. Vamos adicionar os modelos gratuitos a essa lista.

**Localize o arquivo:**

```
C:\Users\SEU_USUARIO\AppData\Local\hermes\hermes-agent\hermes_cli\models.py
```

**Encontre a variável `OPENROUTER_MODELS`** (por volta da linha 36) e substitua/adicione os modelos gratuitos. A seção deve ficar assim:

```python
# Free tier
("nousresearch/hermes-3-llama-3.1-405b:free", "free, 405B"),
("openai/gpt-oss-120b:free", "free, 120B"),
("openai/gpt-oss-20b:free", "free, 20B"),
("google/gemma-4-31b-it:free", "free, 31B"),
("nvidia/nemotron-3-ultra-550b-a55b:free", "free, 550B"),
("nvidia/nemotron-3-super-120b-a12b:free", "free, 120B"),
("meta-llama/llama-3.3-70b-instruct:free", "free, 70B"),
("meta-llama/llama-3.1-8b-instruct:free", "free, 8B"),
("google/gemma-2-27b-it:free", "free, 27B"),
("mistralai/mistral-nemo:free", "free, 12B"),
("qwen/qwen-2.5-72b-instruct:free", "free, 72B"),
("qwen/qwen-2.5-coder-32b-instruct:free", "free, 32B coder"),
("poolside/laguna-m.1:free", "free"),
("tencent/hy3-preview:free", "free"),
("inclusionai/ring-2.6-1t:free", "free"),
```

> **Importante:** Mantenha a sintaxe Python correta (tuplas dentro de lista, vírgulas no final).

### 3. Configurar o modelo padrão e fallbacks

Ainda no terminal:

```bash
# Definir modelo padrão (o que abre em novas conversas)
hermes config set model.default "openai/gpt-oss-120b:free"

# Definir fallbacks (modelos alternativos se o principal falhar)
hermes config set agent.fallback_models '["openai/gpt-oss-120b:free","openai/gpt-oss-20b:free","google/gemma-4-31b-it:free"]'

# Adicionar aos favoritos (aparecem no topo do picker)
hermes config set model.favorites '["openai/gpt-oss-120b:free","openai/gpt-oss-20b:free","google/gemma-4-31b-it:free","nvidia/nemotron-3-ultra-550b-a55b:free"]'
```

### 4. Limpar o cache de modelos

```bash
# Remover cache do catálogo
rm ~/AppData/Local/hermes/cache/model_catalog.json

# Forçar refresh
hermes model --refresh
```

### 5. Reiniciar o Hermes Desktop GUI

**Importante:** Feche completamente o GUI (mate o processo) e abra novamente. O gateway do Hermes carrega o código Python em memória na inicialização — se você não reiniciar, continua usando o código antigo.

No terminal, para garantir que não há processos antigos:

```bash
taskkill /F /IM "hermes*" /T 2>/dev/null
taskkill /F /IM "python*" /T 2>/dev/null
```

Depois abra o Hermes Desktop GUI normalmente.

### 6. Verificar

1. Abra o Hermes Desktop GUI
2. Clique no picker de modelos (nome do modelo no topo)
3. Selecione "OpenRouter" como provider
4. Seus modelos gratuitos devem aparecer na lista!

---

## Solução de problemas

### Os modelos ainda não aparecem

- **Reiniciou o GUI completamente?** Não basta fechar a janela — mate o processo no Task Manager ou terminal.
- **Verificou o caminho do `models.py`?** O Hermes pode estar instalado em outro local. Use `which hermes` ou `hermes --version` para encontrar o caminho.
- **O `model_catalog.enabled` está `false`?** Verifique com `hermes config show` ou abra o `config.yaml`.

### O modelo aparece mas dá erro 429

Limite de rate do OpenRouter gratuito. Configure fallbacks (passo 3) para que o Hermes automaticamente tente outro modelo.

### O picker mostra "no models found"

O gateway pode não ter recarregado o `models.py`. Reinicie o GUI novamente.

---

## Como funciona (técnico)

O Hermes usa uma cadeia de prioridade para listar modelos:

1. **Catálogo remoto** (`model_catalog.json` baixado da Nous) — tem prioridade, mas poucos modelos gratuitos
2. **Fallback hardcoded** (`OPENROUTER_MODELS` em `models.py`) — usado quando o catálogo remoto falha ou está desabilitado
3. **Filtro de tool support** — modelos que não reportam `supported_parameters: ["tools"]` na API do OpenRouter são filtrados

Desabilitando o catálogo remoto (`model_catalog.enabled: false`), o Hermes cai para o fallback hardcoded, que contém todos os modelos gratuitos.

---

## Contribuindo

Se quiser que esses modelos apareçam por padrão para todos, considere abrir um PR no repositório da Nous Research adicionando os modelos gratuitos ao catálogo remoto em:

```
https://hermes-agent.nousresearch.com/docs/api/model-catalog.json
```

---

## Agradecimentos

- **Nous Research** pelo Hermes Agent
- **OpenRouter** pelos modelos gratuitos
- **r/HermesAgent** pela comunidade
